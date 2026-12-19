# OMP adapter

This adapter deliberately contains no guessed OMP manifest or filesystem path. Install the complete `skills/` directories through the OMP version's documented Agent Skills mechanism.

After discovery, invoke `setup-pstack` explicitly. It creates the client-neutral `.pstack/config.yaml` and `.pstack/README.md`. The initializer uses only OMP APIs that the current session exposes. If OMP has no persistent subagent, panel, or model-routing API, pstack runs those phases sequentially on the current session and reports the fallback.

Use `poteto-mode` explicitly for the first real task. The package's portable contract is in `docs/harness/portable.md`.
