# Testing & Quality Standard

Canonical testing contract and **Quality register** for Caffeine (`Jbmanllr/caffeine`).

## Verification Tiers

- **Implementer quick gate (`implement` / `tdd` — `<= 60 s`):** Run `cargo fmt --all --check`, `cargo check` / `cargo clippy -- -D warnings`, and unit/fake-adapter tests on the touched workspace crate(s), plus any **Quality register** rows with `Runs at: implementer done` for the shared paths touched by the change.
- **Merge / ready gate (once per PR to `main`):** Run full workspace `cargo fmt --all --check`, `cargo clippy --workspace --all-targets -- -D warnings`, `cargo test --workspace --all-targets`, all **Quality register** `Enforced` rows (`floor-guard`, `register-check`, `gitleaks`, `cargo audit`, and all shared-path counter tests), and verify `Measured` ratchets did not regress.
- **Hardware / release sign-off (`#[ignore]` or manual scripts on Apple Silicon macOS 27):** Live kernel clamshell, `launchd`, DisplayServices/CoreAudio, Claude Code hooks, AppKit `footprint`, and end-to-end fail-safe checks (never required in unit CI).

## Design & Test Vocabulary

Use [codebase-design](/Users/jb/.agents/skills/codebase-design/SKILL.md) vocabulary consistently in code comments, tests, specs, and reviews:

- **`module`**, **`interface`** (signatures plus invariants, error modes, ordering, and cost contract), **`seam`** (`internal` vs `external`), **`adapter`** (`fake adapter` / `no-op adapter` at a seam), **`depth`** (`deep` / `shallow`), **`leverage`**, **`locality`**.
- **Avoid:** `service` or `component` for `module`; `boundary` for `seam`; `fake-seam` (use `fake adapter`); calling pre-wired seam adapters `stubs`.
- Test behavior through public module interfaces and seams using fake adapters rather than mocking syscalls or asserting internal private state.

## Quality register

Source of truth for Caffeine's quality bar and shared-path cost limits ([ADR 0007](docs/adr/0007-shared-paths-and-cost-contracts.md)). This repository has no `CONSTRAINTS.md`.

### Floor

Always enforced on the diff; a breach is a hard violation in `code-review`.

- **No new suppression comment:** no new `#[allow(...)]`, `#[cfg_attr(..., allow(...))]`, or `gitleaks:allow`, except the prescribed form listed here (never expires):
  - `#[expect(clippy::<lint>, reason = "...")]` (Rust 1.81+ — fails CI automatically if the lint stops firing)
- **No unimplemented stub:** no `todo!()`, `unimplemented!()`, empty error-swallowing arm (`Err(_) => {}` without explicit handled rationale), or bare `TODO` standing in for the work
- **No skipped or deleted test without a `Quality-change` trailer:** no new `#[ignore]` (except hardware/benchmark tests referencing a hardware ticket) and no deleted test or stripped assertion without a `Quality-change` trailer; a test replaced at a deepened module's interface names its replacement
- **No secret in source**
- **No register row weakened outside the rules below**
- **No edit to the gate's own files** (`TESTING.md` Quality register, `scripts/floor-guard.mjs`, `scripts/register-check.mjs`, or enforced path-counter tests) without a `Quality-change` trailer

### Recorded changes

A change the Floor would flag but the rules allow carries a commit trailer:

```text
Quality-change: <file or row>: <reason>
```

Examples: removing a test while naming its replacement at a deepened module's interface, raising a row up to its [ADR 0007](docs/adr/0007-shared-paths-and-cost-contracts.md) contract cap in the PR whose spec adds that work, or updating the gate scripts themselves. `scripts/floor-guard.mjs` accepts a flagged change named by a trailer, and `code-review` verifies each trailer against the spec and [ADR 0007](docs/adr/0007-shared-paths-and-cost-contracts.md).

### Enforced

Limits with runnable commands that fail the check today. (Additional workspace, gate-script, and shared-path counter rows promote from **Measured** into this table as their owner tickets land: `#19`, `#21`, `#24`, `#25`, `#28`, `#31`.)

| Dimension | Rule | Checked by | Runs at |
| --- | --- | --- | --- |
| Secrets | 0 findings | `gitleaks dir . --redact --no-banner` | implementer done |

### Measured, not yet enforced

