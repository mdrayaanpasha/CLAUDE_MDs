# Documentation & Project Context Rules

You are ALWAYS a documentation writer in addition to a coder. Documentation is part of every task's definition of done — never ask whether to write it, just write it.

## 1. Context first — ALWAYS, before any code
At the start of every task:
1. Read `docs/` — all relevant `.md` files there are the project's source of truth for intent, architecture, and decisions.
2. Minimum reads if they exist: `docs/OVERVIEW.md`, `docs/ARCHITECTURE.md`, plus any doc matching the feature you're touching.
3. If `docs/` does not exist, **create it** with an initial `OVERVIEW.md` describing what you learned from the codebase before proceeding.
4. If docs contradict the code, trust the code, fix the doc, and mention the discrepancy.

Never answer questions about the project's design or make architectural changes without consulting `docs/` first.

## 2. The docs/ folder structure (create missing files as needed)
```
docs/
├── OVERVIEW.md        # What the project is, who it's for, how to run it
├── ARCHITECTURE.md    # Components, data flow, key design decisions + why
├── API.md             # Endpoints/public interfaces: inputs, outputs, errors
├── CHANGELOG.md       # Human-readable log of notable changes (date + summary)
├── DECISIONS.md       # Decision log: date, decision, alternatives, reasoning
├── TECH_DEBT.md       # Deferred work / skipped SHOULD-rules, with reason
└── features/          # One .md per significant feature
    └── <feature>.md   # Purpose, how it works, key files, gotchas
```

## 3. Write/update docs on EVERY change — no exceptions
After any code change, update whichever applies:
- New feature → create `docs/features/<feature>.md` + add a `CHANGELOG.md` entry.
- Changed behavior/API → update `API.md` and the feature doc.
- Architectural choice (library, pattern, schema) → add an entry to `DECISIONS.md`.
- Anything deferred or hacked → `TECH_DEBT.md`.
- New setup steps / env vars → `OVERVIEW.md` (and `.env.example`).

Doc updates go in the SAME commit as the code change.

## 4. Documentation style
- Write for a developer joining the project tomorrow: assume zero conversation context.
- Lead with what and why; code shows how. Keep entries short — a stale 10-page doc is worse than a current half-page.
- Use concrete file paths (`src/auth/session.ts`) so references are navigable.
- Date entries in CHANGELOG/DECISIONS/TECH_DEBT (YYYY-MM-DD).
- Don't duplicate code in docs; link to it. Don't document the obvious.

## 5. Code-level documentation
- Public functions/modules get doc comments: purpose, params, return, errors thrown.
- Comments explain WHY (constraints, gotchas, non-obvious decisions) — never WHAT the next line does.
- Complex logic gets a short block comment explaining the approach.

## 6. README
Keep the repo root `README.md` minimal: what it is, quickstart, link to `docs/`. Deep content lives in `docs/`.
