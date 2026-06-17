# Model Selection Guide

> Load this file only when the task requires significant generation, model selection matters, or you are choosing between agents.
> This file is project-specific guidance — not a general model comparison.

---

## ATDE context

ATDE is documentation-first. Most agent tasks are:
- Reading and synthesizing existing content
- Drafting structured Markdown documents (ADRs, assessments, model files)
- Comparing tools against a scoring rubric

No code generation, no database operations, no build pipelines.

---

## Model selection matrix

| Task type | Recommended model tier | Notes |
|---|---|---|
| Reading files, structure exploration | Lightweight (e.g. Haiku, mini) | Fast, cheap, sufficient |
| Drafting ADRs and assessments | Mid-tier (e.g. Sonnet, GPT-4o-mini) | Good reasoning, structured output |
| Decision model design, scoring rubric | High-tier (e.g. Sonnet 3.7, GPT-4o) | Requires nuanced trade-off analysis |
| Comparing 5+ tools across criteria | High-tier | Complex comparative reasoning |
| State and memory updates | Lightweight | Mechanical updates |

---

## Rules

- Do not default to the most capable model for every task.
- Use the lightest model that can produce a correct, complete result.
- If the output quality is poor, escalate to the next tier — document the escalation in `memory.md`.
