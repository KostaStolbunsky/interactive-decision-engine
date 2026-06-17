# AGENTS.md

> Read this file first. Follow the startup protocol exactly. Do not preload context speculatively.
> Full protocol reference: `.ai/README.md`

---

## Build & test commands

ATDE is a documentation-first project — no runnable application yet.

| Task | Command |
|---|---|
| Install | N/A |
| Dev server | N/A |
| Type-check | N/A |
| Lint | N/A |
| Test (all) | N/A |
| Build | N/A |

> When code scaffold is added, update this table immediately.

---

## Startup — load in this order

1. `@.ai/context/project.md` — always
2. `@.ai/context/state.md` — always
3. `@.ai/context/trust.md` — if task is non-read-only or touches architecture, security, or CI/CD
4. `@.ai/context/conventions.md` — if task affects naming, schema, or docs structure
5. `@.ai/context/models.md` — if task requires significant generation or model selection matters
6. `.ai/skills/{name}/SKILL.md` — discover via frontmatter, load only the relevant skill

Stop loading as soon as you have enough to act. Never re-read a file already loaded this session.

---

## Rules

1. Never guess. Resolve unknowns from the documented source or ask.
2. Never invent files, APIs, fields, decisions, or completed work.
3. Prefer the smallest change that fully satisfies the task.
4. For multi-file tasks: state a plan before acting and wait for confirmation.
5. Do not widen scope without stating it explicitly and getting approval.
6. Verify outcomes with observable evidence. Do not claim completion without it.
7. If rules conflict, follow `trust.md`.
8. In long sessions: re-read `AGENTS.md` and `trust.md` after >20 exchanges or after any confusion. Commit at each logical milestone.

---

## Nested AGENTS.md

Subdirectories may contain a scoped `AGENTS.md`. Read the nearest one in addition to this file. Subdirectory rules add to root rules — they do not replace them.

---

## Session close

Before the last commit, follow the session close protocol in `@.ai/context/state.md`.

---

*Compatible with: Claude Code, Cursor, GitHub Copilot, Codex CLI, Google Jules, Gemini CLI, Aider, Cline, Perplexity Projects.*
*Aliases: create `CLAUDE.md` or `CURSOR.md` pointing to this file if your agent requires a specific filename.*
