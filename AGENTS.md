# AGENTS.md — Metateron Terminal

**Project ID:** `metateron-terminal`  
**Canonical repository:** `hooshedigital/metateron_terminal`  
**Documented purpose:** legacy Linux monitoring/administration utility.

## First read
Read the central catalog, `README.md`, `metateron_terminal.sh` and `docs/`. Inspect every shell command and privilege boundary before testing.

## Safety boundaries
- Never execute the script on a production host as part of source review.
- Do not use `sudo`, modify firewall/network/systemd/users/packages or read secret-bearing files without explicit task-specific approval.
- Treat shell scripts as privileged code; check quoting, path handling, command injection, environment inheritance and destructive operations.
- Do not commit tokens, passwords, private keys, host inventories, IP allowlists, logs or backups.

## Verification
Run `bash -n` and static checks first. If behavior testing is authorized, use a disposable Linux container/VM with synthetic data, no host mounts and no network access by default.

## Completion receipt
Record baseline/commit SHA, exact static/tests, privileged operations (normally none), security review and deployment status.

## Organization-wide project navigation

For cross-project context, read the [HooshDigital Portfolio Catalog](https://github.com/hooshedigital/hoosh-project-catalog), especially its [machine-readable project registry](https://github.com/hooshedigital/hoosh-project-catalog/blob/main/catalog/projects.json) and [agent onboarding contract](https://github.com/hooshedigital/hoosh-project-catalog/blob/main/docs/AGENT_ONBOARDING.md). Use the exact project ID and repository mapping. This repository's local `AGENTS.md` remains authoritative for its specific technical and security boundaries.

