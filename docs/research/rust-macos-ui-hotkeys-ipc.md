# Ultra-Lightweight Native Rust macOS Menu-Bar UI Stack, Hotkeys, and IPC

Research note for [Jbmanllr/caffeine#5](https://github.com/Jbmanllr/caffeine/issues/5).

**Scope**: Evaluate primary-source technical options and trade-offs for a zero-WebView, ultra-low-RAM, Rust-first macOS menu-bar utility (**Caffeine**) that prevents **System Sleep**, manages **App Suspension** of **Suspended Apps**, tracks **Watched Processes**, and integrates with a companion `caffeine` CLI and a privileged helper.

**Local SDK baseline verified during research**: Xcode `MacOSX.sdk` (`macosx27.2` at `/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX.sdk`) and macOS `27.2.1` (`26B131`) man pages, alongside upstream crate repositories and Apple Developer documentation.

---

## Executive Summary

| Area | Recommended Primary Path | Key Trade-off / Fallback |
| --- | --- | --- |
| **1. Native UI stack** | **Pure Rust `objc2` (`0.6.5`) + `objc2-app-kit` (`0.3.2`) + `objc2-foundation` (`0.3.2`)** driving `NSStatusItem`, `NSPopover`, and `NSTabViewController` Settings | Lowest idle `phys_footprint` (~8–15 MB), single Cargo build, full native AppKit/Liquid Glass support; ~3× more imperative UI code than SwiftUI. Reject `tray-icon` + `muda` (no `NSPopover` or custom controls). Keep Rust `staticlib` + thin Swift/AppKit+SwiftUI shell (`cbindgen` or `uniffi`) as fallback only if Settings UI complexity outgrows Auto Layout — and tear down `NSHostingController` whenever hidden. |
| **2. Launch at Login** | **`SMAppService.mainApp`** (via `objc2-service-management 0.3.2`) in an **ad-hoc signed** (`codesign --force --deep --sign -`) `.app` bundle | Clean *Open at Login* UX and survives bundle relocation; empirically works with ad-hoc signing on modern macOS, though Apple TN3127 warns ad-hoc Designated Requirements change per rebuild (stable across upgrades requires Developer ID). Unsigned/unbundled binaries fail with `kSMErrorInvalidSignature` and must fall back to `~/Library/LaunchAgents/*.plist` with `AssociatedBundleIdentifiers`. |
| **3. Global Hotkeys** | **Carbon `RegisterEventHotKey`** (`HIToolbox/CarbonEvents.h`, `kEventHotKeyExclusive`), directly via thin FFI or `global-hotkey 0.10.0` (excluding media keys) | **Zero TCC permissions** (no Accessibility or Input Monitoring prompt), works on Apple Silicon (`__LP64__` carved out, not deprecated in `macosx27.2` SDK), swallows keystroke. Cannot bind modifier-only combos or detect `com.apple.symbolichotkeys` conflicts automatically. Reject `CGEventTap` and `NSEvent.addGlobalMonitorForEvents` (both require TCC grants; passive tap / `NSEvent` cannot swallow events). |
| **4. Local IPC** | **Unix domain sockets (`AF_UNIX`, `SOCK_STREAM`)** via `std::os::unix::net` (or `dispatch2` GCD read source), **NDJSON** framing (`serde_json` with hard line-size cap), **`LOCAL_PEERCRED` / `getpeereid`** verification | Zero async-runtime bloat (`tokio`-free), ~0% idle CPU. Critical XNU kernel finding (`uipc_usrreq.c`): `LOCAL_PEERCRED` is an immutable `connect(2)`-time UID/GID snapshot, whereas `LOCAL_PEERPID` and `LOCAL_PEERTOKEN` are resolved lazily from `peerso->last_pid` (not connect-stamped). Keep socket paths well under macOS's **104-byte `sun_path` limit** (`~/Library/Caches/caffeine/ipc.sock` for user CLI; `/var/run/caffeine-helper.sock` or `launchd` `Sockets` for root helper). |

---

## 1. Native `NSPopover` + Settings Window UI Stack (Zero-WebView)

### Measuring Memory Accurately on macOS

On macOS, `ps rss` includes clean shared pages mapped from the `dyld` shared cache (AppKit, CoreGraphics, SwiftUI, Metal), inflating apparent memory by ~2–3×. Activity Monitor's **Memory** column corresponds to the kernel's `ri_phys_footprint` (`footprint` CLI tool) — private dirty + compressed memory charged to the process. All idle-memory comparisons below distinguish `phys_footprint` from raw RSS.

### Option A: Pure Rust with `objc2` + `objc2-app-kit` + `objc2-foundation`

- **Current crate versions & maturity** (verified on crates.io & [`madsmtm/objc2`](https://github.com/madsmtm/objc2)):
  - `objc2` `0.6.5` (released 2026-10-05; 183M+ downloads, 1,674 dependents, MIT).
  - `objc2-app-kit` `0.3.2`, `objc2-foundation` `0.3.2`, `objc2-core-foundation` `0.3.2`, `objc2-service-management` `0.3.2` (published 2025-10-04; MSRV 1.71; auto-generated via `header-translator` from Apple SDK headers).
  - `dispatch2` `0.3.1` (released 2026-02-26; bindings to Apple's Grand Central Dispatch / `libdispatch`).
  - **Stability caveat**: Still pre-1.0 (`0.6.x` / `0.3.x`), so minor releases have historically introduced syntax changes (e.g., `declare_class!` -> `define_class!` in `objc2 0.6.0`). Pin exact workspace versions and use `default-features = false` with explicit per-class features (`NSPopover`, `NSStatusBar`, `NSStatusItem`, `NSStatusBarButton`, `NSStackView`, `NSLayoutConstraint`, `NSSwitch`, `NSSlider`, `NSDatePicker`, `NSTabView`, `NSTabViewController`, `NSToolbar`, `NSVisualEffectView`, `NSGlassEffectView`, `NSAppearance`, `NSColor`, `NSWindow`) to keep compile times fast.
- **Safety & Rust ergonomics**:
  - **Compile-time main-thread enforcement**: `MainThreadMarker` (moved into `objc2 0.6.0` and re-exported by `objc2-foundation`) and the `MainThreadOnly` marker trait statically prevent constructing or accessing AppKit UI objects (`NSApplication`, `NSView`, `NSWindow`, `NSStatusItem`) off the main thread.
  - **Objective-C subclassing**: `define_class!` declares custom delegates (`NSApplicationDelegate`, `NSPopoverDelegate`, `NSWindowDelegate`) and `NSViewController` subclasses with Rust ivars. Because Objective-C methods receive `&self` (shared reference), mutable UI state inside ivars uses `Cell<T>` / `RefCell<T>` / `OnceCell<T>` (see [`madsmtm/objc2` interior mutability docs](https://github.com/madsmtm/objc2/blob/main/docs/interior_mutability.md)).
  - **Unsafe surface**: Bounded to `define_class!` method signatures, `msg_send![super(this), init]`, selector wiring (`sel!(...)`), and specific AppKit lifetime invariants (e.g., `window.setReleasedWhenClosed(false)` when owning an `NSWindow` outside an `NSWindowController`, per [`hello_world_app.rs`](https://github.com/madsmtm/objc2/blob/main/examples/app/hello_world_app.rs)).
- **Native controls & macOS fidelity** (verified in `objc2-app-kit 0.3.2` [`Cargo.toml`](https://raw.githubusercontent.com/madsmtm/objc2/main/framework-crates/objc2-app-kit/Cargo.toml) and local `MacOSX.sdk` AppKit headers):
  - **Menu-bar item**: `NSStatusBar::systemStatusBar().statusItemWithLength(NSVariableStatusItemLength)`, `autosaveName` (macOS 10.12+, persists position across relaunches), template `NSImage` (`setTemplate(true)`) so macOS automatically adapts icon contrast to Light/Dark menu bars and wallpaper tinting. Set `LSUIElement = true` in `Info.plist` (or `NSApplicationActivationPolicy::Accessory`) for no Dock icon or menu bar.
  - **Popover**: `NSPopover` with `NSPopoverBehavior::Transient` (auto-dismisses on outside click and Escape), anchored via `showRelativeToRect_ofView_preferredEdge` to `statusItem.button(mtm)`. Use `NSPopoverDelegate` (`popoverWillShow:` / `popoverDidClose:`) to refresh UI only while visible and stop UI timers when hidden. Note that macOS 27.0 adds `NSStatusItemExpandedInterfaceDelegate` (`NSStatusItem.h` / `NSStatusItemExpandedInterfaceSession.h`) for native keyboard navigation and menu tracking of non-`NSMenu` expanded interfaces.
  - **Controls**: Every control Caffeine needs is a first-class AppKit class in `objc2-app-kit`:
    - Toggle switch: `NSSwitch` (macOS 10.15+, `NSSwitch.h`)
    - Sliders (brightness / battery floor): `NSSlider`
    - Date/time picker (wake timer / schedule): `NSDatePicker` (`NSDatePickerStyle`, `NSDatePickerElementFlags`, `NSDatePicker.h`)
    - Layout: `NSStackView` + `NSGridView` + `NSLayoutConstraint` / `NSLayoutAnchor` (no manual frame math required)
    - Settings window tabs: `NSTabViewController` with `NSTabViewControllerTabStyle::Toolbar` (`NSTabViewController.h` — automatically generates the standard macOS Settings window toolbar and lazily loads each tab's child `NSViewController` view only when selected!)
  - **Dark/Light mode, Vibrancy & Liquid Glass**:
    - Semantic `NSColor`s (`labelColor`, `secondaryLabelColor`, `controlAccentColor`, `separatorColor`) and `effectiveAppearance` automatically track system Light/Dark switches and Accent Color changes with zero custom theme code.
    - `NSVisualEffectView` (`NSVisualEffectMaterial::Popover`, `BehindWindow`) provides native vibrancy on macOS 13–15, and `objc2-app-kit 0.3.2` already exposes `NSGlassEffectView` (`NSGlassEffectView.h`, macOS 26.0+) for native Liquid Glass styling on macOS 26/27.
- **Idle footprint & binary size**:
  - Single Cargo workspace, single Mach-O executable (~1–3 MB stripped release binary).
  - Real-world pure AppKit menu-bar utilities report **~10–15 MB `phys_footprint` at idle** (vs 30–56 MB for SwiftUI equivalents; see empirical field reports by [Woojin Ahn, 2026](https://dev.to/woojinahn/a-13mb-cursor-monitor-appkit-undocumented-apis-zero-dependencies-1k72) and [Simone Ruggiero, 2026](https://medium.com/@simonsruggi/i-built-a-ram-monitor-for-the-mac-menu-bar-the-hard-part-was-making-it-not-use-ram-35f1cc966647)).
  - **Memory detail for `NSPopover`**: Even in pure AppKit, `NSPopover` retains window/backdrop surfaces (~10–25 MB) after its first open if kept allocated. Lazily instantiating the popover's `contentViewController` (or releasing and recreating the `NSPopover` / borderless `NSPanel` on close) keeps long-term idle memory near the launch baseline.

### Option B: `tray-icon` + `muda`

Verified directly from [`tauri-apps/tray-icon`](https://raw.githubusercontent.com/tauri-apps/tray-icon/dev/src/platform_impl/macos/mod.rs) (`0.28.0`, MSRV 1.92) and [`tauri-apps/muda`](https://raw.githubusercontent.com/tauri-apps/muda/dev/src/lib.rs) (`0.21.2`/`0.22`):

- **Does `tray-icon` support `NSPopover`?** **No.** `TrayIconAttributes.menu` accepts only `Option<Box<dyn muda::ContextMenu>>` (`NSMenu`). Clicking the icon either pops the `NSMenu` (via `setMenu` -> `performClick` -> `setMenu(None)`) or emits `TrayIconEvent::Click` on a `crossbeam-channel`. While `tray-icon` exposes `rect()` and `ns_status_item(&self) -> Option<&Retained<NSStatusItem>>`, it provides zero popover, panel, or window primitives.
- **Does `muda` support sliders, switches, date pickers, or custom `NSView` menu items?** **No.** `muda::MenuItemKind` has exactly five variants: `MenuItem`, `Submenu`, `Check`, `Icon`, and `Predefined` (separators and standard edit/app items). It does not wrap `NSMenuItem.setView:`.
- **Underlying implementation**: On macOS, `tray-icon` and `muda` already depend on `objc2 0.6` and `objc2-app-kit 0.3.2` — and `tray-icon` installs a custom `NSView` subview (`TaoTrayTarget`) onto `NSStatusBarButton` to intercept `mouseDown:`/`rightMouseDown:`.
- **Verdict**: **Unfit as Caffeine's UI stack.** Because Caffeine requires an interactive `NSPopover` (toggle switch, timer/date picker, brightness/battery sliders, Profile and **Watched Process** status) plus a multi-section Settings window, using `tray-icon` + `muda` would still force building the entire popover and Settings UI in `objc2-app-kit` or Swift while adding cross-platform indirection (`crossbeam-channel`, `png`, `TaoTrayTarget` subview) for a macOS-only app.

### Option C: Rust Core (`staticlib`) + Thin Native Swift/SwiftUI/AppKit Shell

- **Architecture**: Core logic (wake state machine, config, IPC client/server, **Watched Process** monitoring, **App Suspension** orchestration) compiles as a Rust `staticlib` (`libcaffeine_core.a`). A thin Swift executable inside `Caffeine.app` owns `@main` / `NSApplication` and renders UI.
- **Important SwiftUI shell caveat — `MenuBarExtra(.window)` vs `NSStatusItem` + `NSPopover` + `NSHostingController`**:
  - Apple's [`MenuBarExtra`](https://developer.apple.com/documentation/swiftui/menubarextra) (macOS 13+, `.menuBarExtraStyle(.window)`) has **no public API to open or close programmatically** (blocking summon via global hotkey), cannot distinguish left-click vs right-click, and terminates a menu-bar-only app if the user removes the extra when it is the primary scene.
  - Therefore, production SwiftUI menu-bar apps still use an **AppKit `NSStatusItem` + `NSPopover` shell** (via `@NSApplicationDelegateAdaptor`) embedding SwiftUI content via `NSHostingController` (`sizingOptions = .preferredContentSize`, `NSHostingSizingOptions` in `SwiftUI.swiftinterface`, macOS 13+), paired with a SwiftUI `Settings` scene (macOS 11+) or `NSWindow` + `NSHostingController` for grouped macOS Settings forms (`Form { ... }.formStyle(.grouped)`).
- **Binary size**: Since macOS 10.14.4 (Swift 5 ABI stability), the Swift runtime and SwiftUI reside in the OS `dyld` shared cache, so the Swift shell adds minimal disk size (~200–500 KB) on top of the Rust `staticlib`.
- **Idle RAM & long-uptime memory trap**:
  - SwiftUI's AttributeGraph, view-graph machinery, and hosting layer carry measurable baseline overhead: real-world `footprint` measurements of SwiftUI menu-bar apps typically land around **~27–56 MB idle** and **~55–65 MB with Settings open** (see [mectrics architecture measurements](https://github.com/farukkamcici/mectrics/blob/main/docs/architecture.md): 27.0 MB p95 menu-bar-only, 62.1 MB with Settings open; [Woojin Ahn, 2026](https://dev.to/woojinahn/a-13mb-cursor-monitor-appkit-undocumented-apis-zero-dependencies-1k72): ~56 MB SwiftUI vs ~13 MB AppKit).
  - **Hidden-popover growth bug**: Keeping an `NSHostingController` attached to a closed `NSPopover`/`NSPanel` while model state updates arrive continues running SwiftUI `NSHostingView` view-graph transactions offscreen, which has been observed leaking hundreds of thousands of reachable `Observation` registrars (~180 MB over ~6 days idle; see [`japananh/aimonitor` commit `79e4398`](https://github.com/japananh/aimonitor/commit/79e4398b89bb135e3d0dbdd833c50654081e84a2)). If Option C is chosen, the SwiftUI tree **must** be instantiated lazily in `popoverWillShow` and torn down (replaced with `nil`/empty controller) in `popoverDidClose`.
- **FFI bridge choices**:
  - **C ABI + [`cbindgen`](https://github.com/mozilla/cbindgen)**: Zero runtime overhead, minimal build complexity, ideal if the UI boundary is small (e.g., coarse-grained JSON state snapshots + command dispatch + single state-change callback). Manual pointer/string ownership glue.
  - **[`swift-bridge`](https://github.com/chinedufn/swift-bridge) (`0.1.59`, updated 2026-01-06)**: Specialized Rust<->Swift zero-serialization bridge (`String`, `Option`, `Result`, transparent structs/enums, opaque types). Caveats: small ecosystem (30 crates.io dependents), several Rust std types (`&[T]`, `Arc<T>`, `SwiftArray`) still unimplemented, and an aggressive MSSV policy (currently Swift 6.0+; may bump to any Swift version >= 1 month old).
  - **[`uniffi`](https://github.com/mozilla/uniffi-rs) (`0.33.0`, Mozilla, updated 2026-11-25)**: Production-proven in Firefox iOS/macOS; rich type system (records, enums, `Arc` objects, foreign callback traits, `uniffi-bindgen-swift` generating C header + modulemap + Swift wrapper). Caveats: copies values across the FFI boundary (negligible for UI state updates), pre-1.0 churn, partial Swift 6 `Sendable` async edges, and extra codegen/build steps.

### UI Stack Comparison Matrix

| Criterion | Option A: Pure Rust `objc2-app-kit` | Option B: `tray-icon` + `muda` | Option C: Rust `staticlib` + Swift/SwiftUI Shell |
| --- | --- | --- | --- |
| **Zero WebView** | Yes | Yes | Yes |
| **Interactive `NSPopover` controls** (switch, sliders, date picker) | Full native AppKit (`NSSwitch`, `NSSlider`, `NSDatePicker`) | **Not supported** (`NSMenu` only) | Full native SwiftUI inside `NSHostingController` |
| **Settings window (tabs/forms)** | Native (`NSTabViewController` toolbar tabs + `NSGridView`/`NSStackView`) | **Not supported** | Ergonomic declarative `Form` / `TabView` / `Settings` |
| **Idle `phys_footprint` (menu bar closed)** | **~8–15 MB** (lowest) | ~8–12 MB (menu-only) | ~25–50 MB (~15–25 MB if SwiftUI view torn down when hidden) |
| **Disk binary size (stripped arm64)** | ~1–3 MB (single binary) | ~1–2 MB | ~1.5–4 MB (single binary linking Swift dyld shared cache) |
| **Dark/Light mode, Vibrancy, Liquid Glass** | Automatic (`NSVisualEffectView`, `NSGlassEffectView`, semantic `NSColor`) | `NSMenu` only | Automatic (native SwiftUI materials + Liquid Glass) |
| **Build & CI complexity** | **Lowest** (`cargo build` + thin bundle script) | Low (`cargo build`) | Moderate–High (Cargo + SwiftPM/`xcodebuild` + FFI codegen) |
| **UI code ergonomics** | Verbose imperative Auto Layout (~3× SwiftUI LOC) | Minimal (menus only) | **Highest** declarative ergonomics |

**Recommendation for #11**: Default to **Option A (Pure Rust `objc2` + `objc2-app-kit` + `objc2-foundation`)**. Caffeine's UI surface is bounded (one compact popover + one structured Settings window), and Option A satisfies the single-digit to low-double-digit MB memory goal with a single Cargo build and zero FFI boundary maintenance. Reserve **Option C** (`cbindgen` C ABI or `uniffi` + AppKit `NSStatusItem`/`NSPopover` + lazily created/torn-down `NSHostingController`) strictly as a fallback if prototyping (#12) proves the Settings UI is too complex to maintain cleanly in imperative AppKit.

---

## 2. Launch at Login for Unsigned or Ad-Hoc Signed `.app` Bundles

Primary sources verified: local `MacOSX.sdk` `ServiceManagement.framework/Headers/SMAppService.h` and `SMErrors.h`, `man 5 launchd.plist`, Apple Developer Documentation ([`SMAppService`](https://developer.apple.com/documentation/servicemanagement/smappservice), [Updating helper executables](https://developer.apple.com/documentation/servicemanagement/updating-helper-executables-from-earlier-versions-of-macos)), Apple Technical Note [TN3127: Inside Code Signing: Requirements](https://developer.apple.com/documentation/technotes/tn3127-inside-code-signing-requirements), [`objc2-service-management` `0.3.2`](https://crates.io/crates/objc2-service-management), [`auto-launch` `0.6.0`](https://crates.io/crates/auto-launch), and empirical VM testing on macOS 26.6.2 ([Dully Labs, 2026](https://dullylabs.com/notes/launch-at-login-ad-hoc-signed-macos-apps/)).

### Option 1: `SMAppService.mainApp` (macOS 13+)

From `SMAppService.h` (`macosx27.2` SDK):
- *"Apps that use `SMAppService` APIs must be code signed."*
- *"If the app bundle is not properly code signed, this API will return error `kSMErrorInvalidSignature`"* (`SMErrors.h`: `kSMErrorInvalidSignature = 3`).
- *"If the service is already registered, this API will return error `kSMErrorAlreadyRegistered`"* (`12`); if denied in System Settings, `kSMErrorLaunchDeniedByUser` (`11`).
- **Distinction from `SMAppService.daemon(plistName:)`**: `SMAppService.h` additionally specifies *"Apps that contain LaunchDaemons must be notarized."* (Notarization requires a paid **Developer ID Application** certificate; ad-hoc signed apps fail `SMAppService.daemon` registration — see also [microsoft/Procexp-Mac RELEASE.md](https://raw.githubusercontent.com/microsoft/Procexp-Mac/main/docs/RELEASE.md)). That notarization rule applies to bundled `LaunchDaemons`, **not** `SMAppService.mainApp`.

Behavior across signing states for `SMAppService.mainApp`:

| Build / Signing State | `SMAppService.mainApp.register()` Behavior | System Settings UX & Caveats |
| --- | --- | --- |
| **Unbundled binary** (e.g., `cargo run` / `target/debug/caffeine`) or **unsigned `.app`** | **Fails** (`kSMErrorInvalidSignature` / codesigning `-67028`, or `status == .notFound`). | Cannot use `SMAppService.mainApp`. |
| **Ad-hoc signed `.app`** (`codesign --force --deep --sign - Caffeine.app`) | **Works empirically on modern macOS** (verified in clean VM reboot tests on macOS 26.6.2: launches at login, survives rebuild at same path and bundle move `/Applications` -> `~/Apps`, no duplicate Background Task Management entries, accurate live `status`). | Appears cleanly under **System Settings -> General -> Login Items & Extensions -> Open at Login** (Kind: *Application*). **Caveat (TN3127 & Apple DTS)**: Ad-hoc code has a Designated Requirement (DR) bound to the exact build's `cdhash`, so Apple explicitly warns macOS cannot guarantee tracking "same app" across rebuilds for BTM/TCC consent on all macOS versions. Distributing to other machines also hits Gatekeeper quarantine without Developer ID + notarization. |
| **Developer ID signed (+ notarized) `.app`** | **Fully supported.** Stable DR (`anchor apple generic` + Team ID + `CFBundleIdentifier`). | Survives updates, moves, and Gatekeeper cleanly. |

**Rust bindings**: Available directly via `objc2-service-management 0.3.2` (`SMAppService::mainAppService()`, `registerAndReturnError()`, `unregisterAndReturnError()`, `status()`, `openSystemSettingsLoginItems()`) with zero third-party wrapper needed. (Note: `auto-launch 0.6.0` supports `LaunchAgent`, `AppleScript`, and `SMAppService` via `smappservice-rs`, but for a macOS-only app already using `objc2`, calling `objc2-service-management` directly avoids duplicate Objective-C runtime crates.)

### Option 2: User `~/Library/LaunchAgents/<label>.plist` (Legacy LaunchAgent)

From `man 5 launchd.plist` and `SMAppService.h`:
- **Signing requirement**: **None.** Works for unsigned `.app` bundles, ad-hoc signed `.app` bundles, and raw CLI binaries.
- **macOS 13+ Background Task Management (BTM) UX**:
  - macOS detects plists dropped into `~/Library/LaunchAgents/`, posts a system notification (*"Background Items Added"* / *"App Background Activity"*), and lists the item under **System Settings -> General -> Login Items & Extensions -> Allow in the Background** (not *Open at Login*).
  - Unsigned/ad-hoc items appear as **"Item from unidentified developer"** unless associated with a signed developer identity. Including the `AssociatedBundleIdentifiers` key (`launchd.plist(5)`) links the job to the app's name and icon in System Settings.
  - If the user toggles it off in System Settings, `launchd` refuses to start it even though the plist still exists on disk. The app can query whether the user revoked consent via `SMAppService.statusForLegacyPlist(at:)` (`statusForLegacyURL:` in `SMAppService.h`, macOS 13+).
- **Critical fragility (path hardcoding)**:
  - `BundleProgram` (bundle-relative executable path) is **only** supported for plists registered through `SMAppService` (`launchd.plist(5)`). A legacy plist in `~/Library/LaunchAgents/` must use an absolute path in `ProgramArguments`.
  - If the user moves `Caffeine.app` (e.g., from `~/Downloads` to `/Applications`), `launchd` fails silently at login with exit status `78` (`EX_CONFIG`), while BTM and `SMAppService.statusForLegacyPlist(at:)` continue reporting `SMAppServiceStatusEnabled` (verified in [Dully Labs VM tests](https://dullylabs.com/notes/launch-at-login-ad-hoc-signed-macos-apps/)).

### Launch at Login Recommendation

1. Always package Caffeine as a proper `.app` bundle (`Info.plist` with `CFBundleIdentifier`, `LSUIElement = true`) and **ad-hoc sign it by default** (`codesign --force --deep --sign -`) in local/open-source builds (upgrading to Developer ID + notarization for public distribution).
2. Use **`SMAppService.mainApp`** as the primary Launch at Login mechanism:
   - Guard first-run registration so dev builds outside `/Applications` or `~/Applications` do not pollute Login Items.
   - Always read `SMAppService.mainApp.status` live when opening Settings (never rely solely on a cached boolean in Caffeine's config file, since users can toggle Login Items in System Settings).
   - If `status == RequiresApproval`, display an inline notice with a button calling `SMAppService::openSystemSettingsLoginItems()`.
   - If `register()` returns `kSMErrorInvalidSignature` (e.g., a developer running an unsigned/unbundled binary), surface a clear diagnostic or optionally offer a `~/Library/LaunchAgents/<bundle-id>.plist` fallback (setting `AssociatedBundleIdentifiers` and reconciling `ProgramArguments` against the current executable path on each app launch).

---

## 3. Global Keyboard Shortcuts on macOS & Privacy Permissions

Primary sources verified: local `MacOSX.sdk` `Carbon.framework/Frameworks/HIToolbox.framework/Headers/CarbonEvents.h` (lines 15384–15506), `CarbonEventsCore.h` (`IsSecureEventInputEnabled`), `CoreGraphics.framework/Headers/CGEvent.h` (lines 250–305, 398–410), `AppKit.framework/Headers/NSEvent.h` (lines 545–555), `ApplicationServices.framework/.../HIServices.framework/Headers/AXUIElement.h`, Apple Archive [Monitoring Events](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/EventOverview/MonitoringEvents/MonitoringEvents.html), Apple DTS ([Quinn on Developer Forums thread 735223 / 707680](https://github.com/nikitabobko/AeroSpace/issues/1012)), and [`tauri-apps/global-hotkey` `0.10.0`](https://raw.githubusercontent.com/tauri-apps/global-hotkey/dev/src/platform_impl/macos/mod.rs).

### API Comparison

| Mechanism | Apple Silicon (`arm64`) & SDK Status (`macosx27.2`) | TCC Privacy Permission Required | Consumes / Swallows Keystroke? | App Sandbox Compatible? | Key Limitations |
| --- | --- | --- | --- | --- | --- |
| **Carbon `RegisterEventHotKey`** (`HIToolbox/CarbonEvents.h`) | **Supported.** Explicitly placed *after* `#endif /* !__LP64__ */` (line 15384) with `AVAILABLE_MAC_OS_X_VERSION_10_0_AND_LATER` and **no deprecation macro**. | **None.** Zero Accessibility or Input Monitoring prompts. | **Yes** (WindowServer intercepts only the registered combo and delivers `kEventHotKeyPressed` / `kEventHotKeyReleased`). | **Yes.** | No modifier-only combos (e.g., double-tap Cmd) or Fn/media keys; does not detect macOS system shortcut (`com.apple.symbolichotkeys`) or app-menu collisions; main-thread only; blocked during Secure Event Input. |
| **`CGEventTapCreate` — Active** (`kCGEventTapOptionDefault`, `CGEvent.h`) | Supported (`API_AVAILABLE(macos(10.4))`). | **Accessibility** (`AXIsProcessTrusted` / `kTCCServiceAccessibility`) for `kCGSessionEventTap`; **root** for `kCGHIDEventTap`. | **Yes** (callback returns `NULL` to swallow event). | Limited (Accessibility not permitted on Mac App Store; ad-hoc rebuilds break TCC identity per TN3127). | Receives **all** keystrokes globally (high privacy suspicion); OS disables tap on stall (`kCGEventTapDisabledByTimeout`); blocked during Secure Event Input. |
| **`CGEventTapCreate` — Passive** (`kCGEventTapOptionListenOnly`, `CGEvent.h`) | Supported (`API_AVAILABLE(macos(10.4))`). | **Input Monitoring** (`CGPreflightListenEventAccess` / `CGRequestListenEventAccess`, macOS 10.15+). | **No** (observe-only; frontmost app still receives the keystroke). | **Yes** (since macOS 10.15, per Apple DTS). | Cannot swallow keystroke; still triggers Input Monitoring TCC prompt and observes all keystrokes; ad-hoc rebuilds break TCC identity. |
| **`NSEvent.addGlobalMonitorForEventsMatchingMask:handler:`** (`AppKit/NSEvent.h`) | Supported (`API_AVAILABLE(macos(10.6))`). | **Accessibility** (`NSEvent.h` line 545: *"Key-related events may only be monitored if accessibility is enabled or if your application is trusted for accessibility access"*). | **No** (async copy only; cannot modify or block delivery). | No (requires Accessibility). | Cannot swallow keystroke; does not receive events when Caffeine itself is focused (must also install `addLocalMonitorForEventsMatchingMask:`). |

### Critical Technical Details for `RegisterEventHotKey`

1. **Why no TCC grant is needed**: Unlike `CGEventTap` and `NSEvent` global monitors (which tap the system-wide keystroke stream and resemble keyloggers), `RegisterEventHotKey` registers a single virtual-keycode + modifier tuple with WindowServer; the app never observes unrelated keystrokes. Chromium/Electron, VS Code, Slack, Raycast, `soffes/HotKey`, and `tauri-apps/global-hotkey` all rely on `RegisterEventHotKey` on macOS for this reason.
2. **Conflict detection**:
   - Pass **`kEventHotKeyExclusive`** (`1 << 0`, macOS 10.5+, `CarbonEvents.h` line 15424) so registration returns `eventHotKeyExistsErr` (`-9878`) if another Carbon registrant holds that combo. Without `kEventHotKeyExclusive`, registration succeeds silently even while an exclusive holder swallows all events.
   - `RegisterEventHotKey` **does not** error on macOS system shortcuts (e.g., `⌥⌘Space`) or frontmost app menu key equivalents — it returns `noErr` and silently overrides them. Shortcuts must therefore be user-configurable (with optional pre-check against `~/Library/Preferences/com.apple.symbolichotkeys.plist`).
3. **Keyboard layout handling**: `inHotKeyCode` is a hardware/virtual key code (`kVK_ANSI_*` in `HIToolbox/Events.h`). To display accurate glyphs on non-QWERTY layouts (AZERTY, QWERTZ, Dvorak), translate virtual key codes via `TISCopyCurrentKeyboardLayoutInputSource` + `UCKeyTranslate` (`HIToolbox/TextInputSources.h`).
4. **Secure Event Input**: When any app enables Secure Event Input (password fields, Terminal's *Secure Keyboard Entry*), macOS blocks global hotkey delivery (`IsSecureEventInputEnabled()` in `CarbonEventsCore.h`). This affects all non-root shortcut APIs equally.

### Rust Crate Evaluation: `global-hotkey` (`0.10.0`)

Verified from [`tauri-apps/global-hotkey` `Cargo.toml`](https://raw.githubusercontent.com/tauri-apps/global-hotkey/dev/Cargo.toml) and [`src/platform_impl/macos/mod.rs`](https://raw.githubusercontent.com/tauri-apps/global-hotkey/dev/src/platform_impl/macos/mod.rs):
- Already uses `objc2 0.6` and `objc2-app-kit 0.3` (no legacy `objc`/`cocoa` crates).
- Uses Carbon `InstallEventHandler` + `RegisterEventHotKey(..., kEventHotKeyExclusive, ...)` for standard keys -> **zero TCC permissions**.
- **Source-verified footgun**: Lines 812–907 implement a separate fallback path for **media keys** (`MediaPlayPause`, `MediaTrackNext`, `MediaTrackPrevious`, `MediaFastForward`, `MediaRewind`) using **`CGEventTapCreate(..., CGEventTapOptions::Default, CGEventType::SystemDefined, ...)`**, which requires TCC permissions and returns `Error::FailedToWatchMediaKeyEvent` when ungranted.
- **Recommendation**: Either use `global-hotkey 0.10.0` while disallowing media keys in the shortcut recorder, **or** write a ~100-line internal Carbon `HIToolbox` FFI module directly in Rust (linking `#[link(name = "Carbon", kind = "framework")]`) to avoid pulling `crossbeam-channel`, `keyboard-types`, `once_cell`, and `CGEventTap` dead code into a macOS-only binary.

---

## 4. Lightweight Local IPC (Menu-Bar App <-> Companion CLI <-> Privileged Helper)

Primary sources verified: local `MacOSX.sdk` `<sys/un.h>`, `<sys/ucred.h>`, `<unistd.h>`, `<launch.h>`, `<bsm/libbsm.h>`, `<mach/message.h>`, `<Security/SecCode.h>`, `man 4 unix`, `man 3 getpeereid`, `man 5 launchd.plist`, Apple XNU kernel source [`apple-oss-distributions/xnu` `bsd/kern/uipc_usrreq.c`](https://github.com/apple-oss-distributions/xnu/blob/main/bsd/kern/uipc_usrreq.c), and [`rust-lang/libc` `0.2.191`](https://crates.io/crates/libc) ([PR #3929](https://github.com/rust-lang/libc/pull/3929)).

### Transport & Event-Loop Integration (Tokio-Free)

Caffeine's IPC traffic is a low-frequency control plane (`caffeine on/off/status/hold/release`, agent hook notifications from **Watched Processes**, and narrow helper commands such as `pmset disablesleep` toggling). A full async runtime like `tokio` is unnecessary overhead:

| Approach | Idle CPU / RAM Overhead | Binary Size Impact | Ergonomics with AppKit Main Loop |
| --- | --- | --- | --- |
| **`std::os::unix::net` (`UnixListener`/`UnixStream`) on 1 dedicated OS thread** | Effectively **0% CPU** (blocked in kernel `accept(2)`), ~512 KB–1 MB virtual stack (~16–64 KB resident) | **~0 KB** (Rust stdlib) | Simple blocking request-response per connection (with short `read_timeout`/`write_timeout`); posts state updates to AppKit main thread via `dispatch2::DispatchQueue::main().exec_async(...)`. |
| **`dispatch2` (`DispatchSource` `DISPATCH_SOURCE_TYPE_READ`) on non-blocking `UnixListener`** | **0% CPU**, zero dedicated idle threads (shared GCD worker pool) | **~0 KB** (`dispatch2` already in `objc2` tree) | Native macOS `kevent`/GCD integration; cleanest if IPC and timers share one serial GCD queue. |
| **`tokio` (`rt` + `net`)** | Extra reactor thread(s), slab/epoll/kqueue runtime structures (~1–3 MB extra footprint) | **+500 KB to +1.5 MB** stripped | Overkill for single-digit concurrent local CLI calls. |

**Companion CLI (`caffeine`)**: Uses plain blocking `std::os::unix::net::UnixStream::connect()` with tight timeouts (e.g., 2s read/write timeout) — instant startup (<5 ms) and tiny binary.

### Peer Credential Verification on macOS / Darwin (Kernel-Verified)

Inspecting Apple's open-source XNU kernel (`bsd/kern/uipc_usrreq.c`) reveals a **major security distinction** between `LOCAL_PEERCRED` and `LOCAL_PEERPID` / `LOCAL_PEERTOKEN` that is widely misunderstood:

1. **`LOCAL_PEERCRED` (`SOL_LOCAL = 0`, `0x001`) and `getpeereid(3)` — Kernel-Guaranteed Connect-Time Truth**:
   - In `unp_connect()` (`uipc_usrreq.c`), XNU calls `cru2x(vfs_context_ucred(ctx), &unp3->unp_peercred)` **at `connect(2)` time** and copies the server's cached `unp2->unp_peercred` (captured at `listen(2)`) to the client.
   - `getsockopt(fd, SOL_LOCAL, LOCAL_PEERCRED, &xucred, &len)` returns `struct xucred` (`<sys/ucred.h>`: `cr_version`, `cr_uid`, `cr_ngroups`, `cr_groups[NGROUPS]` where `cr_gid == cr_groups[0]`). Always assert `xu.cr_version == XUCRED_VERSION` (`0`). `getpeereid(fd, &euid, &egid)` is the concise POSIX-style wrapper around the same mechanism.
   - **Guarantee**: Immutable snapshot captured at `connect(2)` / `listen(2)`. Remains valid even if the peer exits immediately after sending, and cannot be altered by fd passing. Works **bidirectionally**: the server verifies the client's UID/GID, and the client can verify the server's UID (`0` for the root helper, `geteuid()` for the menu-bar app).

2. **`LOCAL_PEERPID` (`0x002`) and `LOCAL_PEERTOKEN` (`0x006`) — Lazily Resolved from `peerso->last_pid` (NOT Connect-Stamped!)**:
   - Direct quote from XNU `uipc_ctloutput()` (`bsd/kern/uipc_usrreq.c`):
     - `LOCAL_PEERPID` reads `peerpid = peerso->last_pid` at `getsockopt()` time.
     - `LOCAL_PEERTOKEN` reads `peerpid = peerso->last_pid`, calls `p = proc_find(peerpid)`, then `task_info(proc_task(p), TASK_AUDIT_TOKEN, &peertoken, &count)`.
   - **Two concrete consequences**:
     1. **Short-lived CLI exit (`EINVAL`)**: If `caffeine on` writes a request and exits before the server calls `getsockopt(LOCAL_PEERTOKEN)`, `proc_find(last_pid)` returns `PROC_NULL` -> `EINVAL` (or could hit a recycled PID). **Mitigation**: Always use a synchronous request-response protocol where the client waits for the server's reply before exiting, AND verify `audit_token_to_euid(token) == xucred.cr_uid` (`<bsm/libbsm.h>`).
     2. **Not equivalent to XPC's kernel-stamped Mach `audit_token_t`**: Because `peerso->last_pid` updates whenever any process performs a socket syscall on the peer fd, a same-UID attacker that hands an already-connected socket to a signed process can shift `last_pid`. Passing `LOCAL_PEERTOKEN` to `SecCodeCopyGuestWithAttributes(NULL, { kSecGuestAttributeAudit: token }, ...)` (`<Security/SecCode.h>`) is still far better than using `LOCAL_PEERPID` directly (avoids userland PID-reuse races), **but** it does not provide XPC's per-message kernel-stamped code-identity guarantee against malicious same-UID processes.

3. **Security boundary takeaway for Caffeine**:
   - **Menu-bar app <-> `caffeine` CLI (same UID)**: Both run as the logged-in user; `0700` directory + `0600` socket + `LOCAL_PEERCRED` (`cr_uid == geteuid()`) is exact, fast, and kernel-guaranteed. (Also note: for unsigned or ad-hoc signed local builds, code-signing requirements have no stable DR across rebuilds anyway per TN3127.)
   - **Privileged root helper <-> app/CLI (cross-UID, feeding into #6)**:
     - Over `AF_UNIX`, `LOCAL_PEERCRED` strictly proves the caller's UID and group membership (e.g., `cr_uid == active_console_uid` or `admin` group GID 80 or `root`), paired with a narrow, fixed allowlist of operations in the helper (no arbitrary shell/`pmset` arguments!).
     - If #6 requires enforcing that **only** a specific signed `Caffeine.app` / `caffeine` binary (and no other process running as the same user) may invoke the root helper, that requires **both** a Developer ID certificate (stable DR) **and** Mach/XPC (`xpc_connection_set_peer_code_signing_requirement` / `NSXPCConnection.setCodeSigningRequirement`, backed by kernel-stamped Mach message trailer `audit_token_t`).
   - **Rust crate support**: `libc 0.2.191` exports `SOL_LOCAL`, `LOCAL_PEERCRED`, `LOCAL_PEERPID`, `LOCAL_PEERTOKEN` (added in [`rust-lang/libc#3929`](https://github.com/rust-lang/libc/pull/3929)), `xucred`, and `getpeereid`.

### Socket Path Conventions & the macOS 104-Byte `sun_path` Limit

In macOS `<sys/un.h>`:
```c
struct sockaddr_un {
    unsigned char sun_len;        /* sockaddr len including null */
    sa_family_t   sun_family;     /* AF_UNIX */
    char          sun_path[104];  /* path name (max 103 bytes + NUL) */
};
```
`sun_path` is **104 bytes** on macOS/Darwin (4 bytes shorter than Linux's 108 bytes). Long home paths or reverse-DNS directories can silently trigger `EINVAL` / `ENAMETOOLONG` on `bind(2)`/`connect(2)`.

| Candidate Path | Measured Length (2-char / 20-char username) | Pros | Cons / Pitfalls |
| --- | --- | --- | --- |
| **`~/Library/Caches/caffeine/ipc.sock`** (user app <-> CLI) | 41 bytes / 59 bytes (**44+ bytes headroom**) | Deterministic across shells, SSH, `launchd`, and agent hooks (e.g., Claude Code); excluded from Time Machine backups; inside user-owned `0700` dir (no `/tmp` symlink/TOCTOU risk); well under 103-byte limit. | Must create dir with `0700`, bind socket with `0600` (via `umask` or `fchmod` before `listen` — or `0700` parent dir already blocks other users), and verify stale socket via `connect()` -> `ECONNREFUSED` before unlinking. |
| `~/Library/Application Support/com.jbmanllr.caffeine/caffeine.sock` | 73 bytes / **91 bytes** (risky with long usernames or nested dirs) | Co-located with config files. | Dangerously close to the 103-byte `sun_path` ceiling if a reverse-DNS directory name is used (shortening dir to `caffeine/ipc.sock` brings it down to 54–72 bytes, which is safe). |
| `$TMPDIR/caffeine.sock` (`/var/folders/xx/.../T/...`) | 63+ bytes (`$TMPDIR` alone is ~49 bytes) | Auto-cleaned on reboot; per-user private dir. | **Unreliable for CLI/hook discovery**: `$TMPDIR` varies or is unset across `launchd`, cron, SSH, and sandboxed subshells; `confstr(_CS_DARWIN_USER_TEMP_DIR)` helps but differs inside App Sandbox. |
| `/tmp/caffeine-<uid>.sock` | 24 bytes | Very short, survives shell env differences. | Shared sticky directory — susceptible to pre-creation/symlink DoS unless wrapped in a verified `0700` owned subdirectory. |
| **`/var/run/caffeine-helper.sock`** (root helper <-> app/CLI) | 28 bytes (`/private/var/run/...` = 36 bytes) | Standard root-owned runtime directory (`/var -> private/var`, `drwxrwxr-x root:daemon`), cleared on reboot; works directly with `launchd.plist(5)` `Sockets` -> `SockPathName` + `SockPathMode` (decimal, e.g., `432` for `0660` or `438` for `0666`) + `launch_activate_socket(3)` (`<launch.h>`) for on-demand daemon launch. | Non-root GUI/CLI clients need write access to connect (`0660` owned `root:admin` or `0666` with mandatory `LOCAL_PEERCRED` check in helper). Note `launchd.plist(5)` explicitly warns property lists do not support octal for `SockPathMode` — convert to decimal! |

### Framing & Serialization

- **Recommended wire format: Newline-delimited JSON (NDJSON / JSON Lines)** over `SOCK_STREAM`:
  - Each request and response is a single compact UTF-8 JSON object terminated by `\n` (`0x0A`). Because RFC 8259 forbids raw unescaped newlines inside JSON strings, `\n` is an unambiguous frame delimiter over `SOCK_STREAM`.
  - **Mandatory safety guard**: Always bound reads with `BufRead` + `.take(MAX_FRAME_BYTES)` (e.g., 64 KiB) to prevent unbounded allocation / OOM DoS from a misbehaving peer, plus short socket read/write timeouts (e.g., 2s).
  - **Versioning**: Include a lightweight protocol version or tagged enum (`{"v":1,"cmd":"hold","reason":"claude-code","ttl_secs":300}\n` -> `{"v":1,"ok":true,"state":{...}}\n`) so CLI and app detect mismatches cleanly.
  - **Binary size & RAM**: `serde` + `serde_json` adds ~100–200 KB to a stripped Rust binary and ~0 KB idle RAM when idle. Because Caffeine already needs structured serialization for configuration, CLI `--json` output, and agent hook payloads (e.g., Claude Code hooks in #9), reusing `serde_json` avoids a second parser.
  - **Debuggability**: Operators and tests can inspect or drive IPC directly with `nc -U ~/Library/Caches/caffeine/ipc.sock`.
  - **Alternative for privileged helper TCB**: If #6 wants a zero-dependency privileged helper binary with minimal attack surface, the root helper can either use a tiny 4-line fixed-verb ASCII protocol (`ENABLE_CLAMSHELL\n`, `DISABLE_CLAMSHELL\n`, `STATUS\n`) or `serde_json` with `#[serde(deny_unknown_fields)]` over the exact same NDJSON framing.

---

## Primary Sources Cited

- **Apple macOS SDK (`macosx27.2`) local headers & interfaces**:
  - `ServiceManagement.framework/Headers/SMAppService.h`, `SMErrors.h`
  - `Carbon.framework/Frameworks/HIToolbox.framework/Headers/CarbonEvents.h` (lines 15384–15506), `CarbonEventsCore.h`, `TextInputSources.h`
  - `CoreGraphics.framework/Headers/CGEvent.h` (lines 250–305, 398–410)
  - `AppKit.framework/Headers/NSEvent.h` (lines 545–555), `NSPopover.h`, `NSStatusItem.h`, `NSStatusItemExpandedInterfaceSession.h`, `NSVisualEffectView.h`, `NSGlassEffectView.h`, `NSSwitch.h`, `NSDatePicker.h`, `NSTabViewController.h`, `NSRunningApplication.h`
  - `ApplicationServices.framework/Frameworks/HIServices.framework/Headers/AXUIElement.h`
  - `SwiftUI.framework/Versions/A/Modules/SwiftUI.swiftmodule/arm64e-apple-macos.swiftinterface`
  - `usr/include/sys/un.h`, `usr/include/sys/ucred.h`, `usr/include/unistd.h`, `usr/include/launch.h`, `usr/include/bsm/libbsm.h`, `usr/include/mach/message.h`, `Security.framework/Headers/SecCode.h`
- **macOS manual pages (`macOS 27.2`)**: `unix(4)`, `getpeereid(3)`, `launchd.plist(5)`.
- **Apple XNU kernel source**: [`apple-oss-distributions/xnu` — `bsd/kern/uipc_usrreq.c`](https://github.com/apple-oss-distributions/xnu/blob/main/bsd/kern/uipc_usrreq.c).
- **Apple Developer Documentation & Technical Notes**:
  - [SMAppService](https://developer.apple.com/documentation/servicemanagement/smappservice) & [Updating helper executables from earlier versions of macOS](https://developer.apple.com/documentation/servicemanagement/updating-helper-executables-from-earlier-versions-of-macos)
  - [TN3127: Inside Code Signing: Requirements](https://developer.apple.com/documentation/technotes/tn3127-inside-code-signing-requirements)
  - [TN2206: macOS Code Signing In Depth](https://developer.apple.com/library/archive/technotes/tn2206/_index.html)
  - [MenuBarExtra](https://developer.apple.com/documentation/swiftui/menubarextra) & [Building and customizing the menu bar with SwiftUI](https://developer.apple.com/documentation/swiftui/building-and-customizing-the-menu-bar-with-swiftui)
  - [Monitoring Events (Cocoa Event Handling Guide)](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/EventOverview/MonitoringEvents/MonitoringEvents.html)
  - Apple DTS (Quinn "The Eskimo!") on `CGEventTap` vs `NSEvent` vs `RegisterEventHotKey` (Apple Developer Forums threads 735223 & 707680, quoted in [`nikitabobko/AeroSpace#1012`](https://github.com/nikitabobko/AeroSpace/issues/1012)).
- **Rust crate repositories & crates.io**:
  - [`madsmtm/objc2`](https://github.com/madsmtm/objc2) (`objc2 0.6.5`, `objc2-app-kit 0.3.2`, `objc2-foundation 0.3.2`, `objc2-service-management 0.3.2`, `dispatch2 0.3.1`)
  - [`tauri-apps/tray-icon`](https://github.com/tauri-apps/tray-icon) (`0.28.0`, `src/platform_impl/macos/mod.rs`, `Cargo.toml`)
  - [`tauri-apps/muda`](https://github.com/tauri-apps/muda) (`0.21.2`/`0.22`, `src/lib.rs`, `src/platform_impl/macos/mod.rs`)
  - [`tauri-apps/global-hotkey`](https://github.com/tauri-apps/global-hotkey) (`0.10.0`, `src/platform_impl/macos/mod.rs`, `Cargo.toml`)
  - [`chinedufn/swift-bridge`](https://github.com/chinedufn/swift-bridge) (`0.1.59`)
  - [`mozilla/uniffi-rs`](https://github.com/mozilla/uniffi-rs) (`0.33.0`) & [`mozilla/cbindgen`](https://github.com/mozilla/cbindgen)
  - [`rust-lang/libc`](https://github.com/rust-lang/libc) (`0.2.191`, [PR #3929](https://github.com/rust-lang/libc/pull/3929))
  - [`zzzgydi/auto-launch`](https://crates.io/crates/auto-launch) (`0.6.0`)
- **Empirical macOS field reports (distinguished from official Apple specs)**:
  - [Dully Labs (2026): Launch at login for ad-hoc-signed macOS apps](https://dullylabs.com/notes/launch-at-login-ad-hoc-signed-macos-apps/) (VM reboot matrix on macOS 26.6.2)
  - [`farukkamcici/mectrics` `docs/architecture.md`](https://github.com/farukkamcici/mectrics/blob/main/docs/architecture.md), [`japananh/aimonitor` commit `79e4398`](https://github.com/japananh/aimonitor/commit/79e4398b89bb135e3d0dbdd833c50654081e84a2), [Woojin Ahn (2026)](https://dev.to/woojinahn/a-13mb-cursor-monitor-appkit-undocumented-apis-zero-dependencies-1k72), and [Simone Ruggiero (2026)](https://medium.com/@simonsruggi/i-built-a-ram-monitor-for-the-mac-menu-bar-the-hard-part-was-making-it-not-use-ram-35f1cc966647) (`phys_footprint` comparisons and `NSHostingView` hidden-view leak).
