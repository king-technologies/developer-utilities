# Environment Rules

> **Purpose:** Canonical environment/secrets rules — copy into projects that use environment variables.
> Applies only where the project has a server/runtime environment; delete for purely static/client-only projects.

- Local development should run through Docker/Docker Compose where the project defines containers; dependencies should not be installed ad hoc on the host. If the project does not use Docker, follow its `AGENTS.md` Commands instead.
- Use a `.env` file for environment variables and secrets. Never hardcode secrets in code, and never commit `.env`.
- Local `.env` files must not contain production keys or real secrets — use placeholder/fake values locally.
- Secrets belong only on the server, never shipped to the client: expose to the client only explicitly public variables (e.g. `PUBLIC_*`), and keep everything else server-side.
