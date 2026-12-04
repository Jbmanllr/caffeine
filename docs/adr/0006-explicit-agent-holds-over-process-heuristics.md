# Explicit Agent Holds Over Process and CPU Heuristics

Interactive AI coding agents sit near 0% CPU both while idle at the input prompt and while waiting on streaming LLM responses over the network, and symlinked versioned agent binaries do not expose a stable process name to the kernel. Caffeine therefore treats explicit agent lifecycle hooks and CLI **Holds** as the primary signal for coding agents, and restricts **Watched Processes** to optional, existence-only matching for finite batch tools (such as compilers or builds) whose presence alone means active work — never inferring agent activity from process presence, CPU usage, or child-process trees.

## Considered Options

- **Process-presence watching for interactive coding agents (rejected):** Keeping the Mac awake whenever an interactive `claude` process exists prevents **System Sleep** indefinitely whenever a user leaves an idle agent terminal tab open.
- **CPU-usage or child-process-tree polling heuristics (rejected):** Sampling CPU activity requires continuous polling, breaks on network-bound LLM thinking/streaming periods that sit near 0% CPU, and adds fragile process-tree complexity that explicit hooks and wrapped CLI **Holds** avoid cleanly.
- **Automated editing of third-party agent config files in v1 (rejected):** Rewriting `~/.claude/settings.json` risks clobbering dotfiles symlinks, re-sorting keys, racing with the agent's own config writes, and embedding machine-specific paths in shared repositories. Printing a guarded snippet cleanly covers v1 while leaving a native agent plugin as the v2 path.

## Consequences

- **One-time user hook setup for interactive agents:** Users who want automatic lid-closed wakefulness for Claude Code paste a single printed hook snippet into their user settings (or wrap commands with `caffeine hold -- <cmd>` for any other agent).
- **Strict batch-only guidance for Watched Processes:** Interactive coding agents and long-lived background daemons (`docker`, `ollama serve`, dev servers) must not be shipped as default **Watched Processes**; the UI must warn users that watching persistent daemons keeps the Mac awake permanently.
- **Bounded failure modes without polling:** Detached CLI **Holds** and hook claims always carry finite continuous-time expiry backed by `kqueue` process-exit watches on the originating agent process when resolvable, so crashes or user interrupts cannot leak permanent wakefulness.
