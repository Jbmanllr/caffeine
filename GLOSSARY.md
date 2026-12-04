# Caffeine

Ultra-lightweight native Rust macOS menu-bar utility that keeps a MacBook awake with the lid closed so background coding and AI agents keep running safely and efficiently.

## Language

**System Sleep**:
macOS putting the Mac hardware to sleep, including clamshell sleep triggered when the laptop lid closes.
_Avoid_: App sleep, standby

**Watched Process**:
A process the user has picked, such as a build tool, whose presence alone counts as a **Wake Claim**.
_Avoid_: Whitelisted app, active program

**Privileged Helper**:
The separately installed, administrator-approved part of Caffeine that alone can prevent **System Sleep**, and that restores normal **System Sleep** on its own if the app quits, crashes, or stops responding, or the Mac reaches an unsafe battery or temperature level.
_Avoid_: root daemon, sudo wrapper, background service, agent

**Wake Lease**:
Permission the app holds from the **Privileged Helper** to keep the Mac out of **System Sleep**. It lasts only while the app keeps renewing it. When it is released, lapses, or is revoked for safety, normal **System Sleep** returns and a lid-closed Mac goes to sleep. At most one exists at a time.
_Avoid_: lock, sleep toggle, wake assertion, session

**Wake Claim**:
A reason to keep the Mac out of **System Sleep**: the user's manual switch or timer, an active **Watched Process**, or a **Hold**.
_Avoid_: wake source, trigger, session

**Hold**:
A **Wake Claim** taken through the CLI, lasting until its command exits, it is released, or its time runs out.
_Avoid_: lease, lock

**Paused**:
The state after the user turns Caffeine off while automatic **Wake Claims** remain, in which those claims are ignored until the user turns it back on or the Mac next wakes from **System Sleep**.
_Avoid_: suppressed, snoozed

**Headless**:
Awake with the lid closed and no external display, when the Mac is presumed out of sight, such as in a bag.
_Avoid_: clamshell mode, lid-closed wake

**Docked**:
Awake with the lid closed and an external display attached, on any power source.
_Avoid_: closed-display mode, desktop mode

**Profile**:
A named set of wake, safety, and lid-closed Settings, exactly one of which is active at a time. It holds no runtime state, so switching it never starts or ends a **Wake Claim**.
_Avoid_: preset, mode, scheme

**Open-Lid Only**:
Keeping the Mac awake only while the lid is open, because no **Wake Lease** is held; closing the lid still causes **System Sleep**.
_Avoid_: degraded mode, assertion-only, partial wake

**Safety Trip**:
A normal protective halt to wakefulness triggered when the Mac reaches a battery or temperature limit, ending any **Wake Lease** until conditions recover. It is expected protection rather than an **Alarm** or a **Lease Fault**.
_Avoid_: safety alarm, thermal error, battery fault

**Lease Fault**:
A broken **Wake Lease** condition—such as external tampering, renewal lapse, failed restoration, or blocked acquisition—that stops Caffeine from taking a new **Wake Lease** until the user explicitly intervenes. Unlike a transient **Privileged Helper** restart, it never clears on its own and never comes from a **Safety Trip**.
_Avoid_: helper disconnect, transient helper outage, safety cutoff

**Alarm**:
The urgent alert state shown whenever **System Sleep** remains blocked without a healthy Caffeine-owned **Wake Lease**, or whenever a **Lease Fault** is active. It signals unsafe or broken wake ownership requiring user attention, never a normal **Safety Trip**.
_Avoid_: safety alert, red warning, error icon
