# skills

个人 Agent Skills 仓库。以后把这个仓库地址交给 Agent 即可：

```text
https://github.com/phanerozoicc/skills
```

本仓库基于 [cursor/plugins/pstack](https://github.com/cursor/plugins/tree/main/pstack)，用于持续添加和维护个人 Skills、工作流、原则、参考资料和脚本。它不是一次性安装包，而是可长期演进的工作仓库。

## Agent 启动协议

收到这个仓库地址后，Agent 必须按下面顺序工作：

1. 先读本 `README.md`。
2. 再读根目录 `AGENTS.md`。
3. 读 `.pstack/config.yaml`，把它作为项目级 pstack 配置源。
4. 判断当前运行环境是 Cursor、Codex、OMP 还是其他 Agent。不要根据目录名猜工具 API。
5. 需要进行非简单任务时，优先读取 `skills/poteto-mode/SKILL.md`，然后按它匹配的 playbook 执行。
6. `.pstack/config.yaml` 不存在时调用 `setup-pstack`；如果配置中的 `reasoning.default` 仍是 `auto`，普通调用会再询问一次默认模型策略。修改预算、模型或角色时也调用它。
7. 使用当前 Agent 真实支持的工具、子代理字段、模型名、隔离方式和验证方式。不要把 Cursor、Codex 或 OMP 的 schema 互相套用。
8. 任何外部动作、子代理、自动化、浏览器操作、PR 操作或模型调用，都必须报告实际执行结果。没有执行就不能声称成功。
9. 修改完成后运行与变更对应的最小验证，并在回复中列出命令和结果。

默认任务入口：

```text
poteto-mode <明确目标>。完成条件是 <可观察的验证结果>。
```

## 直接使用

克隆后即可把它作为自己的 Skills 工作仓库：

```sh
git clone https://github.com/phanerozoicc/skills.git
cd skills
```

仓库已经包含：

- `skills/`：60 个 Agent Skills；
- `.agents/skills/`：60 个指向 `skills/` 的 Codex symlink；
- `.cursor-plugin/plugin.json`：Cursor 插件入口；
- `.pstack/config.yaml`：项目级通用配置；
- `AGENTS.md`：项目级 Agent 约定；
- `scripts/init-project.mjs`：在其他项目初始化 pstack 的幂等脚本。

仓库本身已经初始化，因此第一次使用不需要先运行安装脚本或配置向导。

### Cursor

通过 Cursor 的插件机制安装这个仓库，或者在 Cursor 中打开仓库后按当前版本的技能入口调用：

```text
/setup-pstack
/poteto-mode
```

`.pstack/config.yaml` 已经存在。若 `reasoning.default` 仍为 `auto`，`setup-pstack` 会询问一次默认模型策略；它不会再询问九个角色。选择具体模型后，所有 `auto` 角色都会继承该默认模型。

### Codex

直接在仓库根目录启动 Codex。`.agents/skills/` 已经提供项目级技能发现：

```text
$setup-pstack
$poteto-mode
```

### OMP

通过 OMP 当前版本支持的 Agent Skills 机制导入 `skills/`，然后显式调用：

```text
setup-pstack
poteto-mode
```

OMP 的具体导入路径和工具 schema 以当前版本为准。本仓库不虚构未经验证的 OMP 配置文件名。

## 在其他项目中使用

将 `skills/` 导入目标项目的技能目录，然后在目标项目根目录调用 `setup-pstack`。初始化只创建：

```text
.pstack/config.yaml
.pstack/README.md
```

Cursor 额外创建 `.cursor/rules/pstack-models.mdc` 作为兼容投影。Codex 和 OMP 直接读取 `.pstack/config.yaml`。

也可以从本仓库运行：

```sh
node /path/to/skills/scripts/init-project.mjs --project /path/to/project --client auto
```

脚本默认不覆盖已有配置。通常不需要运行脚本，直接调用 `setup-pstack` 即可。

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

`reasoning.default: auto` 表示使用当前 Agent 会话的模型和能力，不代表某个固定供应商。设置具体默认模型后，角色值为 `auto` 的角色会继承它。客户端没有子代理或 panel API 时，相关阶段必须顺序执行或明确说明不支持。

项目配置默认可提交。不要把 token、凭据、聊天记录、绝对机器路径或临时运行数据写入仓库。

## 修改和新增 Skill

新增 Skill 时：

1. 创建 `skills/<skill-name>/SKILL.md`。
2. 保留标准 frontmatter：`name` 和 `description`。
3. 将脚本、参考资料、模板放在该 Skill 目录下，并使用相对路径引用。
4. 不在通用 `SKILL.md` 中硬编码 Cursor、Codex 或 OMP 专属的工具字段、模型名和路径。
5. 需要客户端专属行为时，写入 `docs/harness/` 或 `adapters/`，同时提供不可用时的顺序执行或明确失败策略。
6. 更新 `pstack.skills.json` 的技能清单。
7. 运行对应的结构、链接和行为验证。

不要为了兼容而保留两个互相竞争的配置源。`.pstack/config.yaml` 是项目配置；客户端文件只能是可重新生成的投影。

## 目录说明

- `skills/setup-pstack/SKILL.md`：简化后的项目初始化入口。
- `skills/poteto-mode/SKILL.md`：非简单任务的默认工作流入口。
- `docs/harness/portable.md`：跨客户端适配合同、能力映射和边界。
- `adapters/codex/`、`adapters/omp/`：客户端说明；Cursor 使用根目录插件清单。
- `automations/benny/`：Cursor Automations 源材料，不是三个客户端都能直接执行的通用 Skill。
- `LICENSE`：上游许可证。

## 验证最低要求

修改 Skill 或初始化逻辑后，至少检查：

```sh
node --check scripts/init-project.mjs
node scripts/init-project.mjs --help
```

同时确认：

- 每个 `skills/*/SKILL.md` 的 `name` 与目录名一致；
- `pstack.skills.json` 与实际技能目录一致；
- 本地 Markdown 链接可解析；
- 没有未经确认的模型 slug 或客户端工具 schema；
- 初始化不会覆盖已有 `.pstack/config.yaml`；
- 修改后的客户端投影仍指向 `.pstack/config.yaml`。

## 兼容性边界

核心入口 `setup-pstack`、`poteto-mode`、`how`、`arena`、`swarm` 和 `interrogate` 使用通用配置和运行时能力降级。

以下功能需要客户端提供额外能力，不能假设三者都可执行：

- `automations/benny/`：Cursor Automations；
- `skills/automate-me/`：技能创建或历史分析能力；
- `skills/create-verification-skill/`：真实应用控制和证据采集能力；
- `skills/make-bot-ui/`：浏览器控制和 webhook bot 集成；
- PR、云端 Agent、定时自动化、Bugbot 等平台功能。

不能映射的功能必须报告 `unsupported in <client>`，或使用明确的顺序执行降级。不能伪造外部动作成功。

## 来源与许可证

上游来源：[`cursor/plugins/pstack`](https://github.com/cursor/plugins/tree/main/pstack)。原始 `LICENSE` 已保留。本仓库是个人通用化工作副本，不代表上游作者维护或认可这些适配。
