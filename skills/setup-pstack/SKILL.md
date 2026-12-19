---
name: setup-pstack
description: Initialize pstack in the current project with safe portable defaults. Use for setup-pstack, pstack initialization, or preparing a project for Cursor, Codex, or OMP.
---

# Initialize pstack

This is deliberately a small first-run command. Run it once in the project. It creates the portable project config and does not ask a model-selection questionnaire unless the user explicitly asks to configure models or a budget.

## Default behavior

1. Locate the current project root from the active client. Do not search unrelated directories.
2. Read `<project-root>/.pstack/config.yaml` if it exists.
3. If it does not exist, create it with the exact default below.
4. Preserve an existing config. Change nothing unless the user explicitly requested a budget, client, or role override.
5. Detect `cursor`, `codex`, or `omp` from the active client context. If detection is uncertain, write `client: auto`.
6. Create `.pstack/README.md` if absent.
7. Create only the adapter supported by the active client. Do not invent an OMP config filename or schema.
8. Read back the files and report the paths. Stop. Do not turn basic initialization into a model or verification wizard.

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

`auto` means the current session model or the client's documented default. It is intentional. Never guess a model slug, tool name, agent type, effort field, or background field.

## Optional configuration

Only when the user explicitly asks for it, update `budget` to `large`, `medium`, or `small`, or set role values to models and controls exposed by the active client. If a model list is unavailable, keep `auto`. A panel role may be a list only when the current client supports fan-out. Otherwise keep one `auto` value and run the phase sequentially.

The portable budget maps to the closest client-specific reasoning control at execution time:

- `large` → the client's strongest supported normal reasoning level;
- `medium` → one level below `large` when the client exposes levels;
- `small` → a lower-cost supported level.

Do not save client-specific model slugs as portable defaults. If the user selected a client-specific model, record it only when the user wants that project pinned to that model and the client documents the value.

## Client adapters

### Cursor

When running in Cursor, create or update only `.cursor/rules/pstack-models.mdc`. It is a generated projection of `.pstack/config.yaml`, not a second source of truth. Use `auto` for every role unless the user selected a confirmed Cursor model. Preserve unrelated Cursor rules.

### Codex

Codex discovers this package's skills from `.agents/skills/`. Do not write Cursor paths, Cursor model slugs, or a guessed Codex project config. Codex reads `.pstack/config.yaml` through the pstack skill instructions. The `agents/openai.yaml` files inside skills only control explicit invocation policy.

### OMP

Keep `.pstack/config.yaml` as the project configuration. Use the OMP APIs present in the current session. Do not create an unverified OMP config file. If OMP has no persistent project configuration mechanism, every pstack entry reads `.pstack/config.yaml` when invoked.

### Generic client

Create only `.pstack/config.yaml` and `.pstack/README.md`. Ask the user to invoke `poteto-mode` explicitly after initialization.

## Verification

Initialization passes when:

- `.pstack/config.yaml` exists and has all nine role keys;
- every non-`auto` value was supplied by the user or exposed by the active client;
- no token, credential, transcript, or machine-specific absolute path was written;
- the current client can discover the installed `SKILL.md` directory;
- any adapter points back to `.pstack/config.yaml` and does not replace it.

Report the config path, detected client, adapter path if any, and the next invocation. A real model or subagent is not “verified” until a representative task runs.
