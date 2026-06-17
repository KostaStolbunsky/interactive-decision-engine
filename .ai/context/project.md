# Project Context

> Read this file after `AGENTS.md` — it is step 1 of the startup protocol.
> After reading this file, load `.ai/context/state.md` and `.ai/context/trust.md` before acting.

## Purpose

ATDE (AI Toolchain Decision Engine) is a structured framework for evaluating and selecting AI coding tools, agents, and orchestration layers. It solves the problem of making consistent, evidence-based toolchain decisions across multiple AI-assisted projects rather than relying on ad-hoc choices or vendor marketing.

Target audience: engineering leads and architects managing multi-project AI-assisted development workflows.

## Document map

Authoritative documentation lives here. Read the relevant document before acting in its domain.

| Document | Path | Purpose |
|---|---|---|
| Project overview | `docs/` | High-level context on what we are building and why |
| Decision records | `adr/` | Architectural Decision Records — final until superseded |
| Decision model | `model/` | Scoring model, criteria, weights |
| Tool assessments | `assessment/` | Per-tool evaluation results |
| Tool registry | `registry/` | Canonical list of evaluated tools |
| Implementations | `implementations/` | Reference integration patterns |
| Current state | `.ai/context/state.md` | Active phase, what is done, next steps |
| Agent boundaries | `.ai/context/trust.md` | Authority, autonomy, stop conditions |
| Conventions | `.ai/context/conventions.md` | Naming, structure, doc formatting rules |

## Working assumption

This project is documentation-first. There is no runnable application — the deliverable is a decision framework, scoring model, and populated registry.

If two documents disagree, do not guess which is correct.
Identify the conflict and resolve it using `.ai/context/trust.md`.
