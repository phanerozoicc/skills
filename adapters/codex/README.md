# Codex adapter

Codex discovers local skills under `.agents/skills/` and user skills under `$HOME/.agents/skills/`. Install by copying complete directories from `skills/` to one of those locations. Manual-only skills have Codex `agents/openai.yaml` policy sidecars in the shared source tree; the sidecars are optional metadata and do not affect other clients.

The upstream invocation policy was retained in 59 sidecars. Codex tool names, subagent APIs, model settings, and filesystem paths still require runtime-specific adaptation; the sidecars do not adapt skill instructions.
