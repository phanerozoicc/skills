# Codex adapter

Codex discovers local skills under `.agents/skills/` and user skills under `$HOME/.agents/skills/`. This repository already contains 60 symlinked skill folders under `.agents/skills/`, so opening the cloned repository is sufficient. If you copy the source into another project, copy the complete `skills/` folders or recreate the symlinks; do not copy only `SKILL.md` files. Manual-only skills have Codex `agents/openai.yaml` policy sidecars in the shared source tree; the sidecars are optional metadata and do not affect other clients.

The upstream invocation policy was retained in 59 sidecars. Codex tool names, subagent APIs, model settings, and filesystem paths still require runtime-specific adaptation; the sidecars do not adapt skill instructions. `.pstack/config.yaml` is the project configuration and starts with `auto`, so no model slug needs to be guessed.
