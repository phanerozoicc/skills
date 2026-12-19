# pstack skills project

When using this repository as an Agent Skills project:

1. Read `.pstack/config.yaml` before running pstack workflows.
2. Use `setup-pstack` for first initialization, to choose the default model when `reasoning.default` is `auto`, or for an explicit budget/model change.
3. Start non-trivial work with `poteto-mode` using the current client's invocation syntax.
4. Use only tools, subagent fields, model names, and isolation controls documented by the active client.
5. If a capability is unavailable, run the phase sequentially or state the skipped capability. Never claim an unavailable action succeeded.
