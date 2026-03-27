# AO_Git/Policy — Cross-platform Git Policy — CurrentUser scope

Parent: [AO_Git](../CLAUDE.md) | [AO_$HOME](../../Home/CLAUDE.md) | [~/CLAUDE.md](../../../CLAUDE.md)

## Identity

**Type:** Agentic-Office
**Scope:** CurrentUser, all git hosts
**Purpose:** Canonical git policy. Platform-specific sub-offices inherit from here and override only what differs.

## Branch Policy

- `main` — canonical shared state; only merged-into, never worked-on directly by agents
- `ao/{agent-id}` — per-machine/per-agent haecceity branch (e.g. `ao/6a8c9904`)
- Agents work on their haecceity branch; PR to `main` only to generalize innovations
- Never force-push shared branches; never `--no-verify`

## Commit Policy

- Commits from agents must identify the agent: `Co-Authored-By: AO_$HOME <noreply@ao.local>`
- Memory files, session data, and tokens are never committed (see .gitignore)
- Prefer small, purposeful commits over large batches

## Repo Topology

- `~` is NOT a git repo — too much noise
- `~/.AO/` — tracked: canonical office definitions and scripts
- `~/.local/bin/` — tracked: user scripts
- `~/.claude/.../memory/` — tracked separately, private repo
- Ephemeral: sessions, history, cache, anything in `.gitignore`

## Visibility Rules

| Content | Remote visibility |
|---|---|
| Canonical AO definitions | Public branches |
| Haecceity branches | Private or restricted |
| Memory/state | Private repo always |
| Tokens, credentials | Never committed |
