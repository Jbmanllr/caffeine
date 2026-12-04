# Shared Paths and Counted-Work Cost Contracts

Caffeine's core product requirement is an ultra-lightweight, zero-idle-polling native macOS utility (`8–15 MB` idle app `phys_footprint`, `~1–2 MB` helper `phys_footprint`, `< 5 ms` warm-cache CLI startup). Multiple independent features feed work into two shared event loops and one cost-critical process scanner; without an explicit owner module and a deterministic counted-work cost contract on each path, individually correct feature slices can silently accumulate repeated `config.json` reads, stray polling timers, redundant `pmset` executions, or per-PID `KERN_PROCARGS2` sysctls.

We designate one owner module per shared path, declare its cost contract as part of that module's interface, and enforce every contract count through deterministic counter tests tracked in the **Quality register** of [TESTING.md](../../TESTING.md).

## Shared-Path Inventory

| Path | Unit | Owner module | Cost contract (counted work per unit) | Register rows |
| --- | --- | --- | --- | --- |
| App Policy-Actor Event / IPC Loop | one `PolicyEvent` or `ipc.sock` request | `caffeine-app` policy-actor module | `0` `config.json` reads per event; `0` `config.json` `F_FULLFSYNC` writes on non-config events (`<= 1` on config mutation); `0` armed `EVFILT_TIMER`s and `0` active-only power-source subscriptions when `Enforcement::Off`; `0` `fsync`s per log line; `0` `config.json` reads and `0` log files opened during `caffeine hook claude` | `app_config_reads_per_event`, `app_config_syncs_per_non_config_event`, `app_idle_timers_when_off`, `log_fsyncs_per_line`, `hook_config_reads_per_call`, `hook_log_files_per_call` |
| Privileged Helper `kqueue` Request Loop | one `helper.sock` request (or unleased idle state) | `caffeine-helper` `kqueue` server module | `0` armed timers when unleased and no non-lease client fd is open; `0` log writes on `Status` or healthy `RenewLease`; `0` `fsync`s per log line; `<= 1` `state.json` `F_FULLFSYNC` write on `AcquireLease` (`0` on `Status` and `RenewLease`); `0` redundant `/usr/bin/pmset` `execve` calls on drift when plist `SleepDisabled` is already `false` | `helper_idle_timers_when_unleased`, `helper_log_writes_on_status_or_healthy_renew`, `log_fsyncs_per_line`, `helper_journal_syncs_per_acquire`, `helper_journal_syncs_per_status_or_renew`, `helper_pmset_execs_on_already_false_drift` |
| Watched Process 5 s Scan Tick | one scan tick (and per PID inspected) | `caffeine-app` `ProcessScanner` module | `0` armed scan timers and `0` scans when `watched_processes_enabled == false` or rule list is empty; `<= 1` `proc_listpids` call per scan tick; `0` `KERN_PROCARGS2` sysctl calls on PIDs whose `pbi_name` does not match an enabled rule | `scanner_idle_timers_when_disabled_or_empty`, `scanner_listpids_per_tick`, `scanner_procargs2_on_non_matching_pid` |

## App Policy-Actor Event / IPC Loop

- **Plug-in rule:** Every feature that triggers or observes wake state (AppKit UI commands, `caffeine` CLI/hook IPC, hardware/power/clamshell callbacks, `ProcessScanner` transitions, `HeadlessEffects` completion) sends a `PolicyEvent` across the policy-actor interface through its single `kqueue` seam. No feature opens `config.json`, creates a second polling timer, opens a second `helper.sock` lease connection, or mutates wake state outside the policy-actor module.
- **Built once (app-session scope):** Parsed in-memory `Config` (loaded at startup and updated in place on config mutation), `app.lock`, `ipc.sock` listener, rotating logger handle, and the `HelperClient` adapter.
- **Switching off removes cost:** When `Enforcement::Off`, the deadline registry is empty, `EVFILT_TIMER` is disarmed, active-only `kIOPSNotifyAnyPowerSource` callbacks are unsubscribed, and `app.log` writes `0` lines/hr. Register rows verify both active and `Off` outcomes.

## Privileged Helper `kqueue` Request Loop

- **Plug-in rule:** Every privileged power operation enters through the 5-command allowlisted Unix-socket interface (`AcquireLease`, `RenewLease`, `ReleaseLease`, `Status`, `ForceResetSleepDisabled`) owned by `caffeine-helper`'s `kqueue` server module. No second privileged entry point or background polling thread is permitted.
- **Built once (daemon-run scope):** `helper.sock` listener, `kqueue` fd, IOKit/`HardwareProbe` adapter, `PowerControl` adapter, `JournalDir` adapter, and rotating logger handle.
- **Switching off removes cost:** When no **Wake Lease** is active and no non-lease client fd is open, both the 90 s heartbeat `EVFILT_TIMER` and the 5 s non-lease idle read timeout are disarmed (`0` idle wakeups).

## Watched Process 5 s Scan Tick

*(Owner-named for cost reasons: single feature, but bounded per-PID syscall cost is critical for idle CPU and battery life.)*

- **Plug-in rule:** Watched-process matching runs exclusively inside `caffeine-app`'s `ProcessScanner` module, scheduled via the policy actor's named-deadline registry on one active-only `5 s` cadence, emitting `ClaimSet` transitions into the policy-actor interface. No other module scans the OS process table.
- **Built once (config-revision scope):** Normalized enabled rule table (pre-trimmed `process_name` / `command_contains` matchers).
- **Switching off removes cost:** When `watched_processes_enabled == false` or zero enabled rules exist, the `5 s` scan deadline is disarmed (`0` timers armed, `0` `proc_listpids` calls, `0` `KERN_PROCARGS2` sysctls).

## Considered Options

- **Rely solely on ad-hoc per-ticket assertions without a paths ADR or Quality register (rejected):** Individual feature tickets can pass their own unit tests while silently adding a per-event config read, an extra timer, or a suppressed Clippy lint across parallel implementation waves.
- **Gate merges on wall-clock latency or resident memory (`phys_footprint`) (rejected):** Wall time and RSS fluctuate across machines and thermal states, causing flaky gates. Deterministic counted work gates merges; memory and latency stay reported targets in [TESTING.md](../../TESTING.md).

## Consequences

- Every count named in the inventory above has a corresponding row in [TESTING.md](../../TESTING.md)'s **Quality register**, enforced via ordinary `cargo test` fake-adapter counter tests (sending at least 3 units through the path) as each owner module lands.
- Raising a contract cap, moving an owner module, or adding a second entry point for a path's unit requires an owner decision and an amendment to this ADR. Count adjustments within the contract cap update [TESTING.md](../../TESTING.md) with a `Quality-change:` commit trailer per the register rules.
- Wall-time (`< 5 ms` warm-cache CLI startup) and memory (`8–15 MB` app, `~1–2 MB` helper) remain reported targets with hardware setup notes in [TESTING.md](../../TESTING.md), never counted-work merge gates.
