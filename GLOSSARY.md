# Caffeine

Ultra-lightweight native Rust macOS menu-bar utility that keeps a MacBook awake with the lid closed so background coding and AI agents keep running safely and efficiently.

## Language

**System Sleep**:
macOS putting the Mac hardware to sleep, including clamshell sleep triggered when the laptop lid closes.
_Avoid_: App sleep, standby

**App Suspension**:
Quitting **Suspended Apps** while the Mac is **Headless** and optionally reopening them afterwards, so their CPU, memory, and battery use goes to **Watched Processes**. An app that declines to quit keeps running.
_Avoid_: App freezing, pausing apps, force quit

**Watched Process**:
A process the user has picked, such as a build tool, whose presence alone counts as a **Wake Claim**.
_Avoid_: Whitelisted app, active program

**Suspended App**:
An application the user has chosen for **App Suspension**.
_Avoid_: Blocked app, sleeping program, killed app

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

**Wake Session**:
One continuous period in which Caffeine keeps the Mac out of **System Sleep**, from the moment a **Wake Claim** first takes effect until Caffeine next turns off. It can span several **Wake Claims** and **Wake Leases**.
_Avoid_: wake run, uptime, history entry

**Open-Lid Only**:
Keeping the Mac awake only while the lid is open, because no **Wake Lease** is held; closing the lid still causes **System Sleep**.
_Avoid_: degraded mode, assertion-only, partial wake
