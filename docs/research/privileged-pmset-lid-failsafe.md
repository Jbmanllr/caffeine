# Privileged `pmset` Execution, Clamshell Lid Events, and Crash Fail-Safe on Apple Silicon

**Issue:** [Jbmanllr/caffeine#2](https://github.com/Jbmanllr/caffeine/issues/2)  
**Scope:** Primary-source technical investigation for Caffeine v1 on modern Apple Silicon macOS (without disabling SIP and without requiring paid Apple Developer ID signing or notarization for v1).  
**Informs:** [#6 (privilege architecture, helper lifecycle, fail-safe guarantees)](https://github.com/Jbmanllr/caffeine/issues/6) and [#7 (wake state machine, timer/schedule semantics, external-display rules)](https://github.com/Jbmanllr/caffeine/issues/7).

---

## Executive Summary

1. **Clamshell System Sleep prevention requires `pmset -a disablesleep 1` (root-only); `IOPMAssertion` alone cannot prevent lid-closed System Sleep on battery.**
   - Standard power assertions (`kIOPMAssertPreventUserIdleSystemSleep`) explicitly do **not** prevent clamshell **System Sleep** (`IOPMLib.h`). Even `kIOPMAssertionTypePreventSystemSleep` (`caffeinate -s`) and `kIOPMAssertNetworkClientActive` are ignored on battery power unless the caller holds Apple-private entitlements (`PMAssertions.c`), and on AC power they only prevent deep S3 sleep in Dark Wake rather than holding full wake across lid close.
   - `pmset -a disablesleep 1` sets a single **system-wide** boolean (`SleepDisabled = true`) persisted in `/Library/Preferences/com.apple.PowerManagement.plist` — `pmset` completely ignores `-a` / `-b` / `-c` / `-u` power-source flags for `disablesleep` (`pmset.m`).
   - **Critical safety surprise from XNU source (`IOPMrootDomain.cpp`):** `userDisabledAllSleep` (`disablesleep 1`) short-circuits `checkSystemSleepAllowed()` **before** the kernel's `lowBatteryCondition || thermalWarningState || thermalEmergencyState` sleep overrides, and persists across reboots via `powerd` (`PMSettings_prime()`). Robust fail-safe restoration and low-battery/thermal guardrails are therefore mandatory.
2. **One-time admin authorization for an ad-hoc signed v1 app should use a legacy root `launchd` LaunchDaemon (`/Library/LaunchDaemons/`) exposing a root-owned Unix domain stream socket (`SOCK_STREAM`) with kernel-verified peer credentials (`LOCAL_PEERCRED` + `LOCAL_PEERPID`).**
   - `SMAppService.daemon(plistName:)` is **disqualified for unsigned or ad-hoc signed v1** because Apple's SDK explicitly mandates code signing and notarization (`SMAppService.h`: *"Apps that contain LaunchDaemons must be notarized"*, returning `kSMErrorInvalidSignature` otherwise), plus `/Applications` placement and manual System Settings approval. It remains a clean v2 migration path once Developer ID notarization is adopted.
   - `/etc/sudoers.d/` supports exact-argument `NOPASSWD` rules on macOS (`#includedir /private/etc/sudoers.d`), but provides **no resident root watchdog**, making `SIGKILL`/crash/hard-reboot fail-safe restoration impossible without adding a LaunchDaemon anyway.
3. **Zero-polling lid and external-display detection in Rust is cleanly supported via modern `objc2` framework bindings (`0.3.2`).**
   - **Lid transitions:** `IOServiceAddInterestNotification` on `IOPMrootDomain` with `kIOGeneralInterest` receives `kIOPMMessageClamshellStateChange` (`0xe0034100`) on every lid open/close even while `disablesleep 1` is active. `IORegisterForSystemPower` subscribes only to `kIOAppPowerStateInterest` and does **not** deliver clamshell events. Callers must deduplicate state because `kIOPMMessageClamshellStateChange` also fires when `AppleClamshellCausesSleep` changes (e.g., AC or display hotplug).
   - **External displays:** `CGGetOnlineDisplayList` + `!CGDisplayIsBuiltin(id)` + `CGDisplayRegisterReconfigurationCallback` (in the GUI tray process, where a `CFRunLoop`/`NSApplication` event loop is active) detects external display attachment with 0% idle CPU.
4. **Crash / `SIGKILL` / reboot fail-safe is guaranteed by lease-scoped socket EOF + `kqueue` `EVFILT_PROC` (`NOTE_EXIT`) + `RunAtLoad = true` + `KeepAlive = true` on the root LaunchDaemon.**
   - Any tray death (including `SIGKILL`) causes XNU to close the lease socket (`EV_EOF`) and fire `NOTE_EXIT` on the verified peer PID; the daemon immediately restores `disablesleep 0`.
   - Daemon crashes restart via `KeepAlive = true` and reset to `disablesleep 0` with zero leases.
   - Hard reboots / kernel panics trigger `RunAtLoad = true` before user login, clearing persisted `SleepDisabled = true` from `/Library/Preferences/com.apple.PowerManagement.plist`.

---

## 1. Preventing Clamshell System Sleep on Apple Silicon

### 1.1 Why `IOPMAssertion` Alone Cannot Prevent Clamshell System Sleep

Every public `IOKit` power assertion API (`IOPMAssertionCreateWithName`, `IOPMAssertionCreateWithDescription`, `IOPMAssertionCreateWithProperties`) is evaluated by `powerd` (`pmconfigd/PMAssertions.c`) and XNU (`IOPMrootDomain.cpp`). Primary sources prove that unprivileged third-party assertions cannot prevent clamshell **System Sleep** on battery (and cannot cleanly sustain full wake on AC without an external display):

| Assertion / Mechanism | Behavior on AC Power (Lid Closed, No External Display) | Behavior on Battery (Lid Closed, No External Display) | Primary Source |
| :--- | :--- | :--- | :--- |
| `kIOPMAssertPreventUserIdleSystemSleep` (`NoIdleSleepAssertion`, `caffeinate -i`) | Does **not** stop clamshell **System Sleep**; idle-only; no effect in Dark Wake. | Does **not** stop clamshell **System Sleep**. | macOS SDK `IOKit/pwr_mgt/IOPMLib.h` (lines 285–292): *"The system may still sleep for lid close, Apple menu, low battery, or other sleep reasons. This assertion has no effect if the system is in Dark Wake."* |
| `kIOPMAssertPreventUserIdleDisplaySleep` (`NoDisplaySleepAssertion`, `caffeinate -d`) | Display sleeps on lid close; does **not** stop clamshell **System Sleep**. | Does **not** stop clamshell **System Sleep**. | macOS SDK `IOPMLib.h` (lines 305–314): *"the display may still sleep for other reasons, like a user closing a portable's lid or the machine sleeping."* |
| `kIOPMAssertionTypePreventSystemSleep` (`caffeinate -s`, deprecated since macOS 10.9) | Asserts `kIOPMDriverAssertionCPUBit` (`PMAssertions.c:5433–5438`), which prevents S3 sleep only in **Dark Wake** (S0dark) on AC; does **not** disable clamshell sleep evaluation unless `kIOPMAssertionAppliesOnLidClose` is set (Apple-private entitlement `kIOPMAssertOnLidCloseEntitlement`, `PMAssertions.c:2571–2579`). | **Ignored** (`kAssertionTypeNotValidOnBatt`, `PMAssertions.c:6645`) unless caller holds Apple-private entitlement `kIOPMAssertOnBatteryEntitlement` for `AppliesToLimitedPower` (`PMAssertions.c:2561–2569`). `caffeinate(8)`: *"valid only when system is running on AC power."* | `IOPMLib.h` (lines 1014–1023); `caffeinate(8)`; `apple-oss-distributions/PowerManagement` (`PowerManagement-1846.0.25.0.1`) `pmconfigd/PMAssertions.c` (lines 1389–1430, 2536–2592, 5174–5181, 5432–5439, 6641–6652). |
| `kIOPMAssertNetworkClientActive` (`IOPMDeclareNetworkClientActivity`) | Keeps system awake in Dark/Full Wake on AC while network is active (`kIOPMDriverAssertionCPUBit`); advisory only. | Prevents **idle** sleep only, **not** clamshell demand sleep. | macOS SDK `IOPMLib.h` (lines 357–380, 595–600); `PMAssertions.c` (line 5436). |
| `pmset -a disablesleep 1` (`SleepDisabled = true`) | **Prevents all System Sleep** (clamshell, idle, demand, Apple Menu → Sleep) in Full Wake. | **Prevents all System Sleep** (clamshell, idle, demand, Apple Menu → Sleep) in Full Wake. | `PowerManagement` `pmset/pmset.m` (lines 5813–5838); `xnu` (`xnu-12377.1.9`) `iokit/Kernel/IOPMrootDomain.cpp` (lines 2051–2056, 2899–2905, 7666–7691, 8386–8389). |

**Why clamshell close bypasses idle assertions in the kernel:**  
When the lid closes, the clamshell driver delivers `kIOPMClamshellClosed` to `IOPMrootDomain::handlePowerNotification()` (`IOPMrootDomain.cpp:8756–8884`). `IOPMrootDomain` evaluates `shouldSleepOnClamshellClosed()`:

```cpp
// apple-oss-distributions/xnu (xnu-12377.1.9), iokit/Kernel/IOPMrootDomain.cpp:4461-4471
bool IOPMrootDomain::shouldSleepOnClamshellClosed( void )
{
    if (!clamshellExists) {
        return false;
    }
    return !clamshellDisabled && !(desktopMode && acAdaptorConnected) && !clamshellSleepDisableMask;
}
```

If `shouldSleepOnClamshellClosed()` returns `true` (always true when no external display is attached, and also true on battery even with an external display because `acAdaptorConnected` is `false` and `PMDisplay.m:201–210` `isDesktopMode()` returns `false` on battery), the kernel calls `privateSleepSystem(kIOPMSleepReasonClamshell)` (`IOPMrootDomain.cpp:8880`). That triggers a **demand sleep** (`kStimulusDemandSystemSleep`), which completely ignores user-idle assertions.

**Why undocumented `kPMSetClamshellSleepState` is not a viable workaround:**  
Although `RootDomainUserClient::externalMethodDispatched()` (`xnu/iokit/Kernel/RootDomainUserClient.cpp:388–396, 525–529`) dispatches selector `kPMSetClamshellSleepState` (`IOPMLibDefs.h:43`) to `setClamShellSleepDisable(..., kClamshellSleepDisablePowerd)` without an entitlement check, `powerd` owns that bit and actively overwrites it (`0` or `1`) whenever display mode, wake state, or lid assertions change (`PMAssertions.c:1389–1499`). Calling it from a third-party process is an undocumented SPI that races directly against `powerd`, causing sudden **System Sleep** the moment `powerd` re-evaluates clamshell state.

### 1.2 Exact Mechanics of `pmset -a disablesleep` vs `-b` / `-c` and Persistence

1. **`disablesleep` is undocumented in `pmset(1)` and ignores `-a` / `-b` / `-c` / `-u` flags.**
   - On local Apple Silicon macOS (`macOS 27.2.1`, build `26B131`, `arm64`), `man pmset` contains zero mentions of `disablesleep` or `SleepDisabled`.
   - In `apple-oss-distributions/PowerManagement` `pmset/pmset.m` (lines 5280–5315, 5813–5838), `-a`, `-b`, `-c`, and `-u` update only the per-power-source `apply` bitmask. When `parseArgs()` parses `disablesleep <val>`, it writes unconditionally to `local_system_power_settings` (commented *"system-wide settings, not tied to power source"*) under `kIOPMSleepDisabledKey` (`"SleepDisabled"`), ignoring `apply` completely.
   - Therefore `pmset -a disablesleep 1`, `pmset -b disablesleep 1`, `pmset -c disablesleep 1`, and `pmset disablesleep 1` have **identical runtime effects**: all disable **System Sleep** across both AC and battery. Caffeine should always use **`pmset -a disablesleep 1`** / **`pmset -a disablesleep 0`** so invocations match `pmset(1)` conventions and never imply per-power-source scoping.

2. **Full privilege and persistence pipeline (root → plist → `powerd` → kernel):**
   - `pmset` calls the private `IOKit.framework` SPI `IOPMSetSystemPowerSetting(kIOPMSleepDisabledKey, val ? kCFBooleanTrue : kCFBooleanFalse)` (`pmset.m:545`; confirmed in `/usr/bin/pmset` dynamic imports via `nm -u`).
   - `IOPMSetSystemPowerSetting()` (`apple-oss-distributions/IOKitUser`, `pwr_mgt.subproj/IOPMEnergyPrefs.c:1622–1661`):
     1. Rejects non-root callers (`if ((getuid() != 0) && (geteuid() != 0)) return kIOReturnNotPrivileged;`).
     2. Writes `"SystemPowerSettings" -> { "SleepDisabled" => true|false }` via `CFPreferencesSetValue` + `CFPreferencesSynchronize` using `getGenericPrefsPath()` = `kIOPMCFPrefsPath` (`"com.apple.PowerManagement"`, `kCFPreferencesAnyUser`, `kCFPreferencesCurrentHost`).
     3. Posts Darwin notification `com.apple.system.powermanagement.prefschange` (`kIOPMPrefsChangeNotify`, `IOPMLibPrivate.h:1691`).
   - **On-disk persistence path (correction to outdated `man pmset`):** Although `pmset(1)` still cites `/Library/Preferences/SystemConfiguration/com.apple.PowerManagement.plist`, live read-only inspection on Apple Silicon macOS (`plutil -p /Library/Preferences/com.apple.PowerManagement*.plist`) confirms that modern macOS splits preferences across:
     - `/Library/Preferences/com.apple.PowerManagement.plist` — generic settings + **`SystemPowerSettings.SleepDisabled`** (boolean).
     - `/Library/Preferences/com.apple.PowerManagement.<HardwareUUID>.plist` — host-specific per-power-source settings (`AC Power`, `Battery Power`).
   - `powerd` (`pmconfigd/PMSettings.m:194–212, 1149–1163`) reads `IOPMCopySystemPowerSettings()` both on `prefschange` notifications **and at system boot in `PMSettings_prime()`**, forwarding `kIOPMSleepDisabledKey` to the kernel via `IORegistryEntrySetCFProperty(IOPMrootDomain, kIOPMSleepDisabledKey, ...)`.
   - `IOPMrootDomain::setProperties()` (`IOPMrootDomain.cpp:1935–1940, 2051–2056, 8386–8389`) requires entitlement `kRootDomainEntitlementSetProperty` (held by `powerd`; non-Apple code cannot call `IORegistryEntrySetCFProperty` directly on `IOPMrootDomain` even as root), updates the `"SleepDisabled"` IORegistry property, and sets kernel member `userDisabledAllSleep`.
   - **Implication:** **`disablesleep 1` persists across crashes AND across reboots.** Reading its live kernel state requires no privileges (`IORegistryEntryCreateCFProperty(IOPMrootDomain, CFSTR("SleepDisabled"), ...)` or `pmset -g`).
   - **Prefer `/usr/bin/pmset` over direct SPI linkage:** Because `IOPMSetSystemPowerSetting` is an undocumented private SPI absent from public SDK `IOPMLib.h`, the privileged helper should invoke `/usr/bin/pmset` with fixed `argv` (`["/usr/bin/pmset", "-a", "disablesleep", "0"|"1"]`) via `execve` (never a shell) rather than binding private symbols.

### 1.3 Critical Kernel Safety Caveat: `userDisabledAllSleep` Blocks Emergency Sleep Paths

Inspection of `IOPMrootDomain::checkSystemSleepAllowed()` in `xnu-12377.1.9` reveals an important ordering constraint:

```cpp
// apple-oss-distributions/xnu (xnu-12377.1.9), iokit/Kernel/IOPMrootDomain.cpp:7666-7721
bool IOPMrootDomain::checkSystemSleepAllowed( IOOptionBits options, uint32_t sleepReason )
{
    do {
        if (gSleepDisabledFlag) { err = kPMConfigPreventSystemSleep; break; }
        if (userDisabledAllSleep) { err = kPMUserDisabledAllSleep; break; } // checked FIRST
        if (systemBooting || systemShutdown || gWillShutdown) { ... break; }
        if (options == 0) { break; }
        ...
        if (lowBatteryCondition || thermalWarningState || thermalEmergencyState) {
            break; // always sleep on low battery or thermal warning/emergency
        }
        ...
    } while (false);
    ...
}
```

Because `privateSleepSystem()` checks `if (!checkSystemSleepEnabled()) return kIOReturnNotPermitted;` (`IOPMrootDomain.cpp:2903`, which calls `checkSystemSleepAllowed(0, 0)`), **`userDisabledAllSleep` blocks not only clamshell and idle System Sleep, but also kernel-initiated `kIOPMSleepReasonThermalEmergency` (`IOPMrootDomain.cpp:8671–8675`) and `kIOPMSleepReasonLowPower` (`IOPMrootDomain.cpp:8713–8719`)!** (Hardware/firmware SMC/PMU emergency power cutoffs and the non-hibernating arm64 `kIOPMMessageRequestSystemShutdown` userspace shutdown path remain independent.)

**Downstream design impact for [#6](https://github.com/Jbmanllr/caffeine/issues/6) & [#7](https://github.com/Jbmanllr/caffeine/issues/7):**
- Hold `disablesleep 1` **only** when clamshell protection is actually armed/required; when only open-lid idle prevention is needed, an unprivileged `kIOPMAssertPreventUserIdleSystemSleep` assertion is safer and auto-cleans on process exit.
- Implement explicit low-battery and thermal safety cutoffs in the daemon/app (e.g., querying `IOPSCopyPowerSourcesInfo` and `IOPMGetThermalWarningLevel` / `kIOPMThermalWarningNotificationKey` from `IOPMLib.h:1146, 1181`) to automatically restore `disablesleep 0` before a closed MacBook overheats in a bag or drains critically low.

---

## 2. One-Time Admin Authorization for Passwordless Daily Toggling

### 2.1 Apple Silicon Signing Baseline

On Apple Silicon (`arm64`), the Apple linker enables `-adhoc_codesign` by default (`ld(1)`: *"The default for Apple Silicon binaries is to be ad-hoc codesigned."*). Therefore, locally built Rust binaries on Apple Silicon are automatically ad-hoc signed rather than strictly unsigned, and can run under SIP without a paid Apple Developer ID certificate or notarization.

### 2.2 Architecture Comparison

| Dimension | (i) Legacy Root `launchd` LaunchDaemon + Unix Domain Socket | (ii) `SMAppService.daemon(plistName:)` (macOS 13+) | (iii) Scoped `/etc/sudoers.d/` Drop-In Rule |
| :--- | :--- | :--- | :--- |
| **Works without Developer ID / notarization (ad-hoc signed v1)?** | **Yes.** `SMAppService.h:57–58` explicitly guarantees legacy `/Library/LaunchDaemons` plists bootstrap without System Settings pre-approval. | **No.** `SMAppService.h:49, 55, 168`: apps using `SMAppService` must be code signed, *"Apps that contain LaunchDaemons must be notarized"*, and improperly signed bundles fail with `kSMErrorInvalidSignature` (`SMErrors.h`). | **Yes.** `sudo` does not check code signatures. |
| **One-time setup UX** | One-time admin elevation (e.g., `sudo` install CLI or native admin prompt via `osascript` / installer script) writes root-owned helper binary (`0755`) + plist (`0644`) and runs `launchctl bootstrap system ...`. macOS 13+ BTM shows a one-time non-blocking "Background Items Added" banner. | App must live in `/Applications` (`SMAppService.h:127–129`), register via API, then user must manually authenticate & flip switch in **System Settings → Login Items** (`SMAppServiceStatusRequiresApproval`). | One-time admin elevation writes `/etc/sudoers.d/caffeine` (`0440`, `root:wheel`), validated with `visudo -cf`. |
| **Daily toggling UX** | Instant, passwordless IPC over local Unix socket (~sub-ms + `pmset`). | Instant, passwordless IPC over Unix socket or Mach/XPC. | Passwordless `sudo -n /usr/bin/pmset -a disablesleep 0\|1` (spawns setuid `sudo` + PAM/audit per toggle). |
| **Security boundary & privilege surface** | Helper runs as `root` but exposes **only** fixed commands (`AcquireLease`, `ReleaseLease`, `Status`) and calls `/usr/bin/pmset -a disablesleep 0\|1` via direct `execve` (no shell, no arbitrary args). Verifies peer UID via kernel `LOCAL_PEERCRED` (`xucred`) and PID via `LOCAL_PEERPID` (`unix(4)`). | Same minimal IPC surface; additionally supports cryptographic client validation via `LOCAL_PEERTOKEN` (`audit_token_t`) + `SecCodeCopyGuestWithAttributes` (`kSecGuestAttributeAudit`) against a stable Team ID / designated requirement. | Restricted to exact argument strings (`sudoers(5)`): `<user> ALL=(root) NOPASSWD: /usr/bin/pmset -a disablesleep 0, /usr/bin/pmset -a disablesleep 1`. |
| **Same-UID caller threat model (ad-hoc v1)** | Any un-sandboxed process running under the authorized user's UID can connect to the socket (same-UID defense-in-depth via `proc_pidpath` / ad-hoc CDHash can raise the bar, though a same-UID attacker can modify user-writable binaries anyway). Worst-case abuse is bounded strictly to toggling `disablesleep 0\|1`. | With notarized Developer ID, `audit_token_t` + `SecCodeCheckValidity` restricts callers strictly to the signed app binary. | Any un-sandboxed process under the user's UID can run `sudo -n /usr/bin/pmset -a disablesleep 1`. Worst-case abuse is bounded strictly to toggling `disablesleep 0\|1`. |
| **Crash / `SIGKILL` / Reboot Fail-Safe (Part 4)** | **Native & complete:** Daemon monitors live lease socket EOF + `EVFILT_PROC` `NOTE_EXIT` on client PID, auto-restarts on crash (`KeepAlive`), and resets on boot (`RunAtLoad`). | **Native & complete** (same daemon implementation once notarized). | **None.** No resident root watchdog exists; a `SIGKILL`, crash, or hard reboot while `disablesleep 1` is active leaves `SleepDisabled = true` permanently stuck across reboots. |
| **Maintenance & macOS upgrade resilience** | Standard `/Library/LaunchDaemons` + `/Library/PrivilegedHelperTools` (or `/usr/local/libexec`) survive macOS updates. Plist should set `AssociatedBundleIdentifiers` (`launchd.plist(5)`) for clean System Settings attribution; app can detect if user disabled it via `SMAppService.statusForLegacyPlist(at:)` (`SMAppService.h:270`). Requires explicit upgrade/uninstall helper steps. | Best long-term ergonomics: helper & plist live inside `Contents/Library/LaunchDaemons/` (`BundleProgram`), auto-cleaned when app is deleted. | Apple ships `#includedir /private/etc/sudoers.d` in `/etc/sudoers` (`apple-oss-distributions/sudo/files/sudoers`), and `/etc/sudoers.d/` files survive normal macOS updates, though enterprise MDM or custom `/etc/sudoers` can disable `@includedir`. Filenames must omit `.` and `~` (`sudoers(5)`). |

### 2.3 Detailed Security & Implementation Notes for Option (i) (Recommended for v1)

- **File locations & permissions:**
  - Helper binary: `/Library/PrivilegedHelperTools/<reverse-dns-label>` (or `/usr/local/libexec/<name>`), owned by `root:wheel`, mode `0755` (never inside a user-writable directory such as `~/Applications`, which would allow trivial local root privilege escalation by binary replacement!).
  - LaunchDaemon plist: `/Library/LaunchDaemons/<reverse-dns-label>.plist`, owned by `root:wheel`, mode `0644`. Include `AssociatedBundleIdentifiers` (`launchd.plist(5)`) so macOS 13+ Login Items attributes the daemon to Caffeine instead of showing an anonymous developer/executable name.
  - Bootstrap/teardown via modern `launchctl(1)` subcommands: `launchctl bootstrap system /Library/LaunchDaemons/<label>.plist` and `launchctl bootout system/<label>` (replacing deprecated `load`/`unload`).
- **Socket directory & peer authentication:**
  - Place the Unix domain socket inside a root-owned directory such as `/var/run/caffeine/helper.sock` (`/var/run` → `/private/var/run`, `0775 root:daemon`, cleared on reboot; daemon creates `/var/run/caffeine` with `0755 root:wheel`, unlinks stale socket, binds with `0666` or `0660 root:staff`/`root:admin`).
  - On `accept(2)`, the daemon extracts kernel-verified client credentials via `getsockopt(2)` (`sys/un.h`, `sys/ucred.h`, `unix(4)`):
    - `SOL_LOCAL` + `LOCAL_PEERCRED` → `struct xucred` (`cr_version == XUCRED_VERSION`, `cr_uid` = effective UID at `connect(2)`). Enforce `cr_uid == allowed_uid` (or `cr_uid == 0` / member of `admin` group, GID `80`, depending on multi-user policy).
    - `SOL_LOCAL` + `LOCAL_PEERPID` → `pid_t` (used for `EVFILT_PROC` `NOTE_EXIT` crash monitoring).
    - `SOL_LOCAL` + `LOCAL_PEERTOKEN` → `audit_token_t` (ready for `SecCodeCopyGuestWithAttributes` + `kSecGuestAttributeAudit` when v2 adds Developer ID signing!).
  - `unix(4)` guarantees `LOCAL_PEERCRED` reflects the peer's kernel credentials at `connect(2)` time and cannot be spoofed by userspace.
- **Upgrade path to v2 (`SMAppService.daemon`):** If the helper binary speaks the exact same Unix-socket lease protocol regardless of how `launchd` launched it, migrating to `SMAppService.daemon(plistName:)` in a notarized v2 build requires changing only packaging and registration—not the daemon or fail-safe logic.

---

## 3. Detecting Lid Open/Close and External Display Attachment from Rust

### 3.1 Lid Open/Close Detection (`AppleClamshellState`)

#### Recommended Mechanism: `IOServiceAddInterestNotification` on `IOPMrootDomain` (`kIOGeneralInterest`)

Primary sources (`IOKitLib.h:483–502`, `IOPM.h:200–217, 421–440`, `IOPMrootDomain.cpp:4488–4508, 8725–8835`) establish the exact zero-polling flow:

1. **Look up `IOPMrootDomain`:**
   - Call `IOServiceGetMatchingService(kIOMainPortDefault, IOServiceMatching("IOPMrootDomain"))` (using `kIOMainPortDefault`, macOS 12+; replaces deprecated `kIOMasterPortDefault`, `IOKitLib.h:107–135`).
2. **Read initial lid state synchronously (once at startup):**
   - Call `IORegistryEntryCreateCFProperty(root_domain, CFSTR("AppleClamshellState"), kCFAllocatorDefault, 0)`.
   - `kCFBooleanTrue` → lid closed; `kCFBooleanFalse` → lid open; `NULL` → desktop Mac with no clamshell (`IOPM.h:200–207`).
3. **Subscribe to event-driven transitions (0% idle CPU):**
   - Create `IONotificationPortCreate(kIOMainPortDefault)`.
   - Attach it either to a serial GCD queue via `IONotificationPortSetDispatchQueue(port, queue)` (`IOKitLib.h:224`) or to the main `CFRunLoop` via `IONotificationPortGetRunLoopSource(port)` (`IOKitLib.h:183`).
   - Register `IOServiceAddInterestNotification(port, root_domain, kIOGeneralInterest, callback, refcon, &notifier)` (`IOKitLib.h:496`).
4. **Decode `kIOPMMessageClamshellStateChange` in the callback:**
   - Check `messageType == kIOPMMessageClamshellStateChange` (`iokit_family_msg(sub_iokit_powermanagement, 0x100)` where `sys_iokit = err_system(0x38)` and `sub_iokit_powermanagement = err_sub(13)` → exact value **`0xe0034100`**, verified with `xcrun clang -E` against the macOS SDK).
   - Decode `messageArgument` as an integer bitfield (`IOPM.h:434–437`, `IOPMrootDomain.cpp:4505–4507`):
     - `let lid_closed = (message_arg as usize) & (kClamshellStateBit as usize) != 0;` (`kClamshellStateBit = 1 << 0`)
     - `let causes_sleep = (message_arg as usize) & (kClamshellSleepBit as usize) != 0;` (`kClamshellSleepBit = 1 << 1`)

#### Verified Subtlety & Why Alternatives Fall Short

- **Must deduplicate lid state transitions:** `IOPMrootDomain::sendClientClamshellNotification()` (`IOPMrootDomain.cpp:4489–4508`) broadcasts `kIOPMMessageClamshellStateChange` whenever **either** `AppleClamshellState` **or** `AppleClamshellCausesSleep` changes—meaning AC plug/unplug and external-display connect/disconnect also fire this callback even when the physical lid has not moved. The Rust observer must track `last_lid_closed: Option<bool>` and emit lid-open/lid-close events only when `lid_closed != last_lid_closed`.
- **Works even while `disablesleep 1` is active:** In `IOPMrootDomain::handlePowerNotification()` (`IOPMrootDomain.cpp:8725–8785`), both `kIOPMClamshellOpened` and `kIOPMClamshellClosed` unconditionally invoke `sendClientClamshellNotification()` **before** `eval_clamshell` checks `checkSystemSleepEnabled()`. Thus lid open/close notifications remain reliable whether `SleepDisabled` is `0` or `1` (essential for triggering **App Suspension** on lid close and resuming **Suspended Apps** on lid open!).
- **Why NOT `IORegisterForSystemPower` for lid detection:** Verified in `apple-oss-distributions/IOKitUser` `pwr_mgt.subproj/IOPMLib.c:324–326`: `IORegisterForSystemPower` calls `IOServiceAddInterestNotification(notify, obj, kIOAppPowerStateInterest, ...)`. Because it registers `kIOAppPowerStateInterest` rather than `kIOGeneralInterest`, it delivers **only** system sleep/wake lifecycle messages (`kIOMessageCanSystemSleep`, `kIOMessageSystemWillSleep`, `kIOMessageSystemWillPowerOn`, `kIOMessageSystemHasPoweredOn`) and **never** delivers `kIOPMMessageClamshellStateChange`. (If Caffeine separately registers `IORegisterForSystemPower` to observe sleep/wake transitions, it must acknowledge `kIOMessageCanSystemSleep` and `kIOMessageSystemWillSleep` via `IOAllowPowerChange()`, or macOS stalls sleep for 30 seconds — `IOPMLib.h:134–156`.)
- **Why NOT polling (`ioreg` subprocess or `IORegistryEntryCreateCFProperty` timer):** Spawning `ioreg` or waking a timer repeatedly burns CPU/battery wakeups and introduces detection latency right as the lid closes.
- **Avoid private Darwin notification `com.apple.system.powermanagement.clamshellstate`:** Although `powerd` publishes this notification on Apple Silicon (`pmconfigd/PMDisplay.m:327–337`), it is an undocumented private SPI; public `kIOPMMessageClamshellStateChange` provides the same kernel event via public API.

### 3.2 External Display Attachment Detection

#### Recommended Mechanism: `CGGetOnlineDisplayList` + `CGDisplayIsBuiltin` + `CGDisplayRegisterReconfigurationCallback`

Verified from macOS SDK `CoreGraphics/CGDirectDisplay.h:76–96` and `CoreGraphics/CGDisplayConfiguration.h:186–245, 282–306`:

1. **Snapshot check (`has_external_display()`):**
   - Query `CGGetOnlineDisplayList(max, displays.as_mut_ptr(), &mut count)` (two-step or fixed stack buffer like `[CGDirectDisplayID; 16]`).
   - Why `CGGetOnlineDisplayList` rather than `CGGetActiveDisplayList`: `CGDirectDisplay.h:88–91` notes that hardware-mirrored (or asleep) displays may be online without being active/drawable; `CGGetOnlineDisplayList` includes all attached displays.
   - Return `displays[..count].iter().any(|&id| !CGDisplayIsBuiltin(id))`.
2. **Event-driven updates (0% idle CPU):**
   - Register a callback once via `CGDisplayRegisterReconfigurationCallback(callback, user_info)` and deregister cleanly on shutdown via `CGDisplayRemoveReconfigurationCallback`.
   - **Callback contract (`CGDisplayConfiguration.h:192–209`):**
     - First fires *before* reconfiguration with `kCGDisplayBeginConfigurationFlag` set — **ignore** these callbacks.
     - After reconfiguration completes, fires once per added, removed, and currently online display (without `kCGDisplayBeginConfigurationFlag`). **Do not call CoreGraphics query APIs on a removed `display` ID** (the header warns those calls will fail); instead, coalesce/dispatch a single fresh `has_external_display()` pass via `CGGetOnlineDisplayList`.

#### Critical Caveats for Architecture & Downstream Policy (#7)

- **GUI-session run-loop requirement (`CGDisplayConfiguration.h:186–188`):** `CGDisplayRegisterReconfigurationCallback` delivers callbacks *"when the app is listening for events, on the event processing thread"* (via WindowServer Mach notifications on the main `CFRunLoop`/`NSApplication`). It belongs in the **unprivileged menu-bar tray app**, NOT in the headless root LaunchDaemon (which has no WindowServer GUI session).
- **Difference from macOS native clamshell mode (`AppleClamshellCausesSleep`):**
  - On **AC power + external display**, macOS itself enters Desktop Mode (`PMDisplay.m:201–210`, `IOPMrootDomain.cpp:4470`) and sets `AppleClamshellCausesSleep = false`, keeping the Mac awake with the lid closed natively without `disablesleep 1`.
  - On **battery + external display**, macOS keeps `AppleClamshellCausesSleep = true` and **will sleep** on lid close unless `disablesleep 1` is active, even though `CGGetOnlineDisplayList` reports an external display.
  - Separating *"is an external display attached?"* (`CGGetOnlineDisplayList` + `!CGDisplayIsBuiltin`) from *"is AC power connected?"* (`IOPSGetProvidingPowerSourceType`) lets [#7](https://github.com/Jbmanllr/caffeine/issues/7) define exact external-display rules without conflating the two.
- **Virtual displays:** Software/virtual displays (Sidecar, AirPlay, BetterDisplay dummy displays, DisplayLink) also report `CGDisplayIsBuiltin(id) == false`. If [#7](https://github.com/Jbmanllr/caffeine/issues/7) treats external displays as "skip `disablesleep` and let macOS native clamshell mode handle it", checking `AppleClamshellCausesSleep == false` (directly from `kClamshellSleepBit`!) alongside `!CGDisplayIsBuiltin` avoids accidentally dropping lid protection when only a virtual display or battery-powered monitor is present.

### 3.3 Verified Rust Crate Stack (`objc2` Ecosystem)

The `madsmtm/objc2` workspace (`v0.3.2` framework crates, generated directly from Xcode macOS SDK headers) supersedes older unmaintained `core-graphics` / `io-kit-sys` bindings. All required symbols were verified directly against `docs.rs` (`0.3.2`) and `rust-lang/libc`:

| Crate | Verified Version & Features | Verified Symbols |
| :--- | :--- | :--- |
| `objc2-io-kit` | `0.3.2`, features `["std", "libc", "dispatch2", "pwr_mgt"]` | `IOServiceMatching`, `IOServiceGetMatchingService`, `IORegistryEntryCreateCFProperty`, `IONotificationPortCreate`, `IONotificationPortSetDispatchQueue`, `IONotificationPortGetRunLoopSource`, `IOServiceAddInterestNotification`, `IORegisterForSystemPower`, `IOPMAssertionCreateWithName`, `IOPMAssertionRelease`, `kIOMainPortDefault`, `kIOGeneralInterest`, `kIOPMMessageClamshellStateChange`, `kClamshellStateBit`, `kClamshellSleepBit`, `kAppleClamshellStateKey` |
| `objc2-core-graphics` | `0.3.2`, features `["CGDirectDisplay", "CGDisplayConfiguration", "CGError", "libc"]` | `CGGetOnlineDisplayList`, `CGGetActiveDisplayList`, `CGDisplayIsBuiltin`, `CGDisplayIsOnline`, `CGDisplayIsAsleep`, `CGDisplayRegisterReconfigurationCallback`, `CGDisplayRemoveReconfigurationCallback`, `CGDisplayChangeSummaryFlags` |
| `objc2-core-foundation` | `0.3.2` | `CFBoolean`, `CFString`, `CFRunLoop`, `kCFAllocatorDefault` |
| `dispatch2` | `0.3` | Serial `DispatchQueue` for `IONotificationPortSetDispatchQueue` |
| `libc` | `0.2` | `SOL_LOCAL`, `LOCAL_PEERCRED`, `LOCAL_PEERPID`, `LOCAL_PEERTOKEN`, `xucred`, `EVFILT_PROC`, `NOTE_EXIT`, `kqueue`, `kevent` |

---

## 4. Crash, `SIGKILL`, and Reboot Fail-Safe Restoration of `disablesleep 0`

Because `pmset -a disablesleep 1` writes persistently to `/Library/Preferences/com.apple.PowerManagement.plist` and blocks even emergency thermal/low-battery sleep in XNU (§1.2–1.3), **every failure mode must converge deterministically to `disablesleep 0`**.

### 4.1 Lease-Based Root Watchdog Architecture

Instead of stateless toggle commands ("set 1" / "set 0"), the root LaunchDaemon manages **connection-bound leases**:

1. **Acquire/Hold:** When the tray app wants clamshell **System Sleep** prevented, it opens (or reuses) a persistent `SOCK_STREAM` connection to `/var/run/caffeine/helper.sock` and sends `AcquireLease`. The daemon:
   - Authenticates peer credentials (`LOCAL_PEERCRED` → `xucred.cr_uid`; `LOCAL_PEERPID` → `client_pid`).
   - Registers the accepted socket FD (`EVFILT_READ`) **and** `client_pid` (`EVFILT_PROC` with `NOTE_EXIT`) in its single-threaded `kqueue(2)` event loop.
   - Records an active lease keyed by `(fd, client_pid)`, writes a small marker (e.g., `/var/db/caffeine/lease-active`, see §4.3), and transitions `0 → 1` leases by executing `/usr/bin/pmset -a disablesleep 1`.
2. **Release:** When the tray app sends `ReleaseLease`, closes the socket, OR dies, the daemon decrements active leases; when active lease count hits `0`, it executes `/usr/bin/pmset -a disablesleep 0` and removes the dirty marker.
3. **Idle resource footprint:** When blocked in `kevent(2)`, the daemon consumes **0% CPU** and ~1–2 MB RSS (tiny static-ish Rust binary with no AppKit/Foundation overhead).

### 4.2 Failure-Mode Guarantee Matrix

| Failure Mode | Kernel / OS Guarantee | Daemon Fail-Safe Action | Latency to `disablesleep 0` |
| :--- | :--- | :--- | :--- |
| **Tray clean quit / toggle off** | Explicit `ReleaseLease` or socket close. | Decrements lease count to `0` → `pmset -a disablesleep 0`. | Immediate (< 50 ms) |
| **Tray crash (`SIGSEGV`, Rust `panic!`, `abort()`, OOM kill, `SIGKILL` / `kill -9`, Force Quit, user logout)** | XNU atomically closes all FDs of the dead process (producing immediate `EV_EOF` on `SOCK_STREAM`) **and** fires `EVFILT_PROC` `NOTE_EXIT` on `client_pid`. Verified in `xnu/bsd/kern/kern_event.c:1099–1139` (`filt_procattach`): root can always attach `NOTE_EXIT` to any user PID. Rust `std::os::unix::net::UnixStream` also sets `FD_CLOEXEC` by default (`rust-lang/rust` `library/std/src/sys/net/connection/socket/unix.rs:100`), preventing child-process FD inheritance; `NOTE_EXIT` covers even an inherited-FD edge case. | `kevent` wakes immediately on `EV_EOF` or `NOTE_EXIT` → drops lease → `pmset -a disablesleep 0`. | Immediate (< 50 ms) |
| **Tray deadlock / `SIGSTOP` freeze (process alive, socket open)** | Neither `EV_EOF` nor `NOTE_EXIT` fires while frozen. | **Optional lease TTL / renewal** (e.g., `EVFILT_TIMER` armed **only while active leases > 0**, requiring renewal every 60s with a 180s expiry). Zero wakeups when idle; bounds exposure to a hung UI process. *(Recommended trade-off to finalize in [#6](https://github.com/Jbmanllr/caffeine/issues/6).)* | Bounded by lease TTL (if enabled) |
| **Helper daemon crashes or is `SIGKILL`ed while `disablesleep 1` is active** | `launchd` restarts daemon automatically when `KeepAlive = true` (set `ThrottleInterval = 2` instead of default `10`s per `launchd.plist(5)`). | On startup, daemon has 0 active leases and immediately runs boot/startup reconciliation → `pmset -a disablesleep 0`. Tray sees socket `EOF`/`EPIPE`, reconnects with backoff, and re-acquires lease only if wake policy still requires it. | ~2 seconds (`ThrottleInterval`) |
| **Daemon stopped (`launchctl bootout`) or graceful OS shutdown/reboot** | `launchd` sends `SIGTERM` and waits up to `ExitTimeOut` before `SIGKILL` (`launchd.plist(5)`). | Daemon monitors `EVFILT_SIGNAL` for `SIGTERM`/`SIGINT` (`kqueue(2)`), synchronously executes `pmset -a disablesleep 0`, and exits cleanly. Uninstall script also executes `pmset -a disablesleep 0` before `bootout`. | Immediate (< 50 ms) |
| **Kernel panic, hard power-off, or battery 0% cutoff** | `/Library/Preferences/com.apple.PowerManagement.plist` retains `SleepDisabled = true` on disk; `powerd` re-applies it at boot in `PMSettings_prime()` (`pmconfigd/PMSettings.m:1162`). | LaunchDaemon plist sets **`RunAtLoad = true`**, so `launchd` starts the daemon **at boot before user login**. Daemon resets `disablesleep 0` on startup (see boot-race note below). | During early boot (pre-login) |

### 4.3 LaunchDaemon Configuration & Boot-Race Safeguards

1. **Why `RunAtLoad = true` + `KeepAlive = true` beats `Sockets`-only (launch-on-demand):**
   - If the daemon used only `launchd.plist(5)` `Sockets` (`launch_activate_socket(3)`) without `RunAtLoad = true`, a hard reboot while `SleepDisabled = true` would **never** launch the daemon until a user logged in and started the tray app—leaving the MacBook unable to sleep at the login screen or if the user didn't open Caffeine.
   - Setting **`RunAtLoad = true`** and **`KeepAlive = true`** (with `ThrottleInterval = 2`) guarantees both pre-login boot cleanup and crash recovery while staying at 0% idle CPU in `kevent(2)`.
   - (`Sockets` can optionally be combined with `RunAtLoad = true` via `launch_activate_socket(3)`, or the daemon can bind `/var/run/caffeine/helper.sock` directly on startup; binding directly avoids the `launchd.plist(5)` octal-vs-decimal `SockPathMode` footgun and keeps socket lifecycle self-contained.)

2. **Eliminating the early-boot race with `powerd`:**
   - In `pmconfigd/pmconfigd.m:212, 710`, `powerd` calls `PMSettings_prime()` (which reads `/Library/Preferences/com.apple.PowerManagement.plist` and sets `IOPMrootDomain.SleepDisabled`) and registers `IOPMRegisterPrefsChangeNotification` (`com.apple.system.powermanagement.prefschange`).
   - If our LaunchDaemon runs `pmset -a disablesleep 0` *before* `powerd` starts, `com.apple.PowerManagement.plist` already contains `false` when `powerd` boots. If it runs *after* `powerd` registers its notification, `prefschange` updates the kernel immediately.
   - To eliminate the tiny window where our daemon writes `false` *between* `powerd` reading the plist and registering `prefschange`, startup reconciliation should check `IORegistryEntryCreateCFProperty(IOPMrootDomain, "SleepDisabled")` ~1–2 seconds after reset and re-issue `pmset -a disablesleep 0` once if the kernel property is still `true`.

3. **Respecting external `SleepDisabled = 1` vs unconditional reset (design choice for [#6](https://github.com/Jbmanllr/caffeine/issues/6)):**
   - During read-only inspection on the development Mac, `SleepDisabled` was already `1` (set externally).
   - Two clean policies exist for boot/crash reconciliation:
     - **Dirty-marker scoped reset (recommended):** Daemon creates `/var/db/caffeine/lease-active` (root-owned, `fsync`ed) *before* executing `pmset -a disablesleep 1` and removes it *after* `pmset -a disablesleep 0`. On boot or daemon restart, it resets `disablesleep 0` whenever the dirty marker exists (proving Caffeine raised it), while leaving externally managed `SleepDisabled = 1` untouched (and exposing `external_sleep_disabled: bool` in `Status` so the UI can warn the user and offer a one-click reset).
     - **Unconditional reset:** Daemon always forces `disablesleep 0` at boot/restart if `SleepDisabled == true`. Simpler, but overwrites intentional manual `sudo pmset -a disablesleep 1` usage by power users.

---

## Primary Sources Cited

- **Apple macOS SDK Headers** (Xcode SDK at `$(xcrun --show-sdk-path)`, inspected on macOS `arm64` build `26B131`):
  - `IOKit.framework/Headers/pwr_mgt/IOPMLib.h` (`IOPMAssertionCreateWithName`, `kIOPMAssertPreventUserIdleSystemSleep`, `kIOPMAssertPreventUserIdleDisplaySleep`, `kIOPMAssertNetworkClientActive`, `kIOPMAssertionTypePreventSystemSleep`, `IORegisterForSystemPower`, `IOAllowPowerChange`, `IOPMGetThermalWarningLevel`, `kIOPMThermalWarningNotificationKey`)
  - `IOKit.framework/Headers/pwr_mgt/IOPM.h` (`kAppleClamshellStateKey`, `kAppleClamshellCausesSleepKey`, `kIOPMMessageClamshellStateChange`, `kClamshellStateBit`, `kClamshellSleepBit`)
  - `IOKit.framework/Headers/pwr_mgt/IOPMLibDefs.h` (`kPMSetClamshellSleepState`)
  - `IOKit.framework/Headers/IOKitLib.h` (`kIOMainPortDefault`, `IONotificationPortCreate`, `IONotificationPortSetDispatchQueue`, `IONotificationPortGetRunLoopSource`, `IOServiceAddInterestNotification`, `IORegistryEntryCreateCFProperty`)
  - `IOKit.framework/Headers/IOMessage.h`, `IOKit/IOReturn.h`, `IOKit/IOKitKeys.h` (`iokit_family_msg`, `sub_iokit_powermanagement = err_sub(13)`, `kIOGeneralInterest`, `kIOAppPowerStateInterest`)
  - `ServiceManagement.framework/Headers/SMAppService.h` & `SMErrors.h` (`SMAppService.daemon(plistName:)`, code-signing & notarization requirements, legacy `/Library/LaunchDaemons` behavior, `statusForLegacyPlist(at:)`, `kSMErrorInvalidSignature`)
  - `CoreGraphics.framework/Headers/CGDirectDisplay.h` & `CGDisplayConfiguration.h` (`CGGetOnlineDisplayList`, `CGGetActiveDisplayList`, `CGDisplayIsBuiltin`, `CGDisplayRegisterReconfigurationCallback`, `CGDisplayRemoveReconfigurationCallback`, `CGDisplayChangeSummaryFlags`)
  - `Security.framework/Headers/SecCode.h` (`SecCodeCopyGuestWithAttributes`, `kSecGuestAttributeAudit`)
  - `usr/include/sys/un.h`, `sys/ucred.h`, `sys/event.h` (`SOL_LOCAL`, `LOCAL_PEERCRED`, `LOCAL_PEERPID`, `LOCAL_PEERTOKEN`, `struct xucred`, `EVFILT_PROC`, `NOTE_EXIT`)
- **Apple Open-Source Distributions** (`github.com/apple-oss-distributions`):
  - `xnu` (`xnu-12377.1.9`): `iokit/Kernel/IOPMrootDomain.cpp`, `iokit/Kernel/RootDomainUserClient.cpp`, `bsd/kern/kern_event.c` (`filt_procattach`)
  - `PowerManagement` (`PowerManagement-1846.0.25.0.1`): `pmset/pmset.m`, `pmconfigd/PMAssertions.c`, `pmconfigd/PMAssertions.h`, `pmconfigd/PMSettings.m`, `pmconfigd/PMDisplay.m`, `pmconfigd/pmconfigd.m`
  - `IOKitUser` (`main`): `pwr_mgt.subproj/IOPMEnergyPrefs.c`, `pwr_mgt.subproj/IOPMLib.c`, `pwr_mgt.subproj/IOPMLibPrivate.h`
  - `sudo` (`main`): `files/sudoers` (`#includedir /private/etc/sudoers.d`)
- **macOS Man Pages & Read-Only System Inspection** (Apple Silicon `arm64`):
  - `pmset(1)`, `caffeinate(8)`, `launchd.plist(5)`, `launchctl(1)`, `launch(3)`, `unix(4)`, `kqueue(2)`, `sudoers(5)`, `ld(1)`
  - Read-only inspection: `pmset -g`, `pmset -g custom`, `pmset -g assertions`, `ioreg -r -k AppleClamshellState`, `plutil -p /Library/Preferences/com.apple.PowerManagement*.plist`, `plutil -p /System/Library/LaunchDaemons/com.apple.powerd.plist`, `nm -u /usr/bin/pmset`
- **Rust Crate Primary Sources**:
  - `madsmtm/objc2` (`v0.3.2`): `objc2-io-kit` (`docs.rs/objc2-io-kit/0.3.2`), `objc2-core-graphics` (`docs.rs/objc2-core-graphics/0.3.2`), `objc2-core-foundation`, `dispatch2`
  - `rust-lang/libc` (`src/unix/bsd/apple/mod.rs`) and `rust-lang/rust` (`library/std/src/sys/net/connection/socket/unix.rs`)
