# .ai — AI Context Layer

This directory contains all context files required for AI agents to work on this project.

## Structure

```
.ai/
├── context/
│   ├── project.md      — Project map: purpose, document map, working assumptions
│   ├── state.md        — Delivery state: phase, milestones, progress, next steps
│   ├── memory.md       — Session memory: learned, decisions, open questions
│   ├── trust.md        — Authority, autonomy matrix, stop conditions, security rules
│   ├── conventions.md  — Naming, structure, commit format, PR rules
│   └── models.md       — Model selection guide for this project
└── skills/             — Project-specific skills (add as needed)
```

## Startup protocol

1. Read `AGENTS.md` (repo root) — contains startup order and rules.
2. Load files per the startup order defined in `AGENTS.md`.
3. Read `trust.md` before taking any non-read-only action.

## Session close protocol

See `.ai/context/state.md` → Session close protocol section.

## Source of truth

Files in `.ai/context/` are agent-writable context. They are not the source of truth for product decisions — `docs/` and `adr/` are.
