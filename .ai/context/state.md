# Project State

> **Agents: read `AGENTS.md` first — it defines the startup protocol.**
> Read `.ai/context/trust.md` before acting — it defines boundaries, autonomy, and stop conditions.
> This file tracks delivery state: phase, milestones, progress, and next steps.
> For session-level memory (what was learned, open questions, decisions made this session), see `memory.md`.
> Update this file at the end of every session — see session close protocol below.

---

## Current status

**Phase:** Discovery
**Stage:** Repo structured — AI layer bootstrapped
**Last updated:** 2026-06-17

---

## What is ready

- [x] Repo created and structured: `docs/`, `adr/`, `model/`, `assessment/`, `registry/`, `implementations/`
- [x] `README.md` and `CONTRIBUTING.md` present
- [x] AI layer bootstrapped from `project-ai-layer-template`
- [x] `AGENTS.md`, `CLAUDE.md`, `.ai/context/` full set created

## What does not exist yet

- [ ] MVP scope definition (decision model boundaries, out-of-scope criteria)
- [ ] First ADR — `adr/ADR-001-decision-model-structure.md`
- [ ] Decision model v0.1 — scoring criteria, weights, evaluation rubric
- [ ] Tool registry seed — initial list of tools to evaluate
- [ ] First tool assessment
- [ ] `docs/core/` — Project-Overview.md, Architecture.md, Governance.md
- [ ] `.ai/context/conventions.md` — filled with ATDE-specific naming rules
- [ ] Project-specific skills under `.ai/skills/`

## Immediate next steps (in order)

1. Define MVP scope — what decisions does ATDE cover, what is explicitly out of scope
2. Write `adr/ADR-001-decision-model-structure.md` — structure and format of the decision model
3. Draft `model/decision-model-v0.1.md` — criteria, weights, scoring rubric
4. Seed `registry/` with initial tool list

---

## Session log

### 2026-06-17 — AI layer bootstrapped

**Done:**
- Identified gap: ATDE repo existed without `.ai/` context layer
- Bootstrapped full `.ai/context/` structure from `project-ai-layer-template`
- Created `AGENTS.md`, `CLAUDE.md`, `.ai/README.md`, and all 5 context files

**Carried forward:**
- MVP scope definition is the next blocking step before any model work

---

## Session close protocol

Before your last commit this session (see also `AGENTS.md` and `.ai/context/trust.md`):

- [ ] Move completed items from "What does not exist yet" → "What is ready"
- [ ] Remove completed steps from "Immediate next steps", add new ones if known
- [ ] Add entry to "Session log"
- [ ] Update `Last updated` date
- [ ] Flush session memory: review `memory.md`, promote durable decisions to the relevant doc, clear the rest
- [ ] Commit as `chore(state): update project state YYYY-MM-DD`

> ⚠️ Do not end the session without updating this file.
