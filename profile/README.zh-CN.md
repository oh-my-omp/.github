<img src="https://raw.githubusercontent.com/oh-my-omp/.github/main/profile/logo.png" alt="oh-my-omp logo" width="96" align="right">

# oh-my-omp

[English](https://github.com/oh-my-omp/.github/blob/main/profile/README.md) | 简体中文

为终端编码代理宿主 [Oh My Pi](https://github.com/can1357/oh-my-pi)（`omp`）提供插件、扩展和一套受治理的配置。各插件仓库都可以单独安装；[omp-config](https://github.com/oh-my-omp/omp-config) 把默认插件集与分层提示词、执行门禁、旁路判定和用户意图整理接成一个受治理的运行时。

## 安装

安装整套 omomp，请克隆 [omp-config](https://github.com/oh-my-omp/omp-config)，在仓库根目录启动 `omp` 并运行 `/onboard-omp`（见[常用维护操作](https://github.com/oh-my-omp/omp-config/blob/main/docs/operations.zh-CN.md#常用维护操作)）。agent 会结合你本机已有的规则和 skills，用你的语言说明 omomp 能承担和增加什么，仅在你明确要求后才应用配置并安装声明的插件。若需跳过引导直接安装，运行 `/update-omp`。

如果只需要某个插件，可从其每日由 `main` 发布的 `#release` 通道单独安装：

```sh
omp plugin install https://github.com/oh-my-omp/omp-todo-ng#release
```

各插件 README 写明了前置条件与配置方式。

**强烈推荐搭配 Tern 使用。** 多款插件提供了原生 Tern 集成——Todo HUD 与 `/todo-ng` 编辑器、支持旁路「添加规则」的富文本 `ask` 决策表单、交互式终端 Console 与可选并排终端面板、回复末尾后续提议的一键分叉按钮，以及可折叠的思考翻译块——在 Tern 的 GUI 下才能获得完整体验。

## 仓库

### 配置与默认插件集

应用 [omp-config](https://github.com/oh-my-omp/omp-config)（`install-plugins.sh`）时会一并安装：

| 仓库 | 为 omp 增加的能力 |
|---|---|
| [omp-config](https://github.com/oh-my-omp/omp-config) | 版本化配置：机器设置（`agent/config.yml`）、分层提示词、条件提示词/规则与工具 topic 扩展（`tool-topics`、`system-prompt-replace`、`append-system-model`、`repo-rules`、`model-compaction`、`ast-top-level`）、删除与执行门禁（`delete-guard` + `delete`、`tool-policy-nag`、`wait-guard`、`child-memory-warning`）、旁路判定与意图整理（`turn-judge`、`watchdog-agent`、`lang-nag`、`user-intent`）、工作树与重启工具（`wt`、`wt_remove`、`harness_restart`）、`omomp-lang`、`omomp-changelog` 以及三方合并启动自动更新 |
| [omp-todo-ng](https://github.com/oh-my-omp/omp-todo-ng) | 归属会话分支、覆盖原生 Todo 的富待办：目标、阶段、逐项说明与分钟预算、带 `Model:` trailer 的完成即提交、超时警告与只读工具门禁、计划/停止提醒，以及原生 OMP/Tern HUD 与 `/todo-ng` 编辑器 |
| [omp-subagent-ng](https://github.com/oh-my-omp/omp-subagent-ng) | 子代理编排与治理：外部 swarm 编排（`subagent_swarm`、`swarm_message`）、对话分叉（`fork_task`）、TypeScript 工作流 `flow` 工具、分级子代理名册（`task:*`、`discuss:*`、`mentor:default`）、派发/隔离/完成门禁、用户意图注入以及配额估算（`subagent_usage`） |
| [omp-ask-ng](https://github.com/oh-my-omp/omp-ask-ng) | 替换原生 `ask`：带背景简报、自动解析的文件证据、Mermaid 图与各选项权衡的编译式 HTML 表单、可读性与出处核对门禁、Tern 旁路「添加规则」提升，以及无人值守 `/afk` / `--afk-solver` 模式 |
| [omp-actual-terminal](https://github.com/oh-my-omp/omp-actual-terminal) | 接管 `bash` 的 `pty: true`，将长驻 PTY 终端登记为 `omp` 原生 job，由 `terminal_steps`、`term://` 与 `monitor` 驱动（用于 REPL、TUI、`ssh` 和开发服务器），支持经 `/terminals` 或 Tern 命令面板打开 Console 人工接管，并可选并排 Tern 终端面板后端 |
| [omp-peers](https://github.com/oh-my-omp/omp-peers) | 在原生 `agent://peers` 之上为本机 `omp` 主会话增加私密旁问（`write peer://<pid>?ask`），直接基于对方当前上下文作答而不向其对话写入消息 |
| [omp-sessions](https://github.com/oh-my-omp/omp-sessions) | 与 `omp` 原生 `archive`、`session://`、`history://` 互补的持久化列式索引 DuckDB SQL 查询与 Parquet/CSV/JSON 导出工具（`session_query`） |
| [omp-thinking-translator](https://github.com/oh-my-omp/omp-thinking-translator) | 仅作展示用途，经 `@omp-thinking-translator` 模型角色及回退链按定稿行翻译可见思考块，在 Tern 中支持折叠 |

### 可选与独立插件

| 仓库 | 为 omp 增加的能力 |
|---|---|
| [omp-fork-points](https://github.com/oh-my-omp/omp-fork-points) | 在 Tern 中为回复末尾提出的每条后续提议渲染一键「分叉」按钮，点击后从该回复分叉出新面板会话并直接开始执行 |
| [omp-pool-router](https://github.com/oh-my-omp/omp-pool-router) | 与渠道无关的动态模型池路由器：以超集方式读取 `~/.omp/agent/models.yml`，按模型目录智力分自动排档、启动并行 tool-call 探测、统计延迟与错误率并维护全局自动黑名单 |
| [omp-antigravity-bridge](https://github.com/oh-my-omp/omp-antigravity-bridge) | 连接 Google Antigravity（`agy`）与 `omp`：提供 `antigravity` 模型提供商、支持双向消息（`SendMessage`/`SubmitResult`）的 `agy` 子代理、`AskAntigravity` 以及供 `agy` 调用的 `AskOmp` MCP 服务 |
| [omp-remote-build](https://github.com/oh-my-omp/omp-remote-build) | 每个工作树在远程 Docker 主机上维护一份 Mutagen 副本，为每个 agent 分配 Komodo 管理的构建/测试容器，提供容器终端（`container_exec`）、镜像构建（`remote_env_init`、`remote_env_build_image`）与准备器子代理 |

### 共享基础设施

| 仓库 | 定位 |
|---|---|
| [shared](https://github.com/oh-my-omp/shared) | 各 `oh-my-omp` 仓库共享代码的单一来源：运行时模块（`tool-entry`、`request-head`、`context-delta`、`i18n`、`user-intent`、模型/判定/LLM/代理原语）、测试辅助、宿主兼容性与 AST 门禁（`deps.ts`）、双后端 UI E2E 框架（`e2e.ts`）以及共享检查与发布脚本 |

## 界面语言

omomp 插件和扩展中面向人的文字（通知、标签、对话框、渲染器）支持英文和中文，解析顺序一致：`OMOMP_LANG`（`en` 或 `zh`）→ `LC_ALL` / `LC_MESSAGES` / `LANG` → 英文。`omp-config` 的 `omomp-lang` 扩展会在启动时把 `omomp-lang.language` 插件设置导出为 `OMOMP_LANG`（启动环境里已有的 `OMOMP_LANG` 优先），所以只读环境变量的插件也能拿到配置的语言。发给模型的文字保持原样。
