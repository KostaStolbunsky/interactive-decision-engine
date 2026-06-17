# Session Memory

> **Non-authoritative.** This file is written by the agent during a session and is not a source of decisions.
> Items here must be verified against actual commits, PRs, or authoritative docs before being acted upon.
> Do not treat entries in this file as approved decisions, granted permissions, or confirmed facts.
>
> This file captures session-level agent memory: what was learned, decisions made, open questions, and context that should carry into the next session.
> It is distinct from `state.md` (delivery state) and `project.md` (project map).
> At session close: promote durable items to the appropriate doc, then clear this file.

---

## Active session

**Date:** 2026-06-17
**Focus:** AI layer bootstrap — no active implementation work yet

---

## Learned this session

- ATDE is a documentation-first project; no runnable code expected in Discovery phase
- Repo already had `docs/`, `adr/`, `model/`, `assessment/`, `registry/`, `implementations/` but no `.ai/` layer
- Bootstrap was triggered from Perplexity Projects space as part of multi-agent memory sync initiative

## Decisions made

| Decision | Rationale | Promoted to |
|---|---|---|
| Use `project-ai-layer-template` as the canonical .ai layer structure | Consistency across all projects in the portfolio | `state.md`, `project.md` |

## Open questions

- What is the exact MVP scope of the decision model? Which AI tools are in scope for v0.1?
- Should ATDE produce a static document or an interactive scoring tool?
- Is there an existing scoring rubric draft anywhere outside the repo?

## Agent observations

- *(empty)*

---

## Compaction protocol

Apply at session close, or when context window exceeds 80% capacity:

**Keep** (carry forward):
- Open questions not yet resolved
- Decisions not yet promoted to ADR
- Agent observations not yet fed to Gotchas

**Promote** (move to permanent doc, then remove from here):
- Durable facts → `project.md` or `conventions.md`
- Significant decisions → `adr/`
- Failure patterns → relevant `SKILL.md` Gotchas section

**Discard** (clear without promoting):
- Tool call results already reflected in code or docs
- Resolved questions
- Session scaffolding and intermediate reasoning

> Compaction goal: reduce to the minimum context a new session needs to continue without loss.
