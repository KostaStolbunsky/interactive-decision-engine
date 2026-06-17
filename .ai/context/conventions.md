# Conventions

> This file defines documentation and naming conventions for ATDE.
> Read `AGENTS.md` first.
> Read `.ai/context/trust.md` for behavioural boundaries and escalation rules.

---

## Hard rules

- **Never add a tool to the registry without a corresponding assessment file.**
- **Never mark an ADR as superseded without creating the superseding ADR first.**
- **Prefer the smallest change that fully satisfies the task.**

---

## Naming

| Artifact | Pattern | Example |
|---|---|---|
| ADR | `adr/ADR-NNN-short-title.md` | `adr/ADR-001-decision-model-structure.md` |
| Assessment | `assessment/{tool-name}.md` | `assessment/claude-code.md` |
| Registry entry | `registry/{tool-name}.md` or row in `registry/index.md` | `registry/index.md` |
| Model version | `model/decision-model-vN.N.md` | `model/decision-model-v0.1.md` |
| Implementation | `implementations/{pattern-name}/` | `implementations/claude-code-cursor/` |

---

## Directory ownership

| Directory | Owner | Notes |
|---|---|---|
| `adr/` | Human + agent (PR required) | ADRs are immutable once merged |
| `model/` | Human + agent (PR required) | Model changes need explicit approval |
| `assessment/` | Agent (can draft, human approves merge) | One file per tool |
| `registry/` | Agent (can draft, human approves merge) | Index must stay consistent with assessments |
| `implementations/` | Agent (can draft, human approves merge) | Reference patterns only |
| `docs/` | Agent (can draft, human approves merge) | Core docs |
| `.ai/` | Agent (free to update) | Context layer |

---

## Commit format

```
<type>(<scope>): <short description>

Types: feat | fix | docs | model | adr | assessment | registry | chore

Examples:
adr: add ADR-001 decision model structure
model: draft decision-model-v0.1 scoring criteria
assessment: add claude-code initial assessment
registry: seed tool registry with v0.1 entries
chore(state): update project state 2026-06-17
```

---

## PR rules

- Every PR that touches `model/` or `adr/` requires explicit human review before merge.
- No PR merges without a passing description of what changed and why.
