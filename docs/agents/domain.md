# Domain Docs

How the engineering skills consume this repo's domain documentation (single-context layout).

## Before exploring, read these

- [GLOSSARY.md](../../GLOSSARY.md) at the repo root.
- [docs/adr/](../adr/): read the ADRs that touch the area you are about to work in.
- [ADR 0007 (shared paths and cost contracts)](../adr/0007-shared-paths-and-cost-contracts.md) and the **Quality register** in [TESTING.md](../../TESTING.md): read before work that runs on a shared path.

## Use the glossary's vocabulary

When naming a domain concept (in an issue title, refactor proposal, hypothesis, code symbol, or test name), use the term as defined in [GLOSSARY.md](../../GLOSSARY.md) instead of any listed `_Avoid_` synonym.

If a concept you need is not in the glossary yet, either you are inventing language the project does not use (reconsider) or there is a real gap (note it for `/domain-modeling`).

## Flag ADR conflicts

If your output contradicts an existing ADR, surface it explicitly rather than silently overriding:

> _Contradicts ADR-0004 (pure Rust AppKit UI), but worth reopening because…_