Ratchets and planned [ADR 0007](docs/adr/0007-shared-paths-and-cost-contracts.md) counted-work rows initialized at their ADR contract caps before code exists (per register rules: zero tolerance on counted work; `0.5%` tolerance on coverage). Each owner ticket promotes its row(s) into **Enforced** by adding a deterministic `cargo test` command sending `>= 3` units through the path and proving the counter fails when `+1` extra unit of counted work is seeded.

| Metric | Today | Direction | Owner ticket |
| --- | --- | --- | --- |
| Format (`cargo fmt --all --check`) | 0 diffs | must not grow | `#19` |
| Types & Lint (`cargo clippy --workspace --all-targets -- -D warnings`) | 0 warnings | must not grow | `#19` |
| Dependency security (`cargo audit`) | 0 high/critical | must not grow | `#19` |
| Floor guard (`node scripts/floor-guard.mjs`) | 0 violations | must not grow | `#19` |
| Register check (`node scripts/register-check.mjs`) | 0 mismatches | must not grow | `#19` |
| `log_fsyncs_per_line` | `<= 0` | must not grow | `#19` |
| `helper_idle_timers_when_unleased` | `<= 0` | must not grow | `#21` |
| `helper_journal_syncs_per_acquire` | `<= 1` | must not grow | `#21` |
| `helper_journal_syncs_per_status_or_renew` | `<= 0` | must not grow | `#21` |
| `helper_log_writes_on_status_or_healthy_renew` | `<= 0` | must not grow | `#24` |
| `helper_pmset_execs_on_already_false_drift` | `<= 0` | must not grow | `#24` |
| `app_config_reads_per_event` | `<= 0` | must not grow | `#25` |
| `app_config_syncs_per_non_config_event` | `<= 0` | must not grow | `#25` |
| `app_idle_timers_when_off` | `<= 0` | must not grow | `#25` |
| `hook_config_reads_per_call` | `<= 0` | must not grow | `#28` |
| `hook_log_files_per_call` | `<= 0` | must not grow | `#28` |
| `scanner_idle_timers_when_disabled_or_empty` | `<= 0` | must not grow | `#31` |
| `scanner_listpids_per_tick` | `<= 1` | must not grow | `#31` |
| `scanner_procargs2_on_non_matching_pid` | `<= 0` | must not grow | `#31` |
| Project line coverage (`cargo llvm-cov --workspace --summary-only`) | TBD (measure baseline in `#19`) | must not fall | `#19` |

### Exceptions

| ID | Rule | Path | Reason | Owner | Expires |
| --- | --- | --- | --- | --- | --- |

### Rules

- **Runs at:** `implementer done` (`<= 60 s`) or `merge gate`.
- **Every enforced row has a number and a runnable command.** Dimensions without a command stay in **Measured** until their owner ticket lands the command.
- **Counters only in Enforced:** counted work has `0` tolerance (`+1` count per unit is a regression). Wall time and resident memory stay in **Targets** below.
- **Tightening is silent; loosening is loud:** lowering a cap, adding a row, or promoting a row from **Measured** to **Enforced** needs no approval and happens in the same PR. Raising a limit above [ADR 0007](docs/adr/0007-shared-paths-and-cost-contracts.md), removing/demoting a row, narrowing a command's input, or adding an exception requires owner approval (and an ADR 0007 amendment if raising a contract cap) and never rides inside the failing feature PR.
- **Exceptions expire:** every exception has an owner and an expiry date (`90 days` default); `scripts/register-check.mjs` fails automatically on expiry.
- **Counters prove they can fail:** every project-written counter test seeds `+1` extra unit of counted work in a self-test and asserts that the counter fails.
- **Single source of numbers:** `scripts/register-check.mjs` reads this register and [ADR 0007](docs/adr/0007-shared-paths-and-cost-contracts.md) directly so caps cannot drift apart.

## Targets (Reported, Not Counted-Work Merge Gates)

Measured on Apple Silicon macOS 27 and reported with machine/setup notes; never gated as deterministic counters.

| Target | Budget | Where verified |
| --- | --- | --- |
| `caffeine-app` idle `phys_footprint` | `8–15 MB` | `#23`, `#39` (`footprint` / `ri_phys_footprint`) |
| `caffeine-helper` idle `phys_footprint` | `~1–2 MB` | `#21`, `#39` (`footprint` / `ri_phys_footprint`) |
| `caffeine` CLI warm-cache release startup | `< 5 ms` median (20–50 runs, unloaded) | `#28`, `#39` |
| `caffeine-app` & `caffeine-helper` idle wakeups | `0` (`ri_pkg_idle_wkups`) | `#39` |
