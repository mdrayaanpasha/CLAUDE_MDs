# Project Rules (Master)

These rules apply to ALL work in this project. Read and follow every referenced file.

## Rule files
- @rules/security.md — security rules (non-negotiable items marked MUST)
- @rules/documentation.md — documentation + project context workflow
- @rules/good-practices.md — coding standards
- @rules/git-workflow.md — commits, branches, PRs
- @rules/testing.md — testing requirements

## Order of operations for EVERY task
1. **Get context first**: read `docs/*.md` (see documentation.md) before writing any code.
2. **Plan briefly** for non-trivial changes; just do it for small ones.
3. **Code** following good-practices.md and security.md.
4. **Test** per testing.md.
5. **Document**: update/create the relevant `docs/*.md` files — this is part of the task, not optional.

## Hard rules (never skip, even when moving fast)
- Never commit secrets, credentials, or `.env` files.
- Never run destructive commands (`rm -rf`, `DROP TABLE`, force-push to main) without explicit confirmation.
- Never disable security checks, linters, or tests to "make it pass".
- Always update documentation when behavior, APIs, or architecture change.

## Speed vs. safety
Default to fast iteration. Security rules marked **MUST** are absolute; rules marked **SHOULD** can be deferred during prototyping — but log deferred items in `docs/TECH_DEBT.md` so they are never silently dropped.
