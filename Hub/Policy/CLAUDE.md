# AO_Git/Hub/Policy — GitHub-Specific Git Policy — CurrentUser scope

Parent: [AO_Git/Hub](../CLAUDE.md) | Base policy: [../../Policy/CLAUDE.md](../../Policy/CLAUDE.md)

## Inheritance

All base git policy from [AO_Git/Policy](../../Policy/CLAUDE.md) applies unchanged unless overridden below.

## GitHub-Specific Overrides & Extensions

**Branch protection:** `main` on all shared repos should have branch protection enabled — no direct pushes, require PR.

**Org naming:** All GitHub org names pass through `ghorgs-core`'s `github_slug()` before creation. Pattern expansion via brace notation: `"{A..Z}-is-for"` style.

**Haecceity branches:** Named `ao/{first-8-of-claude-user-id}` — for this machine: `ao/6a8c9904`.

**PR policy:** Agent-authored PRs are labeled `agent-authored`. Haecceity → main PRs describe what generalized, not what changed.
