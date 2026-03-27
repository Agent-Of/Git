# AO_Git/Hub/Orgs — GitHub Org Management — CurrentUser scope

Parent: [AO_Git/Hub](../CLAUDE.md) | [~/CLAUDE.md](../../../../CLAUDE.md)

## Identity

**Type:** Agentic-Office
**Scope:** CurrentUser, GitHub org namespace control
**Tool:** `ghorgs-core` (GHORGS-OF/ghorgs-core) — name normalization and bulk availability

## Control Plane

- Org: `GHORGS-OF` (display: `GHORGS~OF`) — the namespace registry org
- Private manifest: `GHORGS-OF/DarienSirius` — full list of owned/controlled orgs
- `ghorgs-core` functions: `github_slug()`, bulk availability check (50 names/call), brace-expansion batch generation

## AO Org Naming Convention

GitHub orgs in this system follow AO naming patterns normalized through `github_slug()`:
- `GHORGS-OF` → registry/control plane orgs
- Other patterns derived from the AO topic hierarchy

Requires `gh` CLI authenticated as DarienSirius to operate.
