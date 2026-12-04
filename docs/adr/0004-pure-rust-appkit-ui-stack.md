# Pure Rust AppKit UI, torn down when closed

Caffeine's whole UI (status item, popover, Settings window) is written in Rust against AppKit through `objc2` and `objc2-app-kit`, with no Swift, SwiftUI, WebView, or cross-platform tray crate, and the popover and Settings window are built on open and released on close. We chose this to target an idle `phys_footprint` of 8–15 MB from a single Cargo build, accepting about three times the UI code of SwiftUI.

## Considered Options

- **Rust static library + Swift/SwiftUI shell (rejected, kept as contingency):** 25–56 MB idle in field reports, a second toolchain plus FFI codegen, and an offscreen `NSHostingView` leak. Revisit only if prototyping shows Settings is unmaintainable in imperative AppKit.
- **`tray-icon` + `muda` (rejected):** `NSMenu` only; the popover and Settings would still be written in `objc2-app-kit`.
- **Keeping the popover and Settings window allocated (rejected):** AppKit retains 10–25 MB of window surfaces after first open.

## Consequences

- Requires macOS 27: the popover opens and closes only through `NSStatusItemExpandedInterfaceDelegate` / `NSStatusItemExpandedInterfaceSession`, and the popover's duration selector uses `NSSegmentedControlRole` (`ValueSelection = 2`); both are hand-declared until `objc2-app-kit` ships macOS 27 bindings.
- Teardown runs one main-queue turn after the close callback, and no `RefCell` borrow is held across an AppKit call.
- `objc2` crate versions are pinned exactly.
