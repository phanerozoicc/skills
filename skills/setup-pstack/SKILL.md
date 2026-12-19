---
name: setup-pstack
description: Initialize pstack for the current project, create portable configuration, and add the current client's adapter. Use for setup-pstack, pstack initialization, model budget configuration, or preparing pstack for Cursor, Codex, or OMP.
---

# Initialize pstack

This is the project initialization command. It creates one client-neutral configuration and, when the current client is known, one small client adapter. It does not require Cursor, a particular model vendor, or a particular subagent API.

## Invariants

- The source of truth is `<project-root>/.pstack/config.yaml`.
- Never make a model slug, tool name, reasoning field, or agent type a portable default. Use `auto` unless the current client exposes the value and the user selected it.
- Never overwrite an existing project configuration. Read it, preserve user choices, and change only fields the user selected.
- Project configuration is safe to commit. Never write tokens, credentials, transcript contents, or machine-specific absolute paths.
- A client adapter is optional. The portable configuration remains usable when no adapter is available.
- A missing client feature is a capability gap, not success. Skip the affected step and state the exact gap.

## 1. Locate the project

Use the current workspace root. If the client exposes a repository-root API, use it. Otherwise use the current working directory and stop if it is not a project directory. Do not search unrelated parent directories.

Read `<project-root>/.pstack/config.yaml` if it exists. Also read the installed package's `docs/harness/portable.md` when available. A legacy Cursor or Claude model rule may be used as migration input, but it is never the portable source of truth.

Identify the current harness from the client context:

- `cursor` when running as a Cursor plugin or Cursor chat.
- `codex` when running in Codex CLI, IDE, or ChatGPT Codex skills.
- `omp` when running in OMP.
- `generic` when the client cannot be identified.

If detection is uncertain, use `generic` and keep all model values `auto`. Do not guess from a directory name.

## 2. Ask for the initialization choices

Ask for the reasoning budget with these defaults:

- `large`: xhigh where the client supports it.
- `medium`: high where the client supports it.
- `small`: medium where the client supports it.

Default to `large` on a new project. Ask whether the user wants to override any role model. Offer only models and reasoning controls exposed by the current client. If the client does not expose a model list, keep `auto`; do not invent a model slug.

The roles are:

- `feature_refactoring`
- `bug_fix`
- `perf_issue`
- `hillclimb`
- `judgment_prose`
- `arena_runners`
- `arena_cross_judge_pool`
- `swarm_workers`
- `interrogate_reviewers`

For panels, a comma-separated list means one worker per entry. `auto` means the current session model. A client that has no subagent or panel support uses one sequential run and reports that fallback.

## 3. Write the portable project configuration

Create `.pstack/config.yaml` only when it does not exist. On reruns, update only the chosen `client`, `budget`, or role values. Use this shape:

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

If a client supports a separate effort control, the adapter maps `large`, `medium`, or `small` to its closest supported level. The portable file remains unchanged. If a client supports only one model control, use `reasoning.default` and explain that per-role routing is unavailable.

Write `.pstack/README.md` with the project root, the selected client, the config path, the invocation syntax supported by the current client, and any capability fallbacks. Do not write secrets or absolute paths. Keep the file short.

If the project has no `.gitignore`, do not create one just for pstack. If it has one, add `.pstack/config.yaml` only when the user explicitly asked for a private configuration. The default configuration contains no secrets and should be committed.

## 4. Add the client adapter

### Cursor

Cursor can use a generated `.cursor/rules/pstack-models.mdc` adapter. Create or update only the pstack-owned file. Its values must come from `.pstack/config.yaml`; use `auto` when no Cursor model slug was confirmed. Do not edit unrelated rules.

The adapter is a compatibility projection, not another source of truth. On the next setup run, regenerate it from `.pstack/config.yaml`.

### Codex

Codex discovers skills from `.agents/skills/` and reads project guidance through its documented configuration. Do not write Cursor paths or Cursor model slugs. Keep `.pstack/config.yaml` as the role configuration. Codex's `agents/openai.yaml` sidecars control invocation policy only; they do not replace the project config.

### OMP

Keep `.pstack/config.yaml` as the project configuration. Use OMP's actual skill and subagent APIs when available. Do not create an OMP config file with an unverified name or schema. If OMP provides no persistent project configuration mechanism, the file itself is the portable mechanism and each pstack invocation reads it.

### Generic client

Create only `.pstack/config.yaml` and `.pstack/README.md`. Ask the user to invoke the installed skill explicitly. Do not fabricate an adapter.

## 5. Verify initialization

Read the files you wrote. Check that:

1. `.pstack/config.yaml` is valid YAML-shaped text with all nine roles.
2. Every non-`auto` model value was exposed by the current client or explicitly supplied by the user.
3. No secret or absolute machine path is present.
4. The selected skill discovery path contains `SKILL.md`.
5. The client adapter, when created, points back to `.pstack/config.yaml` and does not replace it.

Then report:

- project configuration path;
- detected client and adapter path, or `generic` with no adapter;
- budget and role overrides;
- available subagent/panel behavior;
- the exact next invocation for this client.

Initialization is complete when the portable config exists and the checks above pass. Model availability and subagent execution are runtime facts; do not claim those until a real representative task runs.
