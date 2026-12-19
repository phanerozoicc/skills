# skills

个人 Agent Skills 仓库。内容基于 [cursor/plugins/pstack](https://github.com/cursor/plugins/tree/main/pstack)，保留了原始 skills、playbooks、principles、references、scripts、agents、automations 和许可证，并改成可在 Cursor、Codex、OMP 间共享的目录结构。

## 直接使用

克隆后即可打开使用，不需要先执行安装脚本：

```sh
git clone https://github.com/phanerozoicc/skills.git
cd skills
```

仓库已经包含：

- `skills/`：60 个 Agent Skills；
- `.agents/skills/`：指向 `skills/` 的 Codex 技能链接；
- `.cursor-plugin/plugin.json`：Cursor 插件入口；
- `.pstack/config.yaml`：项目级通用配置，默认 `auto` 模型和 `large` 预算；
- `AGENTS.md`：项目级使用约定。

### Cursor

把仓库作为 Cursor 插件安装，或者直接在 Cursor 中打开仓库。使用：

```text
/setup-pstack
/poteto-mode
```

第一次打开时，`.pstack/config.yaml` 已经存在，所以 `setup-pstack` 只会读取并报告现有配置。只有明确要求修改预算或模型时，它才会询问配置。

### Codex

直接在仓库根目录启动 Codex。`.agents/skills/` 已经包含 60 个指向 `skills/` 的 symlink，Codex 会从项目级目录发现技能。使用：

```text
$setup-pstack
$poteto-mode
```

### OMP

在 OMP 中把仓库的 `skills/` 作为 Agent Skills 源导入，然后显式调用 `setup-pstack` 和 `poteto-mode`。`.pstack/config.yaml` 是 OMP 也能读取的通用配置；仓库不写未经确认的 OMP 专属配置文件名。

## 在其他项目中使用

如果这个仓库不是项目根目录，而是被放在另一个项目里，使用当前 Agent 支持的技能导入方式导入 `skills/`。然后在目标项目中运行 `setup-pstack`。初始化只创建两个通用文件：

```text
.pstack/config.yaml
.pstack/README.md
```

Cursor 额外创建 `.cursor/rules/pstack-models.mdc` 作为兼容投影。Codex 和 OMP 直接读取 `.pstack/config.yaml`。

也可以使用脚本：

```sh
node /path/to/skills/scripts/init-project.mjs --project /path/to/project --client auto
```

脚本是幂等的，不会覆盖已有配置。通常不需要运行它，直接调用 `setup-pstack` 即可。

## 配置原则

`.pstack/config.yaml` 是唯一配置源：

```yaml
version: 1
client: auto
budget: large
reasoning:
  default: auto
roles:
  feature_refactoring: auto
  bug_fix: auto
  perf_issue: auto
  hillclimb: auto
  judgment_prose: auto
  arena_runners: auto
  arena_cross_judge_pool: auto
  swarm_workers: auto
  interrogate_reviewers: auto
verification:
  require_real_artifact: true
  project_skill: auto
```

`auto` 不代表某个固定供应商或模型名，而是使用当前 Agent 会话的模型和能力。不同客户端的子代理、panel、浏览器控制、自动化和 PR API 不同；技能会使用当前客户端真实支持的字段，没有对应能力时顺序执行或明确报告降级。

## 目录说明

- `skills/setup-pstack/SKILL.md`：简化后的项目初始化入口。
- `skills/poteto-mode/SKILL.md`：非简单任务的默认工作流入口。
- `docs/harness/portable.md`：跨客户端适配合同。
- `adapters/codex/`、`adapters/omp/`：客户端说明；Cursor 使用仓库根目录的插件清单。
- `automations/benny/`：Cursor Automations 源材料，不是三个客户端都能执行的通用技能。

## 来源与许可证

上游来源：[`cursor/plugins/pstack`](https://github.com/cursor/plugins/tree/main/pstack)。原始 `LICENSE` 已保留。本仓库是个人通用化工作副本，不代表上游作者维护或认可这些适配。
