<img src="https://raw.githubusercontent.com/oh-my-omp/.github/main/profile/logo.png" alt="oh-my-omp logo" width="96" align="right">

# oh-my-omp

English | [简体中文](https://github.com/oh-my-omp/.github/blob/main/profile/README.zh-CN.md)

Plugins, extensions and a governed configuration for [Oh My Pi](https://github.com/can1357/oh-my-pi) (`omp`), the terminal coding-agent harness. Each plugin repository is installable on its own; [omp-config](https://github.com/oh-my-omp/omp-config) wires the default plugin set together with prompt layers, execution guards, sideband judges and user-intent reconciliation into one governed runtime.

## Install

To install omomp as a whole, clone [omp-config](https://github.com/oh-my-omp/omp-config), start `omp` at the repository root and run `/onboard-omp` (see [Maintenance Workflows](https://github.com/oh-my-omp/omp-config/blob/main/docs/operations.md#maintenance-workflows)). The agent examines your existing rules and skills, explains what omomp replaces or adds in your language, and applies the configuration and declared plugins only after you ask it to. For a direct install without the walkthrough, run `/update-omp`.

To install an individual plugin, use its published `#release` channel (updated daily from `main`):

```sh
omp plugin install https://github.com/oh-my-omp/omp-todo-ng#release
```

Each plugin README lists its prerequisites and configuration.

**Strongly recommended: run omp inside Tern.** Several plugins ship native Tern integrations — the Todo HUD and `/todo-ng` editor, rich `ask` decision forms with side-channel `Add rule` promotion, the interactive terminal Console and optional side-by-side terminal panel, one-click Fork buttons on proposed follow-ups, and collapsible translated thinking blocks — so the full experience comes with Tern's GUI.

## Repositories

### Configuration and default plugins

Installed together when applying [omp-config](https://github.com/oh-my-omp/omp-config) (`install-plugins.sh`):

| Repository | What it adds to omp |
|---|---|
| [omp-config](https://github.com/oh-my-omp/omp-config) | Versioned configuration: machine settings (`agent/config.yml`), prompt layers, conditional prompt/rule and tool-topic extensions (`tool-topics`, `system-prompt-replace`, `append-system-model`, `repo-rules`, `model-compaction`, `ast-top-level`), deletion and execution guards (`delete-guard` + `delete`, `tool-policy-nag`, `wait-guard`, `child-memory-warning`), sideband judges and intent tracking (`turn-judge`, `watchdog-agent`, `lang-nag`, `user-intent`), worktree/restart tools (`wt`, `wt_remove`, `harness_restart`), `omomp-lang`, `omomp-changelog`, and three-way startup auto-update |
| [omp-todo-ng](https://github.com/oh-my-omp/omp-todo-ng) | Branch-owned rich `todo` shadowing native Todo: goal, phases, per-item explanations and minute budgets, completion commits with `Model:` trailers, overtime warnings and read-only tool guards, planning/stop reminders, and a native OMP/Tern HUD and `/todo-ng` editor |
| [omp-subagent-ng](https://github.com/oh-my-omp/omp-subagent-ng) | Subagent orchestration and governance: external swarm orchestration (`subagent_swarm`, `swarm_message`), conversation forks (`fork_task`), TypeScript workflow `flow` tool, tiered subagent roster (`task:*`, `discuss:*`, `mentor:default`), dispatch/isolation/completion gates, user-intent prompt injection, and quota estimation (`subagent_usage`) |
| [omp-ask-ng](https://github.com/oh-my-omp/omp-ask-ng) | Replaces native `ask` with structured briefs, resolved file evidence, Mermaid diagrams and per-option tradeoffs compiled into HTML forms, a readability/provenance judge gate, Tern `Add rule` side-channel promotion, and unattended `/afk` / `--afk-solver` modes |
| [omp-actual-terminal](https://github.com/oh-my-omp/omp-actual-terminal) | Takes over `bash` (`pty: true`) to run long-lived PTY terminals registered as native `omp` jobs, driven by `terminal_steps`, `term://` and `monitor` (for REPLs, TUIs, `ssh` and dev servers), with interactive Console takeover via `/terminals` or Tern's command palette and an optional side-by-side Tern panel backend |
| [omp-peers](https://github.com/oh-my-omp/omp-peers) | Adds private side questions (`write peer://<pid>?ask`) between local `omp` main sessions on top of native `agent://peers`, answering from current context without adding messages to the target's conversation |
| [omp-sessions](https://github.com/oh-my-omp/omp-sessions) | Indexed DuckDB SQL and Parquet/CSV/JSON export (`session_query`) companion to `omp`'s native `archive`, `session://` and `history://` |
| [omp-thinking-translator](https://github.com/oh-my-omp/omp-thinking-translator) | Translates visible assistant thinking blocks per finalized line for display only via the `@omp-thinking-translator` model role and fallback chain, collapsible in Tern |

### Optional and standalone plugins

| Repository | What it adds to omp |
|---|---|
| [omp-fork-points](https://github.com/oh-my-omp/omp-fork-points) | Adds one-click Fork buttons inside Tern replies for proposed follow-ups, forking the session at that reply into a new pane to start on the chosen follow-up |
| [omp-pool-router](https://github.com/oh-my-omp/omp-pool-router) | Channel-agnostic dynamic model pool router reading `~/.omp/agent/models.yml` as a superset, with catalog intelligence auto-tiering, parallel startup tool-call probing, latency/error metrics and global auto-blacklisting |
| [omp-antigravity-bridge](https://github.com/oh-my-omp/omp-antigravity-bridge) | Connects Google Antigravity (`agy`) and `omp`: an `antigravity` model provider, an `agy` subagent with two-way messaging (`SendMessage`/`SubmitResult`), `AskAntigravity`, and an `AskOmp` MCP server for `agy` |
| [omp-remote-build](https://github.com/oh-my-omp/omp-remote-build) | Per-worktree Mutagen replica on a remote Docker host with a Komodo-managed build/test container per agent, container terminals (`container_exec`), image building (`remote_env_init`, `remote_env_build_image`) and a preparer subagent |

### Shared infrastructure

| Repository | Role |
|---|---|
| [shared](https://github.com/oh-my-omp/shared) | Single source of code shared across `oh-my-omp` repositories: runtime modules (`tool-entry`, `request-head`, `context-delta`, `i18n`, `user-intent`, model/judge/LLM/agent primitives), test helpers, host-compatibility and AST gates (`deps.ts`), dual-backend UI E2E harness (`e2e.ts`), and shared check/release scripts |

## UI language

Person-facing text in omomp plugins and extensions (notifications, labels, dialogs, renderers) supports English and Chinese, resolved in the same order: `OMOMP_LANG` (`en` or `zh`), then `LC_ALL` / `LC_MESSAGES` / `LANG`, then English. `omp-config`'s `omomp-lang` extension exports the `omomp-lang.language` plugin setting as `OMOMP_LANG` at startup (unless `OMOMP_LANG` is already set in the launch environment), so environment-only readers still pick it up. Text sent to the model stays as written.
