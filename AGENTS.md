# sample-list — project instructions (shared by all AIs)

> **Read by Claude, Codex and other AIs together.** Claude's `CLAUDE.md` pulls this file in (`@AGENTS.md`). **Write rules only here** — rules written in `CLAUDE.md` are invisible to other AIs.

## What this is

Sample list — public page where customers upload photos (GitHub Pages `bravo8workroom.github.io/sample-list` + Supabase). ⚠ Public repository — personal data and keys are absolutely forbidden.

## Read first (in order, only what you need)

| Order | File | When |
|---|---|---|
| 1 | `~\.claude\CLAUDE.md` — global rules. **§0-0 is the translation table for other AIs** (how to substitute for skills, workers, hooks) | Always (Codex is routed there by `~\.codex\AGENTS.md`) |
| 2 | `~\vault-workspace\WORKSPACE_MASTER.md` **§1-2 ④** — this project's entry point, stack, pitfalls | When first entering the project |
| 3 | `~\vault-workspace\handoff\INDEX.md` top call-name table — how far we got | When resuming. **Open only one handoff note at a time** |
| 4 | `~\vault-workspace\부품서랍\_INDEX.md` front part (Read map) only | Only when building UI/screens |

## This project's skills (staff seats)

None. Find the 32 global skills in `~\vault-workspace\스킬목록.md`, read the `SKILL.md`, and follow it. Codex can call them as `$이름` (installed in `~\.agents\skills`).

## ⚠ Supabase egress limit

It shares the same organization as the Roadmap, so the free 5GB is used together — the next time it is exceeded, it is blocked immediately. Before writing code that repeatedly downloads photos or the name list, read pitfall 20 in `C:\projects\로드맵\AGENTS.md` (owner 2026-10-22).

## Sync and shipping

Automatic — pushed to the warehouse (Naver Box git, remote `box`) every 10 minutes and pulled at boot. **Do not touch it.** When you must push manually, follow the `shipout` skill procedure exactly. Commit messages are in Korean.
