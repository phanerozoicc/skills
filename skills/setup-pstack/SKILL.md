---
name: setup-pstack
description: Initialize pstack and configure its default model for the current client. Use for setup-pstack, pstack initialization, model selection, budget changes, or preparing a project for Cursor, Codex, or OMP.
---

# Initialize pstack

This command has two small phases. It initializes the project, then configures one default model when the current config is still `auto`. It does not run the old nine-role questionnaire. Per-role overrides remain optional.

## 1. Read the current state

1. Locate the current project root from the active client. Do not search unrelated directories.
2. Read `<project-root>/.pstack/config.yaml` if it exists.
3. If it does not exist, create it with the exact default below.
4. Preserve existing values. Change only fields the user selected or the one default-model choice in phase 2.
5. Detect `cursor`, `codex`, or `omp` from the active client context. If detection is uncertain, write `client: auto`.
6. Create `.pstack/README.md` if absent.

The portable source of truth is `<project-root>/.pstack/config.yaml`:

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

`reasoning.default: auto` means the current session model or the client's documented default. It is not a concrete pinned model.

## 2. Configure the default model

Run this phase when the user invoked `setup-pstack` normally and `reasoning.default` is still `auto`, or when the user explicitly asks to set/configure/change a model or budget. Skip it when the user explicitly asked for initialization only.

Ask one concise model-strategy question, not a role-by-role questionnaire:

- `auto` — use the current session model; portable and always valid;
- one concrete model exposed by the current client;
- `configure per role later` — keep `reasoning.default: auto` and finish initialization.

Before offering concrete models, enumerate only model identifiers and reasoning controls exposed by the active client. Never guess a model slug from another client. If the active client cannot expose a model list, offer `auto` and ask the user to provide a documented model identifier if they want a pinned model.

When the user chooses a concrete default, write it to `reasoning.default`. Keep all role values at `auto`; an `auto` role inherits `reasoning.default`. When the user later requests per-role routing, write only the selected role values under `roles` and preserve the default.

For an explicit budget request, write `large`, `medium`, or `small`. Map the label to the closest reasoning control at execution time:

- `large` → the client's strongest supported normal reasoning level;
- `medium` → one level below `large` when the client exposes levels;
- `small` → a lower-cost supported level.

If the client has no reasoning control, preserve the label as project intent and state that the client ignored the effort distinction.

## 3. Add the client adapter

### Cursor

When running in Cursor, create or update only `.cursor/rules/pstack-models.mdc`. It is a generated projection of `.pstack/config.yaml`, not a second source of truth. Resolve each `auto` role through `reasoning.default`; use `auto` when the default is still `auto`. Preserve unrelated Cursor rules.

### Codex

Codex discovers this package's skills from `.agents/skills/`. Do not write Cursor paths, Cursor model slugs, or a guessed Codex project config. Codex reads `.pstack/config.yaml` through the pstack skill instructions. The `agents/openai.yaml` files inside skills only control explicit invocation policy.

### OMP

Keep `.pstack/config.yaml` as the project configuration. Use the OMP APIs present in the current session. Do not create an unverified OMP config file. If OMP has no persistent project configuration mechanism, every pstack entry reads `.pstack/config.yaml` when invoked.

### Generic client

Create only `.pstack/config.yaml` and `.pstack/README.md`. Ask the user to invoke `poteto-mode` explicitly after initialization.

## 4. Verify and report

Initialization passes when:

- `.pstack/config.yaml` exists and has all nine role keys;
- `reasoning.default` is either `auto` or a model identifier exposed by the active client or explicitly supplied by the user;
- no token, credential, transcript, or machine-specific absolute path was written;
- the current client can discover the installed `SKILL.md` directory;
- any adapter points back to `.pstack/config.yaml` and does not replace it.

Report the config path, detected client, model strategy, budget, adapter path if any, and the next invocation. If the result remains `auto`, say explicitly: `No concrete model is pinned; pstack uses the current session model.` A real model or subagent is not “verified” until a representative task runs.
