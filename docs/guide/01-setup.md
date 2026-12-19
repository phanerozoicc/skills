# Set up pstack

In this page you install the plugin, pick which models pstack uses, and run your first task. Setup is one command plus a short conversation.

## Install the plugin

Install the skills through the current client's documented Agent Skills mechanism. Cursor can install this repository as a plugin. Codex can copy the `skills/` directories into `.agents/skills/`. OMP can import the `skills/` source through its documented skills interface. The [portable adapter contract](../harness/portable.md) covers the differences.

## Pick your models

Run:

```text
setup-pstack
```

[`setup-pstack`](../../skills/setup-pstack/SKILL.md) initializes the project, asks for a reasoning budget and optional role overrides, and writes `.pstack/config.yaml`, the portable source of truth. Cursor additionally receives `.cursor/rules/pstack-models.mdc` as a generated projection. Codex and OMP read `.pstack/config.yaml` directly.

The `large`, `medium`, and `small` labels are portable budgets. The current client maps them to its closest supported reasoning controls. A new project starts with `auto` models so the setup works without guessing which models the client exposes.

You only override what you care about. A role set to `auto` uses the current session model. A rerun of `setup-pstack` preserves existing role choices and updates only the choices you select. The portable source of truth is `.pstack/config.yaml`; Cursor's rule file is only a generated projection.

When a role is `auto`, the client adapter uses the current session model or its documented default. A panel role may be a list where the client supports fan-out; otherwise pstack runs one sequential candidate. Setup records the portable intent and never writes a model identifier it has not confirmed.

## Accept the verification offers, or don't

At the end of setup, `setup-pstack` can look for a way to prove app behavior in your project, either a `verify-*` skill or an existing harness. If it finds neither, it can offer to generate one with [`create-verification-skill`](../../skills/create-verification-skill/SKILL.md). Use the current client's invocation syntax.

Say yes and it writes a project-local `verify-<app>` skill in the current client's documented skills directory, then proves the skill once before handing it over. Say no and setup moves on. You can run `create-verification-skill` yourself any time. [Verify and ship](./06-verify-and-ship.md#create-a-project-verification-skill) covers it in depth.

If you're new to pstack, say yes. An agent that can check its own work keeps going until the check passes. An agent that can't hands every result back to you to check by hand. Of everything in this guide, the verification skill pays off the most.

Then setup offers once to generate a formal verification skill with [`/create-formal-verification-skill`](../../skills/create-formal-verification-skill/SKILL.md), unless the project already has one. Tests check the cases someone thought to write. A formal verification skill checks one key property of your code, such as "a job never runs twice at once", in every case within a stated scope. Say yes when your code has concurrency, retries, a state machine, or a parser, where a bug is costly and tests rarely reach the case that breaks. Otherwise say no, and run it later if that changes. [Verify and ship](./06-verify-and-ship.md#prove-a-property-with-a-formal-verification-skill) covers it.

After setup, start a new chat. The model rule applies to new sessions.

## Keep the cost in check

pstack spends extra tokens on subagents and review panels. That's the price of the rigor. To spend fewer:

- Rerun `setup-pstack` and pick a smaller reasoning budget or cheaper models. A strong model in the main chat with cheaper, faster models in the code roles is a good split.
- Set a role to `auto` or `inherit-parent` so it runs on the chat's own model.
- Shorten a panel list. Each entry runs one subagent.
- Save `/poteto-mode` for work that needs rigor. A small, obvious edit doesn't.

## Run your first task

Pick something real but small, and describe it the way you'd describe it to a colleague:

```text
/poteto-mode add a --json flag to this command. text output stays byte-identical. verify both.
```

Watch the todo list. Its first items are the matched playbook's steps copied in, the Feature playbook for this prompt.

From here, invoke `poteto-mode` using the current client's syntax. Cursor can keep it active as a Custom Mode; Codex and OMP should invoke it explicitly unless their current skill UI supports a persistent mode. Plain Agent Skills remain usable without a custom mode.

Next: [Route work through `/poteto-mode`](./02-poteto-mode.md).
