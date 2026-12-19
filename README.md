# pstack 通用 Agent Skills

本仓库是基于 [cursor/plugins/pstack](https://github.com/cursor/plugins/tree/main/pstack) 整理的通用 Agent Skills 包。它保留上游的 skills、playbooks、principles、references、scripts、agents、automations 和许可证，并提供一个跨客户端的项目初始化流程。

## 三个客户端的支持范围

| 客户端 | 技能发现 | 项目初始化 | 子代理与模型 |
| --- | --- | --- | --- |
| Cursor | 根目录 `.cursor-plugin/plugin.json`，或项目 skills 目录 | `setup-pstack` 创建 `.pstack/config.yaml` 和 Cursor projection | 使用 Cursor 当前会话真实支持的 API；不再把 Cursor 字段当作通用字段 |
| Codex | `.agents/skills/` 或 `$HOME/.agents/skills/` | `setup-pstack` 创建 `.pstack/config.yaml` | 使用 Codex 当前版本的 Agent API；`agents/openai.yaml` 只控制显式调用策略 |
| OMP | 使用 OMP 文档规定的 Agent Skills 发现方式 | `setup-pstack` 创建 `.pstack/config.yaml` | 使用 OMP 当前会话真实支持的 API；不写未经确认的 OMP 配置文件 |

“完全兼容”在工具 schema 不同的客户端之间不能通过一份静态 Markdown 保证。这个版本把**项目配置、预算、角色和初始化步骤**做成客户端无关的稳定合同；工具调用、子代理、模型名和自动化能力在运行时由客户端适配。没有对应能力时，技能必须顺序执行或明确跳过，不能伪造成功。

## 安装与初始化

### Codex

在项目根目录执行：

```sh
src=/path/to/pstack
mkdir -p .agents/skills .agents/docs
cp -R "$src/skills/." .agents/skills/
cp -R "$src/docs/." .agents/docs/
cp "$src/README.md" .agents/README.md
```

然后在 Codex 中显式调用 `$setup-pstack`。它会创建 `.pstack/config.yaml`。初始化后使用 `$poteto-mode` 开始任务。

### Cursor

把本仓库作为 Cursor 插件安装，或让 Cursor 打开本仓库后使用 `setup-pstack`。插件清单在根目录 `.cursor-plugin/plugin.json`。初始化后使用 `/setup-pstack`，再使用 `/poteto-mode`。

### OMP

把 `skills/` 目录通过 OMP 文档规定的 Agent Skills 发现方式导入。然后显式调用 `setup-pstack`，再调用 `poteto-mode`。OMP 的具体目录和命令以当前版本文档为准，本仓库不写未经验证的 OMP schema。

### 通用脚本

任何支持 Node.js 的客户端都可以从本仓库根目录运行：

```sh
node scripts/init-project.mjs --project /path/to/your/project --client auto
```

可选客户端值为 `cursor`、`codex`、`omp`、`generic`。脚本是幂等的，默认不覆盖已有 `.pstack/config.yaml`；只有显式传入 `--force` 才会覆盖生成文件。

## 初始化后生成的文件

- `.pstack/config.yaml`：跨客户端唯一配置源，默认使用 `auto` 模型，不包含秘密。
- `.pstack/README.md`：当前项目的初始化结果和适配说明。
- `.cursor/rules/pstack-models.mdc`：仅 Cursor 的兼容投影，内容来自 `.pstack/config.yaml`。

配置应提交到项目仓库。它不保存 token、凭据、聊天记录或绝对机器路径。

## 入口技能

- `skills/setup-pstack/SKILL.md`：初始化项目、选择预算、生成客户端适配。
- `skills/poteto-mode/SKILL.md`：非简单任务的默认入口。
- `docs/harness/portable.md`：跨客户端合同和能力降级规则。
- `scripts/init-project.mjs`：可重复执行的项目初始化脚本。

保留 `automations/benny/` 作为上游 Cursor Automations 源材料。它不是三个客户端都可执行的通用技能，除非当前客户端提供等价的自动化运行时。

## 来源与许可证

上游来源为 [`cursor/plugins/pstack`](https://github.com/cursor/plugins/tree/main/pstack)。原始 `LICENSE` 已保留。本仓库是独立的通用化工作副本，不代表上游作者维护或认可这些适配。
