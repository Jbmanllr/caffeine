# Caffeine

Native Rust macOS 27 (Apple Silicon) menu-bar utility, CLI, and Privileged Helper that prevents System Sleep with the lid closed.

## Release status

`pre-release`

## Orientation

- Before exploring, designing, or editing, read [GLOSSARY.md](GLOSSARY.md) and relevant ADRs in [docs/adr/](docs/adr/) (single-context layout; [docs/agents/domain.md](docs/agents/domain.md)).

## Boundaries

- **Platform and stack:** Pure Rust for Apple Silicon (`aarch64`, `MACOSX_DEPLOYMENT_TARGET=27.0`) with exact-pinned `objc2`/`objc2-app-kit` ([ADR 0004](docs/adr/0004-pure-rust-appkit-ui-stack.md)); no Swift, SwiftUI, WebView, Tokio, SQLite, or `tray-icon`/`muda`.
- **Root trust line:** Install the Privileged Helper via Apple system binaries only — never execute a bundle binary as root; only the Privileged Helper writes `disablesleep`, through its 5-command allowlist and durable journal ([ADR 0001](docs/adr/0001-privileged-helper-and-trust-model.md), [ADR 0002](docs/adr/0002-clamshell-failsafe-and-backstop-contract.md)).
- **Clamshell guard:** Pre-arm Wake Leases while open or Docked; refuse new acquisition when `lid == Closed && AppleClamshellCausesSleep == true` ([ADR 0003](docs/adr/0003-pre-armed-wake-lease-and-clamshell-guard.md)).
- **Scope:** App Suspension is deferred to v1.1 ([ADR 0005](docs/adr/0005-app-suspension-quits-and-relaunches.md)); detect coding-agent work via hooks and CLI Holds, not process/CPU heuristics ([ADR 0006](docs/adr/0006-explicit-agent-holds-over-process-heuristics.md)).

## Quality and design

- The quality bar lives in the Quality register of [TESTING.md](TESTING.md); the project has no `CONSTRAINTS.md`. Read [ADR 0007](docs/adr/0007-shared-paths-and-cost-contracts.md) and the register before writing code on a shared path. Change a limit only by the register's rules: tighten it in the same pull request, loosen it with the owner.
- Use [codebase-design](/Users/jb/.agents/skills/codebase-design/SKILL.md) vocabulary (`module`, `interface`, `seam`, `adapter`, `deep`/`shallow`) in code, specs, and reviews.

## Rust

- When writing, reviewing, or debugging Rust ownership, lifetimes, traits, generics, error propagation, or Edition 2024 semantics, read and follow [rust-stable](/Users/jb/.agents/skills/rust-stable/SKILL.md).
- Before writing or auditing `unsafe` Rust, raw pointers, memory layout, or C/ObjC FFI boundaries and callbacks, read and follow [rust-unsafe-ffi](/Users/jb/.agents/skills/rust-unsafe-ffi/SKILL.md).
- When designing Rust integration tests, daemon/IPC process tests, or `cargo test` isolation strategies (within the repo's TDD seams), read and follow [rust-testing](/Users/jb/.agents/skills/rust-testing/SKILL.md).

## Agent skills

### Issue tracker

When reading, creating, updating, or wayfinding GitHub issues/specs (`Jbmanllr/caffeine`) via `gh`, follow [docs/agents/issue-tracker.md](docs/agents/issue-tracker.md).

### Triage labels

When triaging issues, use the default five-role vocabulary (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`); see [docs/agents/triage-labels.md](docs/agents/triage-labels.md).
