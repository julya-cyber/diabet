# AGENTS.md

## Cursor Cloud specific instructions

- Current repository state: this repo currently contains only `README.md`. There is
  **no application source code, no dependency manifest** (no `package.json`,
  `requirements.txt`, `pyproject.toml`, `go.mod`, etc.), and **no build/run/test tooling**.
  As a result there is nothing to install, build, run, or test yet, and the startup update
  script is intentionally a no-op.
- Project intent (from `README.md`): "diabet" — an application for monitoring blood sugar
  and blood pressure levels for diabetics. The stack has not been chosen yet.
- Preinstalled runtimes available on the VM (as of setup): Node `v22`, npm `10`,
  Python `3.12`, Go `1.22`, Java (OpenJDK) `21`. Docker is **not** installed.
- When project code is added, update the startup script (via the environment setup flow)
  to install the relevant dependencies (e.g. `npm install` once a `package.json` exists),
  and document how to run/lint/test the service(s) here.
