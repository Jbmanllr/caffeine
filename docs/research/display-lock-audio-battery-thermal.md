# Internal Display Backlight, Auto-Lock, Audio Mute, Battery, and Thermal APIs on Apple Silicon

- **Issue:** [Jbmanllr/caffeine#3](https://github.com/Jbmanllr/caffeine/issues/3)
- **Feeds into:** [Jbmanllr/caffeine#8](https://github.com/Jbmanllr/caffeine/issues/8) (Hardware safety guardrails, lid-closed display brightness, auto-lock, and audio mute)
- **Verification environment:** Apple Silicon (`Mac15,11`, `arm64`), macOS `27.2.1` (build `26B131`), Xcode MacOSX SDK `27.2`, read-only local inspections (framework `dlopen`/`dlsym`, read-only API getters, `ioreg`, `otool`/`objdump`/`codesign` on `/usr/bin/pmset`, SDK headers) cross-referenced with Apple Open Source (`xnu`, `PowerManagement`, `IOKitUser`) and primary open-source macOS utilities.

---

## Executive Summary & Recommended Stack

| Capability | Recommended Primary API | Framework / Privilege / Session | Rust Reachability | Key Caveat / Surprise |
| --- | --- | --- | --- | --- |
| **Built-in display brightness (read/set)** | `DisplayServicesGetBrightness` / `DisplayServicesSetBrightness` + `CGGetOnlineDisplayList` (`CGDisplayIsBuiltin`) | Private `DisplayServices.framework` (`dlopen`/`dlsym`), **unprivileged**, **user Aqua GUI session only** | Tiny `dlopen`/`dlsym` C FFI + `objc2-core-graphics` | macOS does **not** guarantee the internal panel turns off under `disablesleep 1` (especially if any `PreventUserIdleDisplaySleep` assertion is held); `IODisplaySetFloatParameter` is dead (`IODisplayConnect` absent on Apple Silicon) and `CoreDisplay_Display_GetUserBrightness` returns bogus `1.0`. |
| **Optional full display sleep (0% hard off)** | `/usr/bin/pmset displaysleepnow` (wraps `SLSDisplayManagerRequestDisplaysIdle`) | Spawns Apple-entitled `/usr/bin/pmset` (`com.apple.private.SkyLight.displaycontrol`), **unprivileged** | `std::process::Command` | Blanks **all** displays (must guard against attached external displays via `CGGetOnlineDisplayList`); one-shot request, not a latch; stops GPU scanout (breaks headless UI automation / Screen Sharing). |
| **Automatic session lock on lid close** | `SACLockScreenImmediate()` (+ `SACScreenLockEnabled()`, `CGSessionCopyCurrentDictionary`) | Private `login.framework` (`dlopen`/`dlsym`), **unprivileged**, **no TCC prompts**, **user Aqua GUI session only** | Tiny `dlopen`/`dlsym` C FFI + `objc2-core-graphics` | `CGSession` binary is **removed** on modern macOS; `pmset displaysleepnow` does **not** lock immediately if Lock Screen delay > 0 (e.g., 300 s). Must lock **before** turning off display. |
| **Audio output mute & restore** | CoreAudio `AudioObjectGetPropertyData` / `AudioObjectSetPropertyData` (`kAudioDevicePropertyMute`), fallback to `kAudioHardwareServiceDeviceProperty_VirtualMainVolume`, then per-channel `kAudioDevicePropertyVolumeScalar` | Public `CoreAudio.framework` + `AudioToolbox.framework`, **unprivileged**, user session | `objc2-core-audio` + `objc2-audio-toolbox` + `dispatch2` | Some HDMI/DisplayPort/USB DACs lack both mute and volume controls (degrade cleanly). Property writes are async; track `DeviceUID` + `AudioObjectAddPropertyListenerBlock` to avoid clobbering user manual changes or losing track on hot-swap / `coreaudiod` restart. |
| **Battery % & AC/Battery transitions** | `IOPSCopyPowerSourcesInfo` + `IOPSGetProvidingPowerSourceType` + `IOPSGetPowerSourceDescription`; events via `notify_register_dispatch(kIOPSNotifyTimeRemaining, ...)` or `IOPSNotificationCreateRunLoopSource` | Public `IOKit.framework` + `libSystem` `notify(3)`, **unprivileged** (works in GUI app or daemon) | `objc2-io-kit` (`ps` feature) + `libc`/`notify` FFI | `disablesleep 1` **disables XNU's own low-battery emergency sleep** (`IOPMrootDomain.cpp:7679`). Distinguish power source (`"AC Power"` vs `"Battery Power"`) from charge state (underpowered USB-C / charge limiters). |
| **Thermal pressure monitoring** | `notify_register_dispatch(kOSThermalNotificationPressureLevelName, ...)` + `notify_get_state` (primary); `NSProcessInfo.thermalState` (secondary/public reference) | `libkern/OSThermalNotification.h` (`notify(3)`) + `Foundation.framework`, **unprivileged**, **pure C/Rust** | Direct `notify(3)` C FFI (+ optional `objc2-foundation`) | `disablesleep 1` **disables XNU's own thermal emergency sleep**. `OSThermalNotificationCurrentLevel` is iOS-only (`__MAC_NA`) and `IOPMGetThermalWarningLevel` (`pmset -g therm`) returns `kIOReturnNotFound` on Apple Silicon. `NSProcessInfo.thermalState` collapses both `Moderate (1)` and `Heavy (2)` into `Fair (1)`. |
| **Immediate System Sleep after `disablesleep 0`** | Release own assertions -> `disablesleep 0` -> wait for `IOPMrootDomain` `"SleepDisabled" == false` -> `IOPMSleepSystem(fb)` with retry on `kIOReturnNotPermitted` | Public `IOKit.framework` (`IOPMFindPowerManagement` + `IOPMSleepSystem`), works as **console user or root** | `objc2-io-kit` (`pwr_mgt` feature) | `pmset sleepnow` literally calls `IOPMSleepSystem`. **Two-hop async race**: `pmset disablesleep 0` returns before `powerd` updates `IOPMrootDomain`, and XNU sets the IORegistry property one line *before* queuing `kPowerEventUserDisabledSleep` on `pmPowerStateQueue`. |

---

## 1. Internal Display Backlight & Brightness Under `disablesleep 1`

### 1.1 Primary Behavior on Apple Silicon When the Lid Closes Under `disablesleep 1`

Apple's `powerd` (`pmconfigd`) observes hardware clamshell transitions and forwards them to `WindowServer` independently of `SleepDisabled`:

- In [`apple-oss-distributions/PowerManagement/pmconfigd/PMDisplay.m`](https://github.com/apple-oss-distributions/PowerManagement/blob/main/pmconfigd/PMDisplay.m) (`updateClamshellState`, lines 231–245; `requestClamshellState`, lines 544–565), every `AppleClamshellState` transition to closed unconditionally calls `requestClamshellState(kClamshellClosed)`, sending `{kSLSDisplayControlRequestClamshellState: kClamshellClosed}` to `WindowServer` via `SLSDisplayPowerControlClient`. Apple's inline comment (lines 546–548) states: *"a request with a clamshell state of close is interpreted as a turn off clamshell display (clamshell close)"* and *"open is interpreted as a turn on internal and ANY external displays"*.
- **With an external display connected (Clamshell / Desktop mode):** macOS natively powers off and disconnects the built-in panel from the active display topology while keeping external displays active (`CGMainDisplayID()` shifts to an external monitor).
- **Without an external display connected, with `disablesleep 1` active:** macOS does **not** reliably turn off the display subsystem or guarantee a dark internal panel:
  1. `SleepDisabled = 1` sets `userDisabledAllSleep = true` in XNU (`IOPMrootDomain.cpp:8388`), which blocks **System Sleep** (`kIOPMSleepReasonClamshell`) without blocking display sleep assertions or preventing display wake events.
  2. **Empirical read-only observation on `Mac15,11` (macOS 27.2.1, build `26B131`):** Across five consecutive lid-close/lid-open cycles while `IOPMrootDomain` had `"SleepDisabled" = Yes` and a `PreventUserIdleDisplaySleep` (`PrevDisp`) assertion was present (common whenever Electron apps, browsers, media players, or `caffeinate -d` are running), `pmset -g log` recorded **zero** `Display is turned off` notifications and **zero** `Display is turned on` notifications, with `powerd` remaining in `[System: PrevIdle PrevDisp DeclUser kDisp]` (`gDisplayOn == true`) at every `com.apple.powermanagement.lidopen` event.
  3. Even when no `PreventUserIdleDisplaySleep` assertion is held, display sleep is **not a latch**: any notification, `IOPMAssertionDeclareUserActivity`, or app activity can wake the panel while the lid remains shut (documented in [`peter46jan/dopamine-code` `DisplayControl.swift`](https://github.com/peter46jan/dopamine-code/blob/main/Sources/DopamineCode/DisplayControl.swift), [`fainir/mac-keepawake`](https://github.com/fainir/mac-keepawake), and [`deezeddd/LidAwake-Mac`](https://github.com/deezeddd/LidAwake-Mac/blob/main/main.swift)).

**Design distinction for [issue #8](https://github.com/Jbmanllr/caffeine/issues/8):**

- **Backlight dimming via `DisplayServicesSetBrightness(builtinID, target)`:** Sets physical panel backlight luminance to `0.0` (0% backlight off) or any slider value `0.0..=1.0` while keeping the GPU/WindowServer framebuffer alive. This supports a configurable lid-closed brightness slider, prevents heat/battery waste from the backlight, and keeps Screen Sharing / headless UI agents rendering cleanly.
- **Full display sleep via `/usr/bin/pmset displaysleepnow`:** Invokes `SLSDisplayManagerRequestDisplaysIdle()` ([`PowerManagement/pmset/pmset.m:985`](https://github.com/apple-oss-distributions/PowerManagement/blob/main/pmset/pmset.m)), shutting down display scanout across **all** displays (including external monitors!). It cannot represent non-zero brightness and must **never** be invoked when an external display is attached. To detect external displays accurately, use `CGGetOnlineDisplayList` and check `CGDisplayIsBuiltin(id) == 0` — do **not** use `CGGetActiveDisplayList`, because an idle-asleep docked external monitor drops out of the active list while remaining online (`dopamine-code` `DisplayControl.swift`).

### 1.2 Brightness APIs on Apple Silicon (Verified on macOS 27.2.1 / SDK 27.2)

| API | Framework | Status on Apple Silicon macOS 27.2.1 | Live Read-Only Probe Result (`Mac15,11`) | Verdict |
| --- | --- | --- | --- | --- |
| `DisplayServicesGetBrightness` / `DisplayServicesSetBrightness` | `/System/Library/PrivateFrameworks/DisplayServices.framework/DisplayServices` (private) | **Present & working** (`dlopen`/`dlsym`) | `CGIsBuiltin=True`, `DSCanChange=True`, `DSGetBrightness=(rc=0, 0.8201)`, `DSGetLinear=(rc=0, 0.5923)` | **Primary API** (also used by MonitorControl [`AppleDisplay.swift`](https://github.com/MonitorControl/MonitorControl/blob/main/MonitorControl/Model/AppleDisplay.swift), Lunar [`AppleNativeControl.swift`](https://github.com/alin23/Lunar/blob/master/Lunar/Control/AppleNativeControl.swift), [`fainir/mac-keepawake` `dsbright.c`](https://github.com/fainir/mac-keepawake/blob/main/src/dsbright.c), [`deezeddd/LidAwake-Mac`](https://github.com/deezeddd/LidAwake-Mac/blob/main/main.swift)) |
| `CoreDisplay_Display_GetUserBrightness` / `CoreDisplay_Display_SetUserBrightness` | `/System/Library/Frameworks/CoreDisplay.framework/CoreDisplay` (private symbols) | Symbols exist, **broken / no-op on Apple Silicon** | `CDGetUserBrightness=1.0000` (bogus; actual was `0.8201`), `CDIsBuiltIn=False` (bogus; `CGDisplayIsBuiltin=True`) | **Do not use** on Apple Silicon (corroborated by [`didriksg/Crisp` `BrightnessService.swift`](https://github.com/didriksg/Crisp/blob/8b16cd72/Crisp/Services/BrightnessService.swift): *"CoreDisplay_Display_SetUserBrightness is also a no-op [on Apple Silicon]"*) |
| `IODisplayGetFloatParameter` / `IODisplaySetFloatParameter` | Public `IOKit/graphics/IOGraphicsLib.h` | **Obsolete / non-functional on Apple Silicon** | `ioreg -c AppleBacklightDisplay` and `ioreg -c IODisplayConnect` both return **0 nodes**; Apple Silicon uses `IOMobileFramebufferShim` / DCP | **Do not use** on Apple Silicon |

Additional `DisplayServices.framework` symbols verified present via `dlopen`/`dlsym` on macOS 27.2.1 (`arm64`):

- `DisplayServicesGetBrightness(CGDirectDisplayID, float *brightness) -> int32_t` (`0` / `KERN_SUCCESS` on success)
- `DisplayServicesSetBrightness(CGDirectDisplayID, float brightness) -> int32_t` (`brightness` clamped to `0.0..=1.0`)
- `DisplayServicesSetBrightnessSmooth(CGDirectDisplayID, float delta) -> int32_t` *(caution: takes a **delta** `target - current`, not an absolute value — see Lunar [`AppleNativeControl.swift:228`](https://github.com/alin23/Lunar/blob/master/Lunar/Control/AppleNativeControl.swift))*
- `DisplayServicesCanChangeBrightness(CGDirectDisplayID) -> bool`
- `DisplayServicesGetLinearBrightness` / `DisplayServicesSetLinearBrightness`
- `DisplayServicesHasAmbientLightCompensation(CGDirectDisplayID) -> bool` (returned `True`)
- `DisplayServicesAmbientLightCompensationEnabled(CGDirectDisplayID, bool *enabled) -> int32_t` (returned `rc=0`)
- `DisplayServicesEnableAmbientLightCompensation(CGDirectDisplayID, bool enabled) -> int32_t`
- `DisplayServicesRegisterForBrightnessChangeNotifications` / `DisplayServicesUnregisterForBrightnessChangeNotifications`
- `DisplayServicesRegisterForAmbientLightCompensationNotifications`
- *(Missing on macOS 27.2.1: `DisplayServicesBrightnessChanged`, `CoreDisplay_Display_GetDynamicSliderFactor`, `CoreDisplay_Display_IsAutoBrightnessEnabled`.)*

**Critical usage rules:**

1. **Always resolve the built-in display explicitly:** Enumerate `CGGetOnlineDisplayList` and select the entry where `CGDisplayIsBuiltin(id) != 0` (never pass `CGMainDisplayID()`, which shifts to an external monitor in clamshell mode).
2. **Run in the user's Aqua GUI session:** `DisplayServices` communicates with `WindowServer` / `CoreBrightness` inside the logged-in user's GUI session; calling it from a root `LaunchDaemon` fails. Load dynamically with `dlopen`/`dlsym` so a future macOS symbol removal degrades cleanly instead of preventing app launch.
3. **Graceful no-op when built-in panel is offline:** When an external monitor is attached and the lid closes, macOS takes the built-in display offline so `CGDisplayIsBuiltin` disappears or `DisplayServices*` returns non-zero. Do not overwrite saved brightness or error out.

### 1.3 Edge Cases Restoring Brightness on Lid Open

1. **Crash / quit safety (never strand the user at 0% black screen):** Persist the pre-close brightness (`> 0.0` only; never overwrite a saved value with `0.0` if already dimmed) to app state on disk before dimming, restore on lid open, **and** restore on clean quit / `SIGTERM` / next launch if the lid is open (`fainir/mac-keepawake` `lid-brightness.sh`, `deezeddd/LidAwake-Mac`).
2. **Auto-Brightness (Ambient Light Compensation / ALS):** With the lid closed, the ambient light sensor reads 0 lux. Calling `DisplayServicesSetBrightness` shifts the user offset on the ALS curve, and on lid open ALS re-samples room light and may overwrite an immediate restore. Mitigation: read `DisplayServicesAmbientLightCompensationEnabled(id, &wasAlsEnabled)` before dimming; either temporarily disable ALS (`DisplayServicesEnableAmbientLightCompensation(id, false)`) while dimmed and re-enable on lid open after restoring brightness, or perform verified retries after lid open (stopping immediately if the user manually presses brightness keys, detected via `DisplayServicesRegisterForBrightnessChangeNotifications`).
3. **True Tone:** Managed independently by `CoreBrightness.framework` (white-point color temperature from the ambient RGB sensor). Setting backlight luminance to `0.0` does not disable True Tone; after lid open, True Tone smoothly re-converges to ambient lighting over ~1–3 seconds.
4. **Battery dim setting (`lessbright`):** macOS enables `lessbright 1` on battery by default (`pmset -g custom`), applying a slight dimming factor on battery power. If AC↔battery changes occur while the lid is closed, restoring the saved normalized `0.0..=1.0` brightness preserves the user's slider position without fighting macOS's battery policy.
5. **Display wake timing race on lid open:** When `AppleClamshellState` flips `Yes -> No`, `powerd` sends `requestClamshellState(kClamshellOpen)` asynchronously (`PMDisplay.m:245`). Calling `DisplayServicesSetBrightness` at the exact instant of lid open can fail (panel still asleep/offline) or be overwritten by WindowServer ~100–500 ms later. Robust restoration listens to **all three** signals — `AppleClamshellState` `Yes -> No`, `NSWorkspace.screensDidWakeNotification`, and `CGDisplayRegisterReconfigurationCallback` — waits until the built-in display is online and `CGDisplayIsAsleep(id) == 0`, applies `DisplayServicesSetBrightness(id, saved)`, and verifies via `DisplayServicesGetBrightness` with bounded retries (e.g., 150 ms, 500 ms, 1000 ms) unless cancelled by a user brightness change.

---

## 2. Programmatic Screen / Session Lock Without Triggering System Sleep

With `disablesleep 1` active, `IOPMrootDomain` suppresses `kIOMessageSystemWillSleep`, so macOS's sleep-triggered lock never fires on lid close (`Illyism/awake`). Additionally, holding `kIOPMAssertPreventUserIdleDisplaySleep` suppresses idle display sleep and idle screen-saver lock. An explicit programmatic lock is therefore required.

### 2.1 Comparison of macOS Lock Mechanisms (Verified on macOS 27.2.1)

| Mechanism | Present on macOS 27.2.1? | Triggers System Sleep? | Requires Root / TCC? | Honors Lock Regardless of Screen-Lock Delay? | Verdict |
| --- | --- | --- | --- | --- | --- |
| **`SACLockScreenImmediate()`** (`login.framework`) | **Yes** (`dlopen`/`dlsym` OK) | **No** | **No root, no TCC** (must run in user Aqua GUI session) | **Yes** — locks immediately even when Lock Screen delay is 300 s or Never | **Recommended primary API** |
| **`CGSession -suspend`** (`User.menu/Contents/Resources/CGSession`) | **No — REMOVED** (`No such file or directory`) | N/A | N/A | N/A | **Dead — do not use** |
| **`/usr/bin/pmset displaysleepnow`** (`SLSDisplayManagerRequestDisplaysIdle`) | **Yes** (unprivileged via Apple entitlement on `pmset`) | **No** (display sleep only) | No root, no TCC | **No** — depends on macOS Lock Screen delay (`sysadminctl -screenLock status` was `300 seconds` on host); blanks external monitors too | **Do not use as lock** (only optional display-off companion when no external monitor is attached) |
| **`IORegistryEntrySetCFProperty(IODisplayWrangler, "IORequestIdle", true)`** | **Stub only** (no display children in `ioreg`) | No | No | No | **Legacy Intel path — obsolete on Apple Silicon** |
| **Synthetic `CGEvent` (`Ctrl+Cmd+Q`)** | Yes | No | **Requires Accessibility TCC** | Yes (unless shortcut remapped) | **Poor fallback** (avoid) |

### 2.2 Detailed Verification & Edge Cases

- **`SACLockScreenImmediate()` in `/System/Library/PrivateFrameworks/login.framework/login`:**
  - Verified present on macOS 27.2.1 (`arm64`) alongside `SACScreenLockEnabled()` (returned `True`), `SACSwitchToLoginWindow`, `SACScreenSaverStartNow`, and `SACScreenSaverIsRunning`.
  - Used in production across Hammerspoon ([`extensions/caffeinate/libcaffeinate.m`](https://github.com/Hammerspoon/hammerspoon/blob/master/extensions/caffeinate/libcaffeinate.m)), Chromium ([`base/mac/login_util.cc`](https://chromium.googlesource.com/chromium/src/+/7489d29318d45c0342413423e046de7f686d3eeb/base/mac/login_util.cc)), [`manaflow-ai/cmux` PR #9795](https://github.com/manaflow-ai/cmux/pull/9795), [`Illyism/awake`](https://github.com/Illyism/awake), and [`peter46jan/dopamine-code` `ScreenLock.swift`](https://github.com/peter46jan/dopamine-code/blob/main/Sources/DopamineCode/ScreenLock.swift).
  - **Dynamic loading & signature:** Load at runtime via `dlopen("/System/Library/PrivateFrameworks/login.framework/Versions/A/login", RTLD_LAZY)` + `dlsym` (never link-time bind). Invoke as `extern "C" fn()` (void return — do not rely on an undocumented return register, per `cmux` PR #9795), and run off the main UI actor/thread so synchronous `loginwindow` IPC cannot stall UI responsiveness.
  - **Session context:** Must be invoked from the logged-in user's Aqua GUI process (the menu-bar app), **not** from a root `LaunchDaemon` (which has no access to the user's `loginwindow` bootstrap port).
  - **Lock-before-display-off ordering:** Always call `SACLockScreenImmediate()` **before** `pmset displaysleepnow` or dimming to 0%; invoking lock *after* display sleep wakes the panel back up to render the Lock Screen (`dopamine-code`).
  - **Lock state detection & confirmation:** Read `CGSessionCopyCurrentDictionary()` (public `CoreGraphics/CGSession.h`, `objc2-core-graphics` `CGSession` feature) and check boolean key `"CGSSessionScreenIsLocked"` (key is absent when unlocked; verified on macOS 27.2.1), and/or subscribe to `NSDistributedNotificationCenter` notifications `com.apple.screenIsLocked` and `com.apple.screenIsUnlocked`. Also check `SACScreenLockEnabled()` on startup/Settings so Caffeine can warn the user if macOS password-on-lock is turned off.
  - **External display interaction (for Decision #8):** When an external monitor is attached (`CGGetOnlineDisplayList` contains any `CGDisplayIsBuiltin == 0`), closing the lid means the user is entering docked clamshell mode — auto-lock should **not** trigger by default when docked to an external display (configurable in Settings).
- **`CGSession` removal:** Confirmed absent at `/System/Library/CoreServices/Menu Extras/User.menu/Contents/Resources/CGSession` and everywhere under `/System/Library/CoreServices` and `login.framework` on macOS 27.2.1 (removed with `User.menu` in macOS 26; corroborated by `cmux` PR #9795 and `dopamine-code`).
- **`/usr/bin/pmset displaysleepnow` internals (verified on macOS 27.2.1):**
  - Arm64 disassembly of `/usr/bin/pmset` (`0x100007644`) and [`PowerManagement/pmset/pmset.m:982–1008`](https://github.com/apple-oss-distributions/PowerManagement/blob/main/pmset/pmset.m) show Apple compiled `pmset` with `#if SLSDISPLAYMANAGER` calling `SLSDisplayManagerRequestDisplaysIdle()` in `SkyLight.framework`, replacing the legacy `IODisplayWrangler` `IORequestIdle` path.
  - `codesign -d --entitlements - /usr/bin/pmset` confirms `pmset` carries Apple's private entitlement `com.apple.private.SkyLight.displaycontrol`. Therefore an unprivileged third-party app **cannot** call `SLSDisplayManagerRequestDisplaysIdle()` directly without failing permission checks, but **can** spawn `/usr/bin/pmset displaysleepnow` without `sudo`.
- **`IOPMAssertion` interactions while `disablesleep 1` is active:**
  - `kIOPMAssertPreventUserIdleDisplaySleep` (`NoDisplaySleepAssertion`) prevents idle display sleep and idle auto-lock, and keeps `WindowServer` / `powerd` in full display-on state. `SACLockScreenImmediate()` still locks immediately while `PreventUserIdleDisplaySleep` and `disablesleep 1` are active; however, `PreventUserIdleDisplaySleep` may keep the Lock Screen lit rather than letting the Lock Screen blank the panel after its short (~5–15 s) timeout unless the assertion is released or `DisplayServicesSetBrightness(builtinID, 0.0)` / `pmset displaysleepnow` is applied.

---

## 3. Cleanly Muting and Restoring System Audio Output via CoreAudio

All required audio APIs are **public Apple C APIs** in `CoreAudio.framework` (`AudioHardware.h`, `AudioHardwareBase.h`) and `AudioToolbox.framework` (`AudioHardwareService.h`), reachable cleanly from Rust via `objc2-core-audio` (`0.3.2`) + `objc2-audio-toolbox` (`0.3.2`) + `dispatch2` (modern `madsmtm/objc2` bindings, avoiding legacy `coreaudio-sys` `bindgen`/Xcode breakage).

### 3.1 CoreAudio Property Hierarchy & Fallback Chain

1. **Target device resolution (`kAudioObjectSystemObject`, scope `kAudioObjectPropertyScopeGlobal`, element `kAudioObjectPropertyElementMain` — replaces deprecated `kAudioObjectPropertyElementMaster`, `AudioHardwareBase.h:195–199`):**
   - Query `kAudioHardwarePropertyDefaultOutputDevice` (`'dOut'`) for primary audio output.
   - Also query `kAudioHardwarePropertyDefaultSystemOutputDevice` (`'sOut'`, `AudioHardware.h:478–480`, used for macOS alert/notification sounds). If it differs from the default output device (e.g., alerts routed to MacBook Pro Speakers while media routes to USB headphones), mute both independently!
   - Record each device's persistent `kAudioDevicePropertyDeviceUID` (`CFStringRef`, persists across boots and reconnects, `AudioHardwareBase.h:643`), because `AudioDeviceID` is ephemeral across reconnects and `coreaudiod` restarts.

2. **Three-tier mute fallback per target device (`kAudioObjectPropertyScopeOutput`):**
   - **Tier 1 — Hardware Mute (`kAudioDevicePropertyMute`, `'mute'`, `UInt32`: `0` = unmuted, `1` = muted, `AudioHardware.h:1084`):**
     1. Probe `kAudioObjectPropertyElementMain` (`0`) with `AudioObjectHasProperty` + `AudioObjectIsPropertySettable`. *(Verified live read-only on `Mac15,11` MacBook Pro Speakers: `hasMute(main)=true`, `settable=true`, `val=0`.)*
     2. If element `0` lacks a settable mute control, probe individual output channels: first the stereo pair from `kAudioDevicePropertyPreferredChannelsForStereo` (`AudioHardwareBase.h:721`), or all output channels from `kAudioDevicePropertyStreamConfiguration` (`1..N`).
     3. Before muting, read current mute state. If already muted (`1`), record `already_muted = true` and **skip muting and skip restoring** on lid open.
   - **Tier 2 — Virtual Main Volume fallback (`kAudioHardwareServiceDeviceProperty_VirtualMainVolume`, `'vmvc'`, `Float32` in `0.0..=1.0`, `AudioToolbox/AudioHardwareService.h:49–71`, replacing deprecated `VirtualMasterVolume`):**
     - Used when a device (e.g., certain USB DACs, Bluetooth profiles, AirPlay, or aggregate devices) exposes volume control without `kAudioDevicePropertyMute` (pattern verified in [`rnine/SimplyCoreAudio` `AudioDevice+VirtualMainOutput.swift`](https://github.com/rnine/SimplyCoreAudio/blob/develop/Sources/SimplyCoreAudio/Public/AudioDevice+VirtualMainOutput.swift) and [`kyleneideck/BackgroundMusic` `BGMAudioDevice.cpp`](https://github.com/kyleneideck/BackgroundMusic/blob/master/BGMApp/BGMApp/BGMAudioDevice.cpp)).
     - Per `AudioHardwareService.h:50–57`, `VirtualMainVolume` transparently controls either a true main volume control or per-channel volume controls while preserving relative channel balance.
     - Check `AudioObjectHasProperty` + `AudioObjectIsPropertySettable`; read `saved_vol`; if `saved_vol <= 0.001`, record `already_muted = true` and skip; otherwise write `0.0` and restore `saved_vol` on lid open.
   - **Tier 3 — Per-channel `kAudioDevicePropertyVolumeScalar` fallback (`'volm'`, `Float32` in `0.0..=1.0`, `AudioHardware.h:1045`):**
     - If `VirtualMainVolume` is absent/unsettable, check `kAudioDevicePropertyVolumeScalar` on element `0`, then preferred stereo pair (`kAudioDevicePropertyPreferredChannelsForStereo`) or all output channels; save each channel's `Float32` and write `0.0`.
   - **Non-mutable fixed-gain devices (HDMI / DisplayPort monitors, SPDIF, some fixed-output USB DACs):**
     - Some digital/passthrough devices expose **neither** settable `Mute` **nor** settable `VirtualMainVolume`/`VolumeScalar`. CoreAudio HAL cannot mute them without installing a virtual audio driver or using macOS 14.2+ CoreAudio Process Taps (`AudioHardwareCreateProcessTap`), which requires Screen & System Audio Recording TCC permission. Caffeine should detect this cleanly, record `MuteOutcome::UnsupportedByDevice` for status/UI feedback, and never fail or block wake management.

### 3.2 Avoiding Clobbering User Manual Unmute / Volume Changes & Device Hot-Swaps

Per `CoreAudio/AudioHardware.h:33`, *"Changing the value of a property is always considered asynchronous."* Naive mute/restore logic breaks when users change volume via Bluetooth/keyboard keys while closed, or when Bluetooth headphones disconnect and macOS falls back to the built-in speakers.

**Recommended state-machine safeguards:**

1. **Register `AudioObjectAddPropertyListenerBlock` (`AudioHardware.h:397`) on a dedicated serial `dispatch_queue_t` for:**
   - `kAudioObjectSystemObject`: `kAudioHardwarePropertyDefaultOutputDevice`, `kAudioHardwarePropertyDefaultSystemOutputDevice`, and `kAudioHardwarePropertyServiceRestarted` (`AudioHardware.h:573` — if `coreaudiod` restarts, all `AudioObjectID`s and listeners are invalidated and must be re-resolved via `DeviceUID` and re-registered).
   - Each Caffeine-muted `AudioDeviceID`: `kAudioDevicePropertyMute` (or `VirtualMainVolume` / `VolumeScalar` for volume-fallback devices) and `kAudioDevicePropertyDeviceIsAlive`.
2. **Distinguish self-writes from user overrides:**
   - Because `AudioObjectSetPropertyData` triggers the listener asynchronously, match the callback's read-back value against our target (`mute == 1` or `volume <= 0.001` within a short self-write epoch/window).
   - If a listener fires while lid-closed mute is active and reads `mute == 0` (for Tier 1) or `volume > 0.001` (for Tier 2/3) *after* our write settled, mark `user_overrode = true` on that device record — meaning the user deliberately unmuted or raised volume (e.g., via headphones or external keyboard). On lid open, **do not overwrite** any device marked `user_overrode = true`.
   - Note also `AudioHardware.h:1047–1050`: `Float32` scalar volume maps many-to-one onto discrete hardware steps, so compare volume with an epsilon (e.g., `0.005`) rather than exact floating-point equality.
3. **Handle output device hot-swaps while lid-closed:**
   - If `kAudioHardwarePropertyDefaultOutputDevice` changes while lid-closed mute is active (e.g., AirPods disconnect -> macOS switches output to MacBook Pro Speakers), evaluate and mute the new default output device under its own `DeviceUID` entry so unexpected audio cannot leak from the speakers.
   - On lid open (or clean exit), iterate all tracked `DeviceUID` records where `!already_muted && !user_overrode`, resolve current `AudioDeviceID` via `kAudioHardwarePropertyTranslateUIDToDevice` (`AudioHardware.h:481`, skipping disconnected devices), verify `kAudioDevicePropertyDeviceIsAlive`, and restore the original mute flag or saved volume.

---

## 4. Battery, Thermal Pressure, and Reliable Immediate System Sleep

### 4.1 Why Hardware Guardrails Are Mandatory Under `disablesleep 1` (Kernel Proof)

In [`apple-oss-distributions/xnu/iokit/Kernel/IOPMrootDomain.cpp:7665–7743`](https://github.com/apple-oss-distributions/xnu/blob/main/iokit/Kernel/IOPMrootDomain.cpp), `IOPMrootDomain::checkSystemSleepAllowed()` evaluates sleep blockers in this exact order:

```cpp
if (gSleepDisabledFlag) { err = kPMConfigPreventSystemSleep; break; }
if (userDisabledAllSleep) { err = kPMUserDisabledAllSleep; break; }     // line 7679 (pmset disablesleep 1)
if (systemBooting || systemShutdown || gWillShutdown) { ... break; }
...
if (lowBatteryCondition || thermalWarningState || thermalEmergencyState) {
    break; // always sleep on low battery or when in thermal warning/emergency state  // line 7725
}
```

Because **`userDisabledAllSleep` (line 7679) is checked *before* `lowBatteryCondition || thermalWarningState || thermalEmergencyState` (line 7725)**, enabling `pmset -a disablesleep 1` **disables XNU's own graceful low-battery emergency sleep and thermal emergency sleep**. Hardware last-resort hard power-off (battery BMS under-voltage cutoff / SoC thermal trip) remains, but OS-level graceful **System Sleep** is vetoed until `disablesleep 0` is restored. Caffeine's battery floor and thermal cutoff are therefore critical safety replacements, not optional polish.

*(Additional kernel/daemon fact verified in [`PowerManagement/pmconfigd/PMSettings.m`](https://github.com/apple-oss-distributions/PowerManagement/blob/main/pmconfigd/PMSettings.m): `PMSettingsPSChange_sync()` at lines 1405–1449 only calls `activate_profiles()` for per-power-source settings and does **not** clear `SleepDisabled` when plugging/unplugging AC power, whereas `PMSettings_prime()` at line 1162 calls `PMActivateSystemPowerSettings()` at `powerd` boot startup — confirming that a stale `SleepDisabled = 1` persists across AC/battery switches and reboots unless explicitly cleared.)*

### 4.2 Battery Percentage & AC / Battery Power Source Monitoring

- **Reading battery state (public `IOKit/ps/IOPowerSources.h` & `IOPSKeys.h`; Rust: `objc2-io-kit` `ps` feature):**
  1. `IOPSCopyPowerSourcesInfo()` -> opaque `CFTypeRef` snapshot (caller must `CFRelease`).
  2. `IOPSGetProvidingPowerSourceType(snapshot)` -> `CFSTR(kIOPMACPowerKey)` (`"AC Power"`), `CFSTR(kIOPMBatteryPowerKey)` (`"Battery Power"`), or `CFSTR(kIOPMUPSPowerKey)` (`"UPS Power"`).
  3. `IOPSCopyPowerSourcesList(snapshot)` -> `CFArrayRef` (caller must `CFRelease`) -> iterate and call `IOPSGetPowerSourceDescription(snapshot, ps)` (borrows `CFDictionaryRef`; do **not** `CFRelease`).
  4. Select the entry with `kIOPSTypeKey == kIOPSInternalBatteryType` (`"InternalBattery"`) and `kIOPSIsPresentKey == true`.
  5. Verified live keys on `Mac15,11` (macOS 27.2.1): `Current Capacity` (e.g., `56`), `Max Capacity` (`100`), `Power Source State` (`"AC Power"` / `"Battery Power"`), `Is Charging`, `Is Charged`, `Is Present`, `Time to Empty` (minutes), `Time to Full Charge`, and `LPM Active` (macOS Low Power Mode state). Compute percentage as `(current * 100) / max` (matches macOS menu bar and `pmset -g batt`).
  6. **Edge case for Decision #8:** A MacBook plugged into a low-wattage USB-C charger or held by a charge limiter (macOS Optimized Battery Charging / AlDente) can report `Power Source State = "AC Power"` while `Is Charging = false` — and under heavy load on an underpowered charger, battery percentage can still drop. Decision #8 should explicitly specify whether the battery threshold triggers only on `"Battery Power"` or also when discharging below the threshold on an underpowered AC adapter.
- **Event-driven notifications (zero polling):**
  - Per [`apple-oss-distributions/IOKitUser/ps.subproj/IOPowerSources.c:442–448`](https://github.com/apple-oss-distributions/IOKitUser/blob/main/ps.subproj/IOPowerSources.c):
    - `IOPSNotificationCreateRunLoopSource(cb, ctx)` is a thin `CFRunLoopSourceRef` wrapper over Darwin `notify(3)` key `kIOPSNotifyTimeRemaining` (`"com.apple.system.powersources.timeremaining"`) — fires on battery percentage changes, time-remaining updates, **and** AC/battery transitions.
    - `IOPSCreateLimitedPowerNotification(cb, ctx)` wraps `kIOPSNotifyPowerSource` (`"com.apple.system.powersources.source"`) — fires only on power-source type transitions (AC <-> Battery <-> UPS).
    - `kIOPSNotifyLowBattery` (`"com.apple.system.powersources.lowbattery"`) fires when entering OS low-battery warning levels (`IOPSGetBatteryWarningLevel()` -> `None` / `Early` / `Final`).
  - **Rust / daemon ergonomics:** As `IOPowerSources.h` itself notes, processes without a `CFRunLoop` (such as a headless helper daemon) can subscribe directly via `notify_register_dispatch(kIOPSNotifyTimeRemaining, ...)` on a GCD queue (`dispatch2`) with zero `CFRunLoop` requirement; the GUI app can use either `notify_register_dispatch` or `IOPSNotificationCreateRunLoopSource`. Pair event notifications with a slow defensive safety timer (e.g., 60 s) during active lid-closed sessions so a missed notification cannot bypass the floor.

### 4.3 macOS Thermal Pressure on Apple Silicon (Critical API Granularity Finding)

**APIs that do NOT work on Apple Silicon macOS:**

- **`OSThermalNotificationCurrentLevel()`** (`usr/include/libkern/OSThermalNotification.h:119`): Gated behind `#if defined(__IPHONE_OS_VERSION_MIN_REQUIRED)` and marked `__OSX_AVAILABLE_STARTING(__MAC_NA, __IPHONE_2_0)`. Confirmed **`[MISSING]`** in `/usr/lib/libSystem.B.dylib` on macOS 27.2.1 (`arm64`).
- **`IOPMGetThermalWarningLevel()`** (`IOKit/pwr_mgt/IOPMLib.h:1181`) and **`pmset -g therm`**: Confirmed on `Mac15,11` (macOS 27.2.1) to return `kIOReturnNotFound` (`0xe00002f0` / `-536870160`; `pmset -g therm` prints `"Note: No thermal warning level has been recorded"`).
- **`machdep.xcpm.cpu_thermal_level` sysctl:** Intel XCPM-only; absent on Apple Silicon ([`metaspartan/mactop@84afa4b`](https://github.com/metaspartan/mactop/commit/84afa4b7249cc20f686c70afba347c1bd50b5cec)).

**APIs that DO work on Apple Silicon — and their 5-level vs. 4-level divergence:**

1. **Primary (recommended): Darwin `notify(3)` with `kOSThermalNotificationPressureLevelName` (`"com.apple.system.thermalpressurelevel"`)** from SDK header `usr/include/libkern/OSThermalNotification.h` (`__OSX_AVAILABLE_STARTING(__MAC_10_10, __IPHONE_7_0)`, **no root required**, **pure C/Rust FFI with zero Objective-C runtime**):
   - Subscribe via `notify_register_dispatch(kOSThermalNotificationPressureLevelName, &token, queue, handler)` (or read current state via `notify_register_check` + `notify_get_state(token, &state)`).
   - On `TARGET_OS_OSX` (`OSThermalNotification.h:42–47`), `state` uses **5 contiguous integer levels `0..=4`** *(warning: iOS uses `0, 10, 20, 30, 40, 50` — do not copy iOS constants!)*:
     - `0` = `kOSThermalPressureLevelNominal`
     - `1` = `kOSThermalPressureLevelModerate`
     - `2` = `kOSThermalPressureLevelHeavy` *(active CPU/GPU thermal throttling begins here)*
     - `3` = `kOSThermalPressureLevelTrapping` *(severe thermal containment / imminent emergency)*
     - `4` = `kOSThermalPressureLevelSleeping` *(thermal emergency sleep level — vetoed by `disablesleep 1`)*
   - Matches `powermetrics --samplers thermal` 1:1 (used by Bazel [`system_thermal_monitor_jni.cc`](https://github.com/bazelbuild/bazel/blob/83bddd49aae9e42b4aff1c79c4f437a31b9aec8c/src/main/native/darwin/system_thermal_monitor_jni.cc), [`metaspartan/mactop@44cf0c3`](https://github.com/metaspartan/mactop/commit/44cf0c353796207ebfd70a4fe2b06849c7fba62e), and [`angristan/MacThrottle`](https://github.com/angristan/MacThrottle)).

2. **Secondary (public Foundation API): `NSProcessInfo.processInfo.thermalState` + `NSProcessInfoThermalStateDidChangeNotification`** (`Foundation/NSProcessInfo.h:455–480`; Rust: `objc2-foundation`):
   - Exposes only **4 states**: `Nominal (0)`, `Fair (1)`, `Serious (2)`, `Critical (3)`.
   - **Empirically verified re-bucketing discrepancy on Apple Silicon:** Live probes on `Mac15,11` (macOS 27.2.1), corroborated by `metaspartan/mactop@44cf0c3` and `angristan/MacThrottle`, show that `NSProcessInfo.thermalState` collapses **both** `Moderate (1)` and `Heavy (2)` into `Fair (1)`:

| Darwin `OSThermalPressureLevel` (`com.apple.system.thermalpressurelevel`) | `powermetrics` label | `NSProcessInfo.thermalState` | Practical hardware meaning |
| --- | --- | --- | --- |
| `0` (`Nominal`) | Nominal | `Nominal (0)` | Normal operating envelope |
| `1` (`Moderate`) | Moderate | `Fair (1)` | Warm; fans ramping up |
| `2` (`Heavy`) | Heavy | **`Fair (1)`** *(collapsed!)* | Real CPU/GPU throttling active |
| `3` (`Trapping`) | Trapping | `Serious (2)` *(boundary has shifted on older macOS)* | Severe thermal containment |
| `4` (`Sleeping`) | Sleeping | `Critical (3)` | OS would force thermal emergency **System Sleep** (blocked by `disablesleep 1`) |

- **Implication for Decision #8:** Reading `kOSThermalNotificationPressureLevelName` directly via `notify_register_dispatch` + `notify_get_state` gives Caffeine exact 5-level granularity (distinguishing `Heavy` throttling from `Trapping` and `Sleeping`), works in pure Rust in both GUI app and helper daemon, and matches `powermetrics`. `NSProcessInfo.thermalState` can still be exposed/referenced as a sanity check or fallback if the Darwin notify key ever changes.

### 4.4 Reliably Triggering Immediate System Sleep After Restoring `disablesleep 0`

#### `IOPMSleepSystem(fb)` vs. `/usr/bin/pmset sleepnow`

- Both [`apple-oss-distributions/PowerManagement/pmset/pmset.m:696–714`](https://github.com/apple-oss-distributions/PowerManagement/blob/main/pmset/pmset.m) and arm64 disassembly of `/usr/bin/pmset` on macOS 27.2.1 (`0x1000075c8` / `0x1000075d0`) prove that **`pmset sleepnow` is literally a thin wrapper around `IOPMFindPowerManagement(MACH_PORT_NULL)` + `IOPMSleepSystem(fb)`**.
- **Privilege check (`apple-oss-distributions/xnu/iokit/Kernel/RootDomainUserClient.cpp:102–108`):** `secureSleepSystemOptions()` allows any task holding `kIOClientPrivilegeLocalUser` **or** `kIOClientPrivilegeAdministrator`. Therefore, **both** the unprivileged user menu-bar app and a root privileged helper can call `IOPMSleepSystem(fb)` directly via IOKit FFI (`objc2-io-kit` `pwr_mgt` feature) without spawning `pmset` and with direct access to the exact `IOReturn` status code. (Always release the port with `IOServiceClose(fb)`.)
- **Interaction with `IOPMAssertion`s:**
  - `IOPMSleepSystem(fb)` enters `IOPMrootDomain::sleepSystemOptions(NULL)` -> `privateSleepSystem(kIOPMSleepReasonSoftware)` -> `kStimulusDemandSystemSleep` -> `changePowerStateWithOverrideTo(SLEEP_STATE, kIOPMSleepReasonSoftware)` (`IOPMrootDomain.cpp:2860–2913`, `9062–9075`).
  - Because this is a **demand sleep** (not idle sleep), `kIOPMAssertPreventUserIdleSystemSleep` (`PreventUserIdleSystemSleep`) assertions do **not** block it.
  - However, in `checkSystemSleepAllowed()` (`IOPMrootDomain.cpp:7733–7743`), kernel driver clamps (`preventSystemSleepList`) and `kIOPMDriverAssertionCPUBit` (raised by deprecated `PreventSystemSleep`, `BackgroundTask`, `SoftwareUpdate`, `NetworkAccess`, per [`PMAssertions.c:5424–5440`](https://github.com/apple-oss-distributions/PowerManagement/blob/main/pmconfigd/PMAssertions.c)) can delay full S3/deep sleep (holding the Mac in Dark Wake), and apps get up to 30 seconds to acknowledge `kIOMessageSystemWillSleep` (`IOPMLib.h`). Caffeine should never hold deprecated `PreventSystemSleep` and must release all of its own assertions before triggering sleep.

#### The Two-Hop Asynchronous Race Condition After `disablesleep 0`

Calling `IOPMSleepSystem(fb)` or `pmset sleepnow` immediately after `pmset -a disablesleep 0` exits `0` is **racy and can fail with `kIOReturnNotPermitted` (`0xe00002e2`)** due to two distinct asynchronous hops proven in Apple's source code:

1. **Hop 1 (Userspace -> `powerd` -> XNU `setProperties`, ~50–250 ms):**
   - `pmset -a disablesleep 0` calls `IOPMSetSystemPowerSetting(kIOPMSleepDisabledKey, kCFBooleanFalse)` ([`pmset.m:802`](https://github.com/apple-oss-distributions/PowerManagement/blob/main/pmset/pmset.m)).
   - [`IOKitUser/pwr_mgt.subproj/IOPMEnergyPrefs.c:1622–1660`](https://github.com/apple-oss-distributions/IOKitUser/blob/main/pwr_mgt.subproj/IOPMEnergyPrefs.c) writes CFPreferences, calls `notify_post(kIOPMPrefsChangeNotify)`, and returns `kIOReturnSuccess` **synchronously before `powerd` reacts**.
   - Asynchronously, `powerd` handles `PMSettingsPrefsHaveChanged()` -> `PMActivateSystemPowerSettings()` -> `IORegistryEntrySetCFProperty(rootdomain, kIOPMSleepDisabledKey, kCFBooleanFalse)` ([`PMSettings.m:1346–1382`](https://github.com/apple-oss-distributions/PowerManagement/blob/main/pmconfigd/PMSettings.m)). (Empirically measured at ~0.25 s in [`peter46jan/dopamine-code`](https://github.com/peter46jan/dopamine-code).)
2. **Hop 2 (XNU `setProperties` -> `pmPowerStateQueue` workloop):**
   - In [`IOPMrootDomain.cpp:2055–2059`](https://github.com/apple-oss-distributions/xnu/blob/main/iokit/Kernel/IOPMrootDomain.cpp):
     ```cpp
     else if (key->isEqualTo(sleepdisabled_string.get())) {
         if ((b = OSDynamicCast(OSBoolean, obj))) {
             setProperty(key, b);                                                     // line 2057: visible in IORegistry first
             pmPowerStateQueue->submitPowerEvent(kPowerEventUserDisabledSleep, b);    // line 2058: flips userDisabledAllSleep async
         }
     }
     ```
   - `IORegistry` reflects `"SleepDisabled" = false` on line 2057 slightly *before* `pmPowerStateQueue` executes `kPowerEventUserDisabledSleep` (`userDisabledAllSleep = false`, line 8388). If `IOPMSleepSystem(fb)` arrives in that window, `privateSleepSystem()` (`IOPMrootDomain.cpp:2903–2905`) calls `checkSystemSleepEnabled()`, sees `userDisabledAllSleep == true`, and returns **`kIOReturnNotPermitted` (`0xe00002e2`)**.

#### Race-Free Emergency System Sleep Sequence

1. Release all Caffeine-owned `IOPMAssertion`s (`PreventUserIdleSystemSleep`, `PreventUserIdleDisplaySleep`).
2. Issue `disablesleep 0` via the privileged helper (`pmset -a disablesleep 0` or direct `IOPMSetSystemPowerSetting(kIOPMSleepDisabledKey, kCFBooleanFalse)`).
3. **Close Hop 1:** Poll (every ~25 ms, bounded timeout e.g. 3 s) or observe `IORegistryEntryCreateCFProperty(IOPMrootDomain, CFSTR("SleepDisabled"), ...)` until it reads `false`.
4. **Close Hop 2:** Open `fb = IOPMFindPowerManagement(MACH_PORT_NULL)`, invoke `IOPMSleepSystem(fb)`, and **retry with short backoff** (e.g., 50 ms -> 100 ms -> 200 ms, up to ~2 s) specifically while the return code is `kIOReturnNotPermitted` (`0xe00002e2`), closing `fb` via `IOServiceClose(fb)` when finished.
5. *(Fallback safety note)*: Once `SleepDisabled` is `false` and the lid is already closed (`AppleClamshellState == Yes`), `IOPMSleepSystem(fb)` forces immediate `kIOPMSleepReasonSoftware` **System Sleep** even if clamshell sleep evaluation is delayed by transient assertions or external-display debounce.

---

## 5. Primary Sources

1. **Apple Xcode MacOSX SDK `27.2` headers (inspected locally on `Mac15,11`, macOS `27.2.1` build `26B131`):**
   - `usr/include/libkern/OSThermalNotification.h` (`OSThermalPressureLevel`, `kOSThermalNotificationPressureLevelName`, `OSThermalNotificationCurrentLevel` marked `__MAC_NA`)
   - `usr/include/notify.h` (`notify_register_dispatch`, `notify_register_check`, `notify_get_state`, `notify_cancel`)
   - `System/Library/Frameworks/Foundation.framework/Headers/NSProcessInfo.h` (`NSProcessInfoThermalState`, `NSProcessInfoThermalStateDidChangeNotification`)
   - `System/Library/Frameworks/IOKit.framework/Headers/pwr_mgt/IOPMLib.h` (`IOPMFindPowerManagement`, `IOPMSleepSystem`, `IOPMGetThermalWarningLevel`, `kIOPMAssertPreventUserIdleSystemSleep`, `kIOPMAssertPreventUserIdleDisplaySleep`, deprecated `kIOPMAssertionTypePreventSystemSleep`)
   - `System/Library/Frameworks/IOKit.framework/Headers/ps/IOPowerSources.h` & `IOPSKeys.h` (`IOPSCopyPowerSourcesInfo`, `IOPSNotificationCreateRunLoopSource`, `IOPSCreateLimitedPowerNotification`, `kIOPSNotifyTimeRemaining`, `kIOPSNotifyPowerSource`, `kIOPSNotifyLowBattery`)
   - `System/Library/Frameworks/IOKit.framework/Headers/IOReturn.h` (`kIOReturnNotPrivileged = 0xe00002c1`, `kIOReturnNotPermitted = 0xe00002e2`, `kIOReturnNotFound = 0xe00002f0`)
   - `System/Library/Frameworks/CoreAudio.framework/Headers/AudioHardware.h` & `AudioHardwareBase.h` (`kAudioHardwarePropertyDefaultOutputDevice`, `kAudioHardwarePropertyDefaultSystemOutputDevice`, `kAudioHardwarePropertyServiceRestarted`, `kAudioDevicePropertyMute`, `kAudioDevicePropertyVolumeScalar`, `kAudioDevicePropertyDeviceUID`, `kAudioDevicePropertyPreferredChannelsForStereo`, `kAudioObjectPropertyElementMain`, `AudioObjectAddPropertyListenerBlock`)
   - `System/Library/Frameworks/AudioToolbox.framework/Headers/AudioHardwareService.h` (`kAudioHardwareServiceDeviceProperty_VirtualMainVolume`)
   - Local `/usr/bin/pmset` arm64 disassembly (`objdump --macho -d`) and entitlements (`codesign -d --entitlements - /usr/bin/pmset`)
2. **Apple Open Source:**
   - XNU [`IOPMrootDomain.cpp`](https://github.com/apple-oss-distributions/xnu/blob/main/iokit/Kernel/IOPMrootDomain.cpp) (lines 2055–2059, 2859–2913, 7665–7786, 8340–8390, 9062–9075)
   - XNU [`RootDomainUserClient.cpp`](https://github.com/apple-oss-distributions/xnu/blob/main/iokit/Kernel/RootDomainUserClient.cpp) (lines 87–132, 474–504)
   - PowerManagement [`pmconfigd/PMDisplay.m`](https://github.com/apple-oss-distributions/PowerManagement/blob/main/pmconfigd/PMDisplay.m) (lines 231–256, 544–565)
   - PowerManagement [`pmconfigd/PMSettings.m`](https://github.com/apple-oss-distributions/PowerManagement/blob/main/pmconfigd/PMSettings.m) (lines 1149–1184, 1330–1449)
   - PowerManagement [`pmconfigd/PMAssertions.c`](https://github.com/apple-oss-distributions/PowerManagement/blob/main/pmconfigd/PMAssertions.c) (lines 1389–1470, 5174–5181, 5422–5454)
   - PowerManagement [`pmset/pmset.m`](https://github.com/apple-oss-distributions/PowerManagement/blob/main/pmset/pmset.m) (lines 696–719, 800–811, 982–1008)
   - IOKitUser [`pwr_mgt.subproj/IOPMEnergyPrefs.c`](https://github.com/apple-oss-distributions/IOKitUser/blob/main/pwr_mgt.subproj/IOPMEnergyPrefs.c) (lines 1622–1670), [`pwr_mgt.subproj/IOPMLib.c`](https://github.com/apple-oss-distributions/IOKitUser/blob/main/pwr_mgt.subproj/IOPMLib.c) (lines 102–152), and [`ps.subproj/IOPowerSources.c`](https://github.com/apple-oss-distributions/IOKitUser/blob/main/ps.subproj/IOPowerSources.c) (lines 442–460)
3. **Primary Open-Source macOS & Rust Reference Implementations:**
   - Display brightness: [`MonitorControl/MonitorControl` (`AppleDisplay.swift`)](https://github.com/MonitorControl/MonitorControl/blob/main/MonitorControl/Model/AppleDisplay.swift), [`alin23/Lunar` (`AppleNativeControl.swift`, `Display.swift`)](https://github.com/alin23/Lunar/blob/master/Lunar/Control/AppleNativeControl.swift), [`didriksg/Crisp` (`BrightnessService.swift`)](https://github.com/didriksg/Crisp/blob/8b16cd72/Crisp/Services/BrightnessService.swift), [`fainir/mac-keepawake` (`dsbright.c`, `lid-brightness.sh`)](https://github.com/fainir/mac-keepawake/blob/main/src/dsbright.c), [`deezeddd/LidAwake-Mac` (`main.swift`)](https://github.com/deezeddd/LidAwake-Mac/blob/main/main.swift)
   - Screen lock & `disablesleep` behavior: [`Hammerspoon/hammerspoon` (`libcaffeinate.m`)](https://github.com/Hammerspoon/hammerspoon/blob/master/extensions/caffeinate/libcaffeinate.m), [`chromium/src` (`base/mac/login_util.cc`)](https://chromium.googlesource.com/chromium/src/+/7489d29318d45c0342413423e046de7f686d3eeb/base/mac/login_util.cc), [`manaflow-ai/cmux` PR #9795](https://github.com/manaflow-ai/cmux/pull/9795), [`peter46jan/dopamine-code` (`DisplayControl.swift`, `ScreenLock.swift`, `SleepFlag.swift`)](https://github.com/peter46jan/dopamine-code), [`Illyism/awake`](https://github.com/Illyism/awake)
   - CoreAudio mute/volume fallback: [`rnine/SimplyCoreAudio` (`AudioDevice+VirtualMainOutput.swift`, `AudioDevice+Channel.swift`)](https://github.com/rnine/SimplyCoreAudio/blob/develop/Sources/SimplyCoreAudio/Public/AudioDevice+VirtualMainOutput.swift), [`kyleneideck/BackgroundMusic` (`BGMAudioDevice.cpp`)](https://github.com/kyleneideck/BackgroundMusic/blob/master/BGMApp/BGMApp/BGMAudioDevice.cpp)
   - Thermal pressure: [`bazelbuild/bazel` (`system_thermal_monitor_jni.cc`)](https://github.com/bazelbuild/bazel/blob/83bddd49aae9e42b4aff1c79c4f437a31b9aec8c/src/main/native/darwin/system_thermal_monitor_jni.cc), [`metaspartan/mactop@44cf0c3`](https://github.com/metaspartan/mactop/commit/44cf0c353796207ebfd70a4fe2b06849c7fba62e), [`angristan/MacThrottle`](https://github.com/angristan/MacThrottle), [Apple Energy Efficiency Guide — Respond to Thermal State Changes](https://developer.apple.com/library/archive/documentation/Performance/Conceptual/power_efficiency_guidelines_osx/RespondToThermalStateChanges.html)
   - Rust bindings: [`madsmtm/objc2`](https://github.com/madsmtm/objc2) (`objc2-core-audio`, `objc2-audio-toolbox`, `objc2-core-graphics`, `objc2-io-kit`, `objc2-foundation`, `dispatch2`)
