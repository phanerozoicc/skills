# Portable Agent Skills adapter contract

This package uses the open Agent Skills directory shape: one directory per skill, with a `SKILL.md` entry point and optional sibling resources. The portable source is `skills/<skill-name>/SKILL.md`; relative references must remain inside the copied skill directory unless the consuming client installs the full package.

## Client integration

Treat the skills as instructions, not as a plugin executable. For OMP, Codex, DSA, or another client:

1. Identify the client's documented workspace-level and user-level skill discovery paths and supported frontmatter fields. Do not infer them from another client.
2. Copy the complete selected skill directory to a documented skill path. Preserve all linked references, scripts, and nested playbooks.
3. Keep portable metadata to `name` and `description` when generating a client-specific copy. Ignore or translate vendor-only fields such as icons, model selectors, invocation toggles, and plugin manifests.
4. Map workflow concepts to tools that actually exist in the current session. If there is no matching tool, follow the fallback below instead of emitting a guessed tool call.
5. Test discovery and one representative invocation in that client before claiming the adapter works.

The package's portable project contract is `.pstack/config.yaml`, created by `skills/setup-pstack/SKILL.md` or `scripts/init-project.mjs`. It contains only client-neutral budget, role, and verification settings. Client-specific install paths, plugin manifests, tool schemas, and model identifiers remain adapter outputs, not portable defaults.

## Workflow vocabulary mapping

| Portable concept | Adapter rule |
| --- | --- |
| Read another skill | Read its installed `SKILL.md` by a path established for this client; preserve relative-resource resolution. |
| Task list / todo | Use the client's task-list feature when available; otherwise maintain a concise checklist in the response. |
| Spawn a subagent / worker | Use only a documented subagent API and its accepted agent type, model, isolation, and background fields. If unavailable, perform the work sequentially or state the limitation. |
| Read-only delegate | Use a documented read-only agent if present; otherwise do not delegate or clearly constrain the worker and inspect resulting changes. |
| User choice / confirmation | Use the client's structured question tool if available; otherwise ask in ordinary language. |
| Search / file access / shell | Use the current client's available tools and project boundaries; never assume a tool name from another harness. |
| Model selection | Use only model names and reasoning controls exposed by that client. Upstream model slugs are examples, not portable defaults. |
| PR, cloud worker, automation, scheduled run, or vendor integration | Use a verified equivalent only. Otherwise skip the platform-only action, name the unavailable capability, and continue only where later steps do not depend on its result. |

## Project initialization

Run `setup-pstack` after the skills are discoverable, or run `node scripts/init-project.mjs --project <path> --client auto` from the package root. The initializer creates `.pstack/config.yaml` and `.pstack/README.md` idempotently. Cursor additionally gets `.cursor/rules/pstack-models.mdc` as a generated projection. Codex and OMP use `.pstack/config.yaml` directly.

## Codex and OMP

Codex CLI and IDE skills can be installed in a repository's `.agents/skills/` directory or the user's `$HOME/.agents/skills/` directory. Copy each full skill folder, not just `SKILL.md`. To preserve links to package documentation, also copy the package's `docs/` directory to `.agents/docs/` and `README.md` to `.agents/README.md`. Upstream skills marked manual-only use `agents/openai.yaml` sidecars with `policy.allow_implicit_invocation: false`; retain those when installing into Codex. Other clients may ignore the sidecars, so invoke these skills explicitly when needed. See the [official Codex skills guide](https://developers.openai.com/codex/skills).

For OMP, use its documented Agent Skills discovery path or install skills through its skills interface. This package does not assume a filesystem path or plugin manifest for OMP. In either client, validate discovery by invoking a selected skill and checking that its sibling references resolve.

## DSA

“DSA” is not enough to identify a specific agent client or its skills API. Until the product and version are known, use the portable `SKILL.md` source manually or through any Agent Skills-compatible discovery mechanism. Do not claim native discovery, tool mappings, or installation support for an unidentified product.

## Known conditional features

The core entry points (`setup-pstack`, `poteto-mode`, `how`, `arena`, `swarm`, and `interrogate`) use the portable config and runtime capability fallback. These optional features still require a matching client capability and must not be treated as universally executable:

- `automations/benny/` relies on Cursor Automations and Cursor-specific setup flows. It is retained as upstream source material, not a portable skill.
- `skills/automate-me/` and `skills/create-verification-skill/` need a client skill-authoring or real-app control surface. They use the current client's documented equivalent when one exists; otherwise stop with the missing capability.
- `skills/make-bot-ui/` needs a browser/control surface and a webhook-capable bot integration.
- `agents/*.md` include upstream subagent conventions. Adapt their metadata and invocation to a client's actual agent API before use.
- `docs/guide/` and some other playbook text mention Cursor commands, plugin paths, external products, or model slugs. Treat those as client-specific examples, not portable defaults.

A skill that cannot map its required capability must report `unsupported in <client>` or use the documented sequential fallback. It must not claim an external action happened.

## Upstream provenance

Imported from https://github.com/cursor/plugins/tree/main/pstack. The upstream `LICENSE` is retained. This adapter contract does not modify or imply endorsement by the upstream project.
