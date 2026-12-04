# Research: Safe App Suspension, Memory Eviction, Browser Tab Discarding, and Low Power Mode on macOS

**Ticket:** [#4 — Research safe App Suspension, memory eviction, browser tab discarding, and Low Power Mode on macOS](https://github.com/Jbmanllr/caffeine/issues/4)
**Target environment:** Modern Apple Silicon macOS (SIP enabled, unsandboxed native Rust menu-bar utility outside the Mac App Store, with a one-time-installed privileged helper daemon).
**Verification baseline:** Primary sources (Apple Developer Documentation, macOS SDK headers, Apple OSS `xnu` / `PowerManagement` / `system_cmds` source, Chromium upstream source, Chrome Security/Developer docs) supplemented by read-only local inspection on Apple Silicon (`arm64`, macOS 27.2.1 / build `26B131`, Google Chrome `158.0.8127.108`).

---

## Executive Summary & Recommendations

| Mechanism | Frees CPU / Battery? | Frees RAM Immediately? | SIP-Safe & Unsandboxed? | Stability / Data-Safety | v1 Recommendation |
| --- | --- | --- | --- | --- | --- |
| **Low Power Mode** (`pmset` via helper) | High (caps P-core freq/package power & GPU; lowers fan curve) | No | Yes (root helper) | High — safe for CLI **Watched Processes**; slows heavy multi-core builds | **Include in v1** (configurable: Off / Battery-only `-b` / Always `-a`, with tri-state `0`/`1`/`2` snapshot & restore) |
| **Graceful Quit + Optional Relaunch** (`NSRunningApplication.terminate` + `NSWorkspace.openApplication`) | **100%** | **100%** (heap, compressed, wired Metal/GPU, all helpers & XPC) | Yes (user-space, no TCC Automation prompt) | **Highest** — honors unsaved-work prompts, clean socket/audio/GPU teardown, zero crash-freeze risk | **Include in v1** as the primary **App Suspension** mechanism (never auto-escalate to `forceTerminate()`) |
| **Soft Background Throttling** (`setpriority(PRIO_DARWIN_PROCESS, pid, PRIO_DARWIN_BG)`) | Partial (confines threads to E-cores, throttles disk/socket I/O) | No (0%) | Yes (same-UID user-space) | High — keeps IPC/WindowServer/audio alive; misses Safari WebKit XPC | **Optional / Deferred** (safer fallback than `SIGSTOP`, but does not free RAM or stop all wakeups) |
| **`SIGSTOP` / `SIGCONT` Process Freezing** | High for Chromium `ppid` tree; broken/incomplete for Safari XPC | **No (0% immediate)** — relies passively on VM compressor under pressure; wired/Metal stays pinned | Yes (same-UID `kill(2)`) | **Fragile** — WindowServer beachballs, CoreAudio glitches, Metal/clamshell bugs, GPU watchdog kills, WebSocket drops, **permanent freeze if controller crashes** | **Out of scope for v1** (if ever revisited post-v1, requires helper-hosted crash-recovery `SIGCONT` watchdog + audio/Watched-Process exclusions) |
| **OS Memory Eviction (`purge`, `memorystatus_control`)** | No (worse: `purge` increases SSD I/O) | **No** for anonymous app heap (`purge` flushes file cache only; `memorystatus_control` has no safe macOS evict verb) | `purge` needs root; `memorystatus_control` needs root or Apple-private entitlement | **Harmful / Unsupported** — `purge` slows **Watched Processes**; Jetsam kills processes | **Reject / Do not implement** |
| **Browser Tab Discarding** (AppleScript / CDP / Extension) | Only if browser discards tabs | Yes (renderer heaps only) | AppleScript & CDP **cannot** discard tabs; CDP blocked on Chrome 136+ default profile | Extension (`chrome.tabs.discard`) works but adds high distribution/UX/maintenance burden | **Out of scope for v1** (recommend built-in Chrome Memory Saver instead; optional v2 companion extension) |

---

## 1. Programmatic macOS Low Power Mode

### 1.1 APIs, Privileges, and the `lowpowermode` vs `powermode` Tri-State Trap

1. **Reading state (unprivileged, public API):**
   - `NSProcessInfo.processInfo.isLowPowerModeEnabled` (`@property (readonly, getter=isLowPowerModeEnabled) BOOL lowPowerModeEnabled`, available since macOS 12.0) and `NSProcessInfoPowerStateDidChangeNotification` expose the live Low Power Mode state to user-space apps (`MacOSX.sdk/.../Foundation.framework/Headers/NSProcessInfo.h`, L494–512).
   - There is **no public Cocoa or IOKit API to write** Low Power Mode. Public `IOKit.framework/Headers/pwr_mgt/IOPMLib.h` and `IOPM.h` do not expose `kIOPMLowPowerModeKey` or `IOPMSetPMPreferences()`.
2. **Writing state (requires root via `/usr/bin/pmset`):**
   - `pmset` writes `kIOPMLowPowerModeKey` via private `IOPMSetPMPreferences()` (`apple-oss-distributions/PowerManagement`, `pmset/pmset.m` L762–771) and rejects unprivileged callers with `kIOReturnNotPrivileged` (`man pmset`: *"pmset must be run as root in order to modify any settings."*).
   - Because `caffeine` already uses a one-time-installed root privileged helper daemon for lid-closed power management, toggling Low Power Mode requires **no additional user permissions**.
   - Scope flags: `-b` (battery only), `-c` (AC/charger only), `-a` (both battery and AC).
3. **Critical `lowpowermode` vs `powermode` tri-state behavior on MacBook Pro / Pro–Max–Ultra Macs:**
   - Apple's `pmset/pmset.m` (L134–136, L1143–1154, L4422–4500) reveals that macOS stores Low Power Mode and High Power Mode under the **same** underlying preference key (`kIOPMLowPowerModeKey`) with values:
     - `0` = Automatic (default)
     - `1` = Low Power Mode
     - `2` = High Power Mode (only on hardware where `IOPMFeatureIsAvailable(kIOPMHighPowerModeKey, ...)` is true — e.g., MacBook Pro with M-series Pro/Max chips, Mac mini Pro, Mac Studio).
   - When displaying settings (`pmset -g` / `pmset -g custom`), `pmset` prints `powermode` (`0`/`1`/`2`) if the machine supports `highpowermode`, and `lowpowermode` (`0`/`1`) otherwise (`pmset.m` L1148–1153; confirmed locally on `arm64` macOS where `pmset -g cap` lists both `lowpowermode` and `highpowermode`, and `pmset -g custom` outputs `powermode 0` under both `Battery Power:` and `AC Power:`).
   - **Restoration requirement:** `caffeine` **must not** naively save a boolean `isLowPowerModeEnabled` and later run `pmset -a lowpowermode 0`. On a MacBook Pro configured with High Power Mode on AC (`powermode 2`), restoring `0` would silently clobber High Power Mode back to Automatic. Instead, before activating Low Power Mode, `caffeine`'s helper must parse and persist the exact per-power-source integer (`0`, `1`, or `2`) from `pmset -g custom` for both Battery (`-b`) and AC (`-c`), and restore those exact values (using `powermode <val>` when `highpowermode` is supported or `lowpowermode <val>` otherwise) on lid open, session end, or helper crash recovery.

### 1.2 Real Hardware & Scheduler Effects on Apple Silicon

- **Apple official specification** ([About Power Modes on your Mac](https://support.apple.com/en-us/101613)): Low Power Mode reduces system energy consumption to extend battery life, and on macOS Sequoia 15.1+ on supported actively cooled Macs also reduces fan noise and overall power draw when a Mac is left running continuously.
- **CPU / GPU power & frequency behavior** (empirical `powermetrics` measurements on Apple Silicon by Howard Oakley, *The Eclectic Light Company*, [Last Week on My Mac: Power throttle](https://eclecticlight.co/2025/01/12/last-week-on-my-mac-power-throttle/) and [Tune for Performance: Core types](https://eclecticlight.co/2024/12/17/tune-for-performance-core-types/)):
  - On Apple Silicon, macOS maps threads by Quality of Service (QoS): `Background` QoS (`QoS 9`) runs strictly on Efficiency (E) cores, while higher QoS threads (`Default`, `Utility`, `UserInitiated`, `UserInteractive`) run on Performance (P) cores first and overflow to E-cores ([Tuning your code's performance for Apple silicon](https://developer.apple.com/documentation/apple-silicon/tuning-your-code-s-performance-for-apple-silicon)).
  - In Low Power Mode on modern Apple Silicon (e.g., M4 Pro measured at 24 ms `powermetrics` resolution), macOS enforces a **two-stage P-core power-throttling regime**:
    1. An immediate upper P-core cluster frequency ceiling (e.g., 3,624 MHz vs 4,512 MHz peak in Automatic mode) for light/medium thread counts (1–5 threads), reducing per-core power draw (~2.5 W vs ~3 W/thread).
    2. A dynamic package-power cap under heavy multi-thread load (7+ threads), progressively stepping P-core frequencies down (e.g., to ~2,616–3,096 MHz) to hold total CPU core power around ~14 W instead of 32+ W in Automatic mode — preventing fans from ramping up.
  - On Pro/Max chips, Low Power Mode also significantly caps peak GPU power draw, while system-wide cooperative observers (`NSProcessInfoPowerStateDidChangeNotification`) defer background indexing, iCloud sync, Time Machine backups, and discretionary `NSURLSession` transfers. Display brightness/ProMotion refresh reductions also apply, though the internal display is already off while the lid is closed.

### 1.3 Does Low Power Mode Harm **Watched Processes** (CLI Coding Agents)?

- **Reliability / correctness: Safe.** Terminal/CLI coding agents (e.g., Claude Code, Node.js, Python, `git`, `cargo`, `swiftc`, `xcodebuild`) execute at normal/default QoS and make standard non-discretionary outbound HTTPS/SSE/WebSocket connections. Low Power Mode does **not** kill processes, suspend network sockets, or throttle interactive/non-discretionary API calls.
- **Performance trade-off: Acceptable and often desirable in clamshell mode.**
  - While an agent is waiting on remote LLM API inference or tool I/O, Low Power Mode has **negligible latency impact**.
  - During CPU-saturated local build/test phases (`cargo build --release`, `xcodebuild`, large TypeScript/Vitest runs), the P-core frequency and package-power cap will modestly lengthen wall-clock compile/test duration in exchange for cutting CPU heat and wattage roughly in half — directly reducing thermal buildup and battery drain while the lid is closed.
- **Configuration recommendation for v1:** Expose Low Power Mode as a first-class configurable setting (e.g., `Off` | `On battery only (-b)` | `Always (-a)`), defaulting to `On battery only` when a lid-closed wake session starts, with exact pre-session `powermode` restoration on exit.

---

## 2. `SIGSTOP` / `SIGCONT` Suspension of Targeted GUI **Suspended Apps**

### 2.1 Multi-Process App Architectures & Process Tree Discovery on macOS

Modern macOS GUI apps are rarely single-PID processes, and **no single public macOS API reliably discovers all subprocesses for every app family**:

1. **`NSRunningApplication` bundle-ID lookup is insufficient:**
   - Calling `NSRunningApplication.runningApplications(withBundleIdentifier: "com.google.Chrome")` returns **only** the main browser process.
   - Local inspection of bundle `Info.plist` files confirms that Chromium and Electron helpers are nested `.app` bundles with **distinct** `CFBundleIdentifier` values and `LSUIElement = 1`:
     - Google Chrome (`com.google.Chrome`) spawns `com.google.Chrome.helper`, `com.google.Chrome.helper.renderer`, and `com.google.Chrome.framework.AlertNotificationService`.
     - Visual Studio Code (`com.microsoft.VSCode`) spawns `com.microsoft.VSCode.helper` (GPU, Plugin, Renderer).
   - **Freezing only the main Chromium process is actively broken:** Chromium's own macOS startup code (`chromium/chromium`, `content/app/mac_init.mm` L28–31) explicitly registers `NSAppSleepDisabled = @YES` in `NSUserDefaults`, citing `crbug.com/41406192`: *"Don't allow the browser process to enter AppNap. Doing so will result in large number of queued IPCs from renderers, potentially so many that Chrome is unusable for a long period after returning from sleep."* Sending `SIGSTOP` only to the main PID reproduces this exact IPC-backlog pathology.
2. **Chromium & Electron process trees (`libproc` `ppid` / `pgid`):**
   - Live read-only `ps -axo pid,ppid,pgid,uid,stat,comm` inspection confirms that Chrome's main process (`PID 78269`, `PPID 1`, `PGID 78269`) spawns renderer, GPU, and utility helpers with matching `PPID = 78269` and `PGID = 78269`. These can be discovered via `<libproc.h>` (`proc_listchildpids()` walked recursively, or `proc_listpgrppids()`).
   - **Detached helper:** `chrome_crashpad_handler` double-forks into its own process group with `PPID = 1` (detached so it can capture crashes; benign if skipped).
   - **Collateral-freeze hazard (critical):** Live inspection also revealed Chrome's `PPID` and `PGID` contain **Native Messaging hosts** such as `/Applications/Claude.app/Contents/Helpers/chrome-native-host` and browser extension hosts. More severely, if a user ever targets an Electron IDE (VS Code, Cursor) or terminal that spawned a **Watched Process** (e.g., Claude Code or a test runner), blindly signaling the `ppid` tree or `kill(-pgid, SIGSTOP)` would **freeze the Watched Process itself**. Any tree traversal would have to exclude all **Watched Process** PIDs plus their ancestor and descendant chains.
3. **Safari, WebKit, and XPC-based native macOS apps (`PPID = 1`, separate `PGID`):**
   - Live inspection confirms that **every** WebKit renderer, GPU, and network process (`com.apple.WebKit.WebContent`, `com.apple.WebKit.GPU`, `com.apple.WebKit.Networking`), as well as App Extensions (`.appex`) and media decoders (`VTDecoderXPCService`), is spawned by `launchd` with **`PPID = 1`** and its **own session/process group** (`PGID = PID`, status `Ss`).
   - Consequently, `proc_listchildpids(safari_pid)` and `proc_listpgrppids(safari_pgid)` find **zero** WebKit renderer/GPU/network processes.
   - Associating `launchd`-spawned XPC services back to a host app requires undocumented/private interfaces (`responsibility_get_pid_responsible_for_pid` in `libquarantine.dylib` or private XNU coalition APIs like `PROC_PIDCOALITIONINFO`), which are unsupported and brittle across macOS updates.

### 2.2 Permission Model (`kill(2)` vs Mach `task_suspend2()`)

- **POSIX `kill(pid, SIGSTOP)` / `kill(pid, SIGCONT)` works without root or SIP changes:**
  - Verified in XNU `bsd/kern/kern_sig.c` (`cansignal_nomac()`, L301–361): a non-root process can signal any target process whose real or saved UID matches the sender's real or effective UID (subject to MACF/sandbox policy; unsandboxed user-space processes pass). All user GUI apps and their user-space helpers run under the logged-in user's UID (e.g., `501`).
  - A root helper daemon can also send `SIGSTOP`/`SIGCONT` (`kauth_cred_issuser(uc_src)` at `kern_sig.c` L320), which is relevant for crash-safe resumption.
- **Why Mach `task_suspend()` / `task_suspend2()` is unusable under SIP:**
  - In XNU (`osfmk/kern/task.c` L4233–4255), Mach task suspension binds a kernel suspension count to a Mach send right held in the caller's IPC space — meaning **if the suspending controller crashes, XNU automatically releases the send right and resumes the target task**.
  - However, calling `task_for_pid()` to acquire another process's `TASK_FLAVOR_CONTROL` port passes through `mac_proc_check_get_task()` (`bsd/vm/vm_unix.c`), where **Hardened Runtime, AMFI, and SIP** unconditionally deny access (`KERN_FAILURE` / `EPERM`) to all production-signed third-party and Apple apps lacking `com.apple.security.get-task-allow` (Chrome, Safari, Slack, VS Code, etc.) unless SIP is disabled ([Apple Hardened Runtime / Debugging Tool Entitlement](https://developer.apple.com/documentation/bundleresources/entitlements/com.apple.security.cs.debugger)).
  - Therefore, on SIP-enabled macOS, process freezing is restricted to POSIX `SIGSTOP`, which has **no kernel auto-resume on controller exit**.

### 2.3 Real Failure Modes of `SIGSTOP` on macOS GUI Apps

1. **WindowServer / SkyLight Mach IPC overflow & hangs:**
   - A `SIGSTOP`ped GUI app stops draining its WindowServer Mach event port. SkyLight drops/clears queued client datagrams (`Clearing datagram buffer for cid ...`) and flags the connection as unresponsive ("Application Not Responding" / spinning beachball / `spindump` hang traces).
   - Any other app (including Finder or a foreground tool) making a synchronous IPC call into the frozen app — promised `NSPasteboard` clipboard data, Accessibility (`AXUIElement`) queries, Apple Events, or Services — stalls until timeout.
2. **Non-atomic multi-process stopping & Chromium GPU watchdog kills:**
   - Stopping 30–80 Chromium helper PIDs sequentially via `kill(pid, SIGSTOP)` leaves a window where some processes run while peers are frozen, triggering IPC stalls or renderer-unresponsive prompts.
   - Chromium's `GpuWatchdogThread` (`gpu/ipc/service/gpu_watchdog_thread.cc` L323–449) monitors watched-thread progress against wall-clock `base::Time::Now()` deadlines (`next_on_watchdog_timeout_time_`) and terminates the GPU process (`TerminateCurrentProcessImmediately(RESULT_CODE_HUNG)`) if a task appears hung. Freezing the GPU process out of sync with the browser process — or resuming after a wall-clock jump while an armed GPU task is mid-flight — can cause GPU process crashes and lost WebGL/Canvas contexts.
3. **CoreAudio HAL (`coreaudiod`) glitches:**
   - If a **Suspended App** has an active `AudioDeviceIOProc` (browser tab playing video/audio, Slack huddle, Meet/Zoom call, Spotify), `SIGSTOP` halts the real-time audio render thread without detaching from the CoreAudio HAL. `coreaudiod` experiences missed real-time IO deadlines, producing buffer underruns, crackling, repeating audio loops, or elevated `coreaudiod` CPU usage until the client resumes or exits.
4. **Apple Silicon GPU / Metal (`IOGPU` / `AGX`) & clamshell display reconfiguration:**
   - Closing the MacBook lid triggers a display reconfiguration as the built-in panel powers down. A process `SIGSTOP`ped mid-frame while holding `CAMetalLayer` drawables, `IOSurface` locks, or in-flight `MTLCommandBuffer` submissions cannot handle `CGDisplayReconfiguration` or Metal surface invalidation, risking blank/corrupted windows or GPU context loss on resume. Meanwhile, any AGX/Metal GPU buffers remain **wired** in RAM for the entire suspension.
5. **TCP, TLS, WebSocket, and QUIC connection drops:**
   - While frozen, the XNU TCP stack continues ACKing data only until the socket receive buffer fills (`TCP ZeroWindow`). Remote endpoints time out application-layer keepalives (WebSocket ping/pong, HTTP/2 PING, QUIC idle timeouts — typically 30–120 seconds). Upon `SIGCONT`, real-time apps (Slack, Discord, web dashboards) hit a reconnect storm, dropped transfers, or stale session tokens.
6. **Catastrophic crash-safety hazard (permanently frozen apps):**
   - Because POSIX `SIGSTOP` is sticky and not tied to the caller's lifetime, if `caffeine` crashes (`SIGKILL`, panic, OOM, or update restart) while apps are stopped, every **Suspended App** remains **permanently frozen (`T` state)** with a beachball until manually resumed via `kill -CONT` or system reboot.
   - **Mandatory crash-safe architecture if `SIGSTOP` is ever built:**
     1. Write a durable, atomic state file (e.g., `/Library/Application Support/caffeine/suspended_pids.json`) recording `{ pid, pbi_start_tvsec, pbi_start_tvusec, bundle_id }` **before** sending any `SIGSTOP`.
     2. Have an **independent watchdog process** (naturally `caffeine`'s privileged `launchd` helper daemon) monitor the UI app via `kqueue` (`EVFILT_PROC` + `NOTE_EXIT`) or XPC connection invalidation.
     3. On UI-app death, helper restart, or lid-open event, iterate persisted records, verify each PID's `pbi_start_tvsec`/`pbi_start_tvusec` via `proc_pidinfo(..., PROC_PIDTBSDINFO, ...)` (guarding against PID reuse), and send `SIGCONT` (which is harmless/no-op if already running, per XNU `kern_sig.c` L2460–2470).

### 2.4 Gentler Kernel Alternatives: App Nap and `PRIO_DARWIN_BG`

- **Automatic App Nap is ineffective for Chromium/Electron:** While Apple's App Nap throttles CPU, timers, and I/O for hidden/occluded native apps ([Energy Efficiency Guide for Mac Apps: Extend App Nap](https://developer.apple.com/library/archive/documentation/Performance/Conceptual/power_efficiency_guidelines_osx/AppNap.html)), Chromium explicitly disables it via `NSAppSleepDisabled = @YES` (`content/app/mac_init.mm` L31), covering Chrome, Arc, Brave, Edge, Slack, VS Code, and Discord. Calling `NSRunningApplication.hide()` alone therefore will not nap Chromium/Electron apps.
- **`PRIO_DARWIN_BG` (`taskpolicy -b -p <pid>`) as a soft-throttle middle ground:**
  - Note an important discrepancy between documentation and XNU source: the 1993 `man setpriority` page claims `who` must be `0` for `PRIO_DARWIN_PROCESS`, yet `apple-oss-distributions/system_cmds/taskpolicy/taskpolicy.c` (L203–212) calls `setpriority(PRIO_DARWIN_PROCESS, pid, PRIO_DARWIN_BG)` on arbitrary PIDs, and XNU's `bsd/kern/kern_resource.c` (`do_background_proc()`, L1216–1264) explicitly permits **unprivileged same-UID** processes to toggle `TASK_POLICY_DARWIN_BG` on peer PIDs (`prio = PRIO_DARWIN_BG` to enable, `prio = 0` to restore).
  - Per XNU `osfmk/kern/task_policy.c` (L963–1088) and `kern_resource.c` (L1290–1310), `TASK_POLICY_DARWIN_BG` sets `tep_lowpri_cpu = 1` (confining threads to Apple Silicon E-cores at lowest scheduling priority), applies throttled disk I/O (`tep_bg_iotier`), and marks open/new sockets as `TRAFFIC_MGT_SO_BACKGROUND` — **without** freezing Mach IPC, WindowServer, watchdogs, or causing beachballs.
  - **Limitations:** Frees **0 bytes of RAM**, still misses `launchd`-spawned Safari WebKit XPC processes (`PPID = 1`), and allows background JS/Electron loops to keep burning E-core CPU and waking the radio. Useful only as a potential low-risk CPU-throttling fallback, not as a RAM-reclamation solution.

---

## 3. Graceful Quit (`NSRunningApplication.terminate`) & Optional Relaunch vs `SIGSTOP`

### 3.1 How Graceful Quit Works on Unsandboxed macOS

- **API:** `-[NSRunningApplication terminate]` (`AppKit.framework/Headers/NSRunningApplication.h` L152–153; [Apple Docs](https://developer.apple.com/documentation/appkit/nsrunningapplication/terminate())).
  - Equivalent to choosing **Quit** (Cmd+Q): triggers the target app's standard `applicationShouldTerminate:` lifecycle, allowing it to flush databases, serialize open tabs/windows, close sockets/audio streams cleanly, and release GPU/Metal allocations.
  - **Permissions:** Apple explicitly notes that *sandboxed* apps cannot use `terminate()` on other apps (it returns `NO`). For an **unsandboxed** app like `caffeine`, `NSRunningApplication.terminate()` works directly without requiring per-app AppleScript / TCC Automation (`kTCCServiceAppleEvents`) consent prompts (whereas shelling out to `osascript` or sending raw `NSAppleEventDescriptor` events triggers per-app Automation prompts, which macOS 27.3+ makes even stricter with per-action consent options).
- **Safe handling of refusals & timeouts (never auto-`forceTerminate()`):**
  - `terminate()` is asynchronous: returning `YES` only means the request was sent. An app with unsaved documents, active downloads, or a web page `beforeunload` handler may return `NSTerminateCancel` or `NSTerminateLater` (waiting on a modal save sheet that the user cannot see with the lid closed).
  - `caffeine` must observe `isTerminated` (KVO) or `NSWorkspaceDidTerminateApplicationNotification` (`NSWorkspace.h` L291) up to a bounded timeout (e.g., 5–10 s). If the app has not exited, **leave it running and log/surface it as skipped** — never escalate automatically to `forceTerminate()`, which sends an abrupt `SIGKILL`-style termination that risks data loss and corrupts browser session files.
  - **Verified Chrome "Warn Before Quitting (⌘Q)" detail:** In `chromium/chromium` (`chrome/browser/app_controller_mac.mm` L1014–1025), Chrome's "Hold ⌘Q to Quit" confirmation (`prefs::kConfirmToQuitEnabled`) explicitly checks `if (!event || CommandForKeyEvent(event).chrome_command != IDC_EXIT) return ConfirmQuitResultNotPrompted;`. Programmatic `NSRunningApplication.terminate()` therefore **does not get stuck** on Chrome's Hold-⌘Q toast, while still safely respecting real `beforeunload` / active-download blocks!

### 3.2 Optional Relaunch & Session-Restore Ergonomics

- **API:** `-[NSWorkspace openApplicationAtURL:configuration:completionHandler:]` with `NSWorkspaceOpenConfiguration` (`NSWorkspace.h` L151–196; [Apple Docs](https://developer.apple.com/documentation/appkit/nsworkspace/openapplication(at:configuration:completionhandler:))).
  - Configure `activates = NO` (and optionally `hides = YES`) and `promptsUserIfNeeded = NO` so relaunching previously-quit **Suspended Apps** on lid open does not steal keyboard focus or block on UI prompts.
  - Only relaunch apps that `caffeine` **actually confirmed terminated** during the wake session (persisted in session state so even if `caffeine` restarts, it knows what it closed).
- **Per-app session restoration reality:**
  - **Chrome / Chromium-based browsers (Brave, Edge, Vivaldi):** By default on macOS, `SessionStartupPref::GetDefaultStartupType()` (`chrome/browser/prefs/session_startup_pref.cc` L68–84) opens the New Tab Page after a clean quit unless the user has enabled *Settings → On startup → Continue where you left off*. **Crucial primary-source finding:** Chromium's `chrome/browser/ui/startup/startup_browser_creator.cc` (L1057–1065) and `chrome/common/chrome_switches.h` (L667–669) honor the `--restore-last-session` switch on macOS, overriding the startup pref to `SessionStartupPref::LAST` for existing profiles! Because `caffeine` is unsandboxed, passing `configuration.arguments = ["--restore-last-session"]` in `NSWorkspaceOpenConfiguration` (ignored only for sandboxed callers, per `NSWorkspace.h` L184) cleanly restores all normal Chrome windows and tabs **even under Chrome's default settings**. *(Caveats: Incognito windows are intentionally never persisted across quits; unsaved in-memory web form state resets on reload.)*
  - **Arc:** Persists pinned tabs, Spaces, and open tabs automatically across quit/relaunch.
  - **VS Code / Cursor:** Hot Exit (`files.hotExit = "onExit"`) and `window.restoreWindows = "all"` preserve open workspaces and even unsaved editor buffers cleanly across graceful quits. *(Caution: users should avoid adding an IDE to **Suspended Apps** if it hosts a **Watched Process** inside its integrated terminal.)*
  - **Slack / Discord / Mail / Figma:** Cloud-backed state; relaunch restores channels/workspaces cleanly without crash dialogs.
  - **Safari:** Restores prior windows/tabs if macOS System Settings → Desktop & Dock → *"Close windows when quitting an application"* is disabled (or via Safari's *"Safari opens with: All windows from last session"* setting).

### 3.3 Direct Comparison: Graceful Quit + Optional Relaunch vs `SIGSTOP` / `SIGCONT`

| Dimension | Graceful Quit + Optional Relaunch | `SIGSTOP` / `SIGCONT` |
| --- | --- | --- |
| **Immediate RAM freed** | **100%** (all anonymous heap, compressed pool, wired Metal/GPU surfaces, renderer/GPU/WebKit XPC processes) | **0%** immediately (passive compressor aging only under pressure; wired Metal/GPU stays pinned) |
| **CPU & battery freed** | **100%** (zero timers, zero wakeups, zero helper/XPC leaks) | High for Chromium `ppid` tree; incomplete for Safari/XPC apps (`PPID = 1`) |
| **Multi-process / XPC completeness** | **Complete** — macOS & target app tear down all helpers and XPC services cleanly | **Incomplete** — misses `launchd` XPC services (WebKit) and risks freezing nested Native Messaging / **Watched Processes** |
| **Audio / Metal / WindowServer safety** | **Clean** — HAL IOProcs, Metal surfaces, and SkyLight connections detach normally | **Fragile** — CoreAudio underruns, WindowServer datagram overflow/beachballs, Metal/clamshell glitches, GPU watchdog kills |
| **Crash safety if `caffeine` dies** | **100% safe** — closed apps simply stay closed and can be reopened normally | **Dangerous** — apps stay permanently frozen (`T` state) unless an independent watchdog guarantees `SIGCONT` |
| **UX trade-off on lid open** | 2–5 s relaunch & tab reload; Incognito windows and unsaved SPA form state not preserved | Instant window presence (if it didn't crash/glitch), followed by WebSocket reconnect storms and swap-in stutter |

---

## 4. Genuine Memory Eviction & Browser Tab Discarding Without Disabling SIP

### 4.1 What XNU's VM Compressor & Swap Actually Do to `SIGSTOP`ped Processes

Verified against Apple OSS XNU (`osfmk/vm/vm_compressor.c`, `doc/vm/memorystatus_notify.md`, `doc/vm/memorystatus.md`) and live Apple Silicon `sysctl` telemetry:

1. **macOS uses `VM_PAGER_COMPRESSOR_WITH_SWAP`, not iOS's app freezer:**
   - In `osfmk/vm/vm_compressor.c` (L161–173), `XNU_TARGET_OS_OSX` sets `vm_compressor_mode = VM_PAGER_COMPRESSOR_WITH_SWAP`, whereas `VM_PAGER_FREEZER_DEFAULT` (`CONFIG_FREEZE`) is guarded under `#if !XNU_TARGET_OS_OSX` (embedded/iOS/iPadOS).
   - Live `sysctl` on Apple Silicon macOS confirms `vm.compressor.compactor.swapouts_queued_freezer: 0` alongside millions of pressure-driven swapouts (`vm.compressor.compactor.swapouts_queued_pressure: 10015486`, dynamic encrypted swap in `/System/Volumes/VM`).
2. **`SIGSTOP` does not evict memory:**
   - Stopping a process frees **zero bytes** immediately. Its untouched anonymous pages simply stop having their reference bits set, so they gradually age from the VM active queue to the inactive queue.
   - Only when active **Watched Processes** allocate enough memory to deplete free pages does `vm_pageout` compress inactive anonymous pages into the in-RAM VM compressor pool (`vm_pageout_compress_page`, `osfmk/vm/vm_pageout.c` L4311). Compressed pages **still consume RAM** (roughly 2:1–3:1 compression depending on entropy).
   - Writing compressed segments out to encrypted SSD swap only triggers once `AVAILABLE_NON_COMPRESSED_MEMORY` falls below `VM_PAGE_COMPRESSOR_SWAP_THRESHOLD` (`0.4 * AVAILABLE_MEMORY` on macOS; swapper unthrottled at `0.29 * AVAILABLE_MEMORY`, per `xnu/doc/vm/memorystatus_notify.md`).
3. **Wired memory is never evicted while the process lives:**
   - Wired kernel/GPU allocations (Metal textures, `IOSurface`s, IOGPU/AGX command buffers, CoreAudio ring buffers) are **neither compressible nor swappable**. A `SIGSTOP`ped Chrome GPU process or WebGL tab keeps its wired allocations pinned until the process exits.
4. **Swap-exhaustion hazard:**
   - If the compressor and `/System/Volumes/VM` swap fill under heavy **Watched Process** load, XNU's no-paging-space handler (`bsd/kern/kern_memorystatus.c` `memstat_perform_no_paging_space_action`) suspends or kills the largest compressed process (`PROC_FLAG_PC_SUSP` / `PROC_FLAG_PA_SUSP`), which can hit a **Watched Process** if `SIGSTOP`ped apps still occupy compressor/wired memory.

### 4.2 Why `memorystatus_control()` and `purge(8)` Are Dead Ends (or Actively Harmful)

- **`memorystatus_control()` syscall (`bsd/kern/kern_memorystatus.c` L222–450, `bsd/sys/kern_memorystatus.h` L26–63):**
  - Requires **root** (`kauth_cred_issuser`) or the Apple-private entitlement **`com.apple.private.memorystatus`** (unobtainable by third-party apps without disabling SIP/AMFI).
  - Even as root, `memorystatus_control()` is an **embedded/iOS Jetsam & Freezer** control plane: `CONFIG_FREEZE` (`MEMORYSTATUS_CMD_FREEZER_CONTROL`) and most jetsam-limit commands are embedded-oriented (`#if CONFIG_FREEZE` / `#if CONFIG_JETSAM`), and the syscall exposes **no** command on macOS to cleanly compress/swap a target PID's anonymous RAM without killing it. Setting a low jetsam memory limit causes abrupt **Jetsam `SIGKILL`s**, not safe memory eviction.
- **`purge(8)` (`man purge`, `bsd/vfs/vfs_syscalls.c` `vfs_purge()` L14580–14595):**
  - Requires root (`!kauth_cred_issuser` returns `EPERM`).
  - Literally calls only `vfs_iterate(..., vfs_purge_callback, ...)` and `vm_purge_filebacked_pagers()`. `man purge` states explicitly: *"It does not affect anonymous memory that has been allocated through malloc, vm_allocate, etc."*
  - **Counterproductive for `caffeine`:** XNU already reclaims clean file-backed cache pages automatically on demand at zero cost. Running `sudo purge` frees **0 bytes** of Chrome/Electron/Slack heap memory while evicting hot source files, `.git` packs, `node_modules`, and compiler artifacts needed by **Watched Processes**, forcing cold SSD reads and wasting battery.

### 4.3 Chromium / Chrome Tab Discarding: Honest Assessment of Every Option

| Approach | Can Trigger Tab Discard on Demand? | Works on Default Real Chrome Profile? | Dependency / Security / UX Reality | Verdict |
| --- | --- | --- | --- | --- |
| **Built-in Memory Saver** (`chrome://settings/performance`) | No (automatic time/memory-pressure heuristic inside Chrome) | **Yes** | Zero dependencies; Chrome 130+ offers Moderate / Balanced / Maximum modes (`MemorySaverModeAggressiveness`) and automatically protects active audio/video, calls, downloads, forms, pinned tabs, and allowlisted sites ([Chrome Help](https://support.google.com/chrome/answer/12929150)). | **Recommend to users**, do not automate externally |
| **AppleScript / JXA** | **No** | N/A | Verified in local Chrome `158.0.8127.108` `.sdef` and upstream `chrome/browser/ui/cocoa/applescript/scripting.sdef`: `tab` exposes only `close`, `reload`, `stop`, `execute`, etc. — **no discard/unload command exists** (same for Safari's `.sdef`). | **Impossible** |
| **Chrome DevTools Protocol (CDP)** (`--remote-debugging-port`) | **No** | **No (blocked in Chrome 136+)** | **Double dead end:** (1) Since Chrome 136 (March 2025, [Chrome Security Blog](https://developer.chrome.com/blog/remote-debugging-port)), Chrome **ignores** `--remote-debugging-port` and `--remote-debugging-pipe` on the default user data directory to block cookie-stealing infostealers, requiring an isolated `--user-data-dir` (cannot touch the user's real profile). (2) Even when attached, **CDP has no tab-discard command** ([Chrome Dev Docs](https://developer.chrome.com/blog/memory-and-energy-saver-mode), `devtools_tab_discard_browsertest.cc` — CDP only *observes* `subtype: "unloaded"`). | **Impossible / Rejected** |
| **Companion Extension (`chrome.tabs.discard`) + Native Messaging Host** | **Yes** (non-active tabs only) | **Yes** | `chrome.tabs.discard(tabId)` (`chrome/common/extensions/api/tabs.json`) is the **only** supported programmatic API to unload tabs while preserving the tab strip. Requires shipping/installing a Chrome Web Store extension (or unpacked Developer Mode) + Native Messaging Host manifest, cannot discard the active tab per window without focus/tab-switching hacks, and is browser-specific (no help for Safari, Slack, Electron). | **Out of scope for v1** (possible optional v2 companion plugin) |

**Bottom line on memory eviction:** On SIP-enabled macOS, **Graceful Quit (`NSRunningApplication.terminate()`) is the only general, dependency-free, safe way to genuinely free 100% of a third-party app's RAM immediately**. Every OS-level "evict memory without quitting" trick is either a myth (`purge`), Apple-private/embedded-only (`memorystatus_control`), or passive and incomplete (`SIGSTOP` + VM compressor).

---

## 5. Architecture Boundary: v1 vs Out-of-Scope

### Recommended for v1 (All Configurable in Settings)
1. **Programmatic Low Power Mode on Lid Close:**
   - Configurable toggle/mode: `Off` / `On Battery Only (-b)` / `Always (-a)`.
   - Executed by the existing privileged helper daemon via `/usr/bin/pmset`.
   - Snapshot exact per-source `powermode` / `lowpowermode` integer (`0`/`1`/`2`) from `pmset -g custom` before toggling, persist it durably, and restore it on lid open, session end, or helper crash recovery. Observe live state via `NSProcessInfo.isLowPowerModeEnabled` and `NSProcessInfoPowerStateDidChangeNotification`.
2. **Graceful Quit + Optional Relaunch for User-Selected **Suspended Apps**:**
   - User picks target **Suspended Apps** in Settings (explicit allowlist — never auto-targets terminals, IDEs hosting **Watched Processes**, or unknown apps).
   - On lid close / wake-session start: verify no **Watched Process** is a child of the target app, call `NSRunningApplication.terminate()`, observe `isTerminated` / `NSWorkspaceDidTerminateApplicationNotification` with a bounded timeout (e.g., 5–10 s), record cleanly terminated bundle IDs/URLs, and **skip** any app that refuses to quit (never auto-`forceTerminate()`).
   - Optional setting: **Relaunch on lid open** via `NSWorkspace.openApplication(at:configuration:completionHandler:)` with `activates = false`, `promptsUserIfNeeded = false`, and `arguments = ["--restore-last-session"]` for Chromium-family browsers.
3. **User Guidance in Settings UI:**
   - Surface a concise hint recommending Chrome's built-in *Memory Saver* (`chrome://settings/performance`) for users who prefer keeping Chrome open rather than quitting it.

### Explicitly Out of Scope / Deferred Post-v1
1. **`SIGSTOP` / `SIGCONT` Process Freezing:** Too fragile across WindowServer, CoreAudio, Metal/clamshell display reconfiguration, Chromium GPU watchdogs, and Safari WebKit XPC services, frees 0% RAM immediately, and risks permanently freezing user apps unless backed by an independent crash-recovery watchdog. Do **not** ship as a v1 default; defer (or evaluate post-v1 behind an explicit "Experimental" opt-in backed by helper `kqueue` `NOTE_EXIT` + PID start-time recovery and strict exclusions for Safari/XPC, audio-active apps, and **Watched Process** trees).
2. **Programmatic Browser Tab Discarding:** Impossible via AppleScript or CDP; a companion WebExtension + Native Messaging Host (`chrome.tabs.discard`) is deferred to a potential v2 opt-in add-on.
3. **OS Memory-Eviction Hacks (`purge`, `memorystatus_control`):** Permanently rejected as ineffective or harmful to **Watched Processes**.

---

## Primary Sources Cited

1. **Apple Support — About Power Modes on your Mac:** https://support.apple.com/en-us/101613
2. **Apple OSS — `PowerManagement/pmset/pmset.m`:** https://github.com/apple-oss-distributions/PowerManagement/blob/main/pmset/pmset.m (L134–136, L336–337, L762–771, L1143–1154, L4422–4500) and `man pmset` (`pmset(1)`).
3. **Apple Developer Documentation — `NSProcessInfo.isLowPowerModeEnabled` / `NSProcessInfoPowerStateDidChangeNotification`:** macOS SDK `Foundation.framework/Headers/NSProcessInfo.h` (L494–512).
4. **Apple Developer Documentation — Tuning your code's performance for Apple silicon:** https://developer.apple.com/documentation/apple-silicon/tuning-your-code-s-performance-for-apple-silicon
5. **Apple Developer Documentation — Energy Efficiency Guide for Mac Apps (App Nap & QoS):** https://developer.apple.com/library/archive/documentation/Performance/Conceptual/power_efficiency_guidelines_osx/AppNap.html
6. **The Eclectic Light Company (Howard Oakley) — Empirical Apple Silicon `powermetrics` analysis:**
   - *Last Week on My Mac: Power throttle* (Jan 2025): https://eclecticlight.co/2025/01/12/last-week-on-my-mac-power-throttle/
   - *Tune for Performance: Core types* (Dec 2024): https://eclecticlight.co/2024/12/17/tune-for-performance-core-types/
7. **Apple OSS XNU Kernel Source (`apple-oss-distributions/xnu`):**
   - `bsd/kern/kern_sig.c` (`cansignal_nomac()` L301–361; `SIGCONT` `task_resume_internal()` L2460–2470): https://github.com/apple-oss-distributions/xnu/blob/main/bsd/kern/kern_sig.c
   - `osfmk/kern/task.c` (`task_suspend()` / `task_suspend2()` resume-port semantics L4233–4255): https://github.com/apple-oss-distributions/xnu/blob/main/osfmk/kern/task.c
   - `bsd/kern/kern_resource.c` (`setpriority(PRIO_DARWIN_PROCESS)` / `do_background_proc()` L554–572, L1216–1310): https://github.com/apple-oss-distributions/xnu/blob/main/bsd/kern/kern_resource.c
   - `osfmk/kern/task_policy.c` (`TASK_POLICY_DARWIN_BG` effective policy L963–1088): https://github.com/apple-oss-distributions/xnu/blob/main/osfmk/kern/task_policy.c
   - `bsd/kern/kern_memorystatus.c` (`memorystatus_control()` auth check L222–265, command dispatch L289–450): https://github.com/apple-oss-distributions/xnu/blob/main/bsd/kern/kern_memorystatus.c
   - `bsd/sys/kern_memorystatus.h` (`MEMORYSTATUS_ENTITLEMENT` `"com.apple.private.memorystatus"` L26): https://github.com/apple-oss-distributions/xnu/blob/main/bsd/sys/kern_memorystatus.h
   - `osfmk/vm/vm_compressor.c` (`VM_PAGER_COMPRESSOR_WITH_SWAP` on `XNU_TARGET_OS_OSX` L161–173, swapout thresholds L364–484): https://github.com/apple-oss-distributions/xnu/blob/main/osfmk/vm/vm_compressor.c
   - `doc/vm/memorystatus.md` and `doc/vm/memorystatus_notify.md` (macOS compressor & swap thresholds `0.5` / `0.4` / `0.29 * AVAILABLE_MEMORY`): https://github.com/apple-oss-distributions/xnu/blob/main/doc/vm/memorystatus_notify.md
   - `bsd/vfs/vfs_syscalls.c` (`vfs_purge()` L14580–14595) and `man purge` (`purge(8)`): https://github.com/apple-oss-distributions/xnu/blob/main/bsd/vfs/vfs_syscalls.c
8. **Apple OSS `system_cmds` — `taskpolicy`:** https://github.com/apple-oss-distributions/system_cmds/blob/main/taskpolicy/taskpolicy.c (L203–212) and `man taskpolicy` (`taskpolicy(8)`).
9. **Apple Developer Documentation — AppKit Lifecycle & Launch APIs:**
   - `NSRunningApplication.terminate()` / `forceTerminate()`: https://developer.apple.com/documentation/appkit/nsrunningapplication/terminate() and macOS SDK `AppKit.framework/Headers/NSRunningApplication.h` (L152–161).
   - `NSWorkspace.openApplication(at:configuration:completionHandler:)` / `NSWorkspaceOpenConfiguration`: https://developer.apple.com/documentation/appkit/nsworkspace/openapplication(at:configuration:completionhandler:) and macOS SDK `AppKit.framework/Headers/NSWorkspace.h` (L151–196, L291).
   - `libproc.h` (`proc_listchildpids`, `proc_listpgrppids`, `proc_pidinfo`) and `sys/proc_info.h` (`PROC_PIDTBSDINFO`, `PROC_FLAG_PA_SUSP`) in macOS SDK.
10. **Chromium & Chrome Primary Sources:**
    - `content/app/mac_init.mm` (`NSAppSleepDisabled = @YES`, `crbug.com/41406192`): https://github.com/chromium/chromium/blob/main/content/app/mac_init.mm
    - `chrome/browser/app_controller_mac.mm` (`kConfirmToQuitEnabled` keyboard-only check L1014–1025): https://github.com/chromium/chromium/blob/main/chrome/browser/app_controller_mac.mm
    - `chrome/browser/prefs/session_startup_pref.cc` (L58–84) & `chrome/browser/ui/startup/startup_browser_creator.cc` (`--restore-last-session` L1057–1065) & `chrome/common/chrome_switches.h` (L667–669): https://github.com/chromium/chromium/blob/main/chrome/browser/ui/startup/startup_browser_creator.cc
    - `chrome/browser/ui/cocoa/applescript/scripting.sdef` (and local `sdef "/Applications/Google Chrome.app"` v158.0.8127.108, `sdef "/Applications/Safari.app"`): https://github.com/chromium/chromium/blob/main/chrome/browser/ui/cocoa/applescript/scripting.sdef
    - `gpu/ipc/service/gpu_watchdog_thread.cc` (GPU watchdog wall-clock timeout & hang kill): https://chromium.googlesource.com/chromium/src/+/main/gpu/ipc/service/gpu_watchdog_thread.cc
    - `chrome/common/extensions/api/tabs.json` (`chrome.tabs.discard`): https://chromium.googlesource.com/chromium/src/+/refs/heads/main/chrome/common/extensions/api/tabs.json
    - `chrome/browser/devtools/protocol/devtools_tab_discard_browsertest.cc` & Chrome DevTools Protocol docs: https://chromedevtools.github.io/devtools-protocol/
    - Chrome Security Blog — *Changes to Chrome's remote debugging port* (Chrome 136+, March 2025): https://developer.chrome.com/blog/remote-debugging-port
    - Chrome for Developers — *Memory Saver and Energy Saver mode*: https://developer.chrome.com/blog/memory-and-energy-saver-mode
    - Google Chrome Help — *Customize Chrome performance (Memory Saver Moderate/Balanced/Maximum)*: https://support.google.com/chrome/answer/12929150
