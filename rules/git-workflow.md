# Git Workflow

## Commits
- Small, atomic commits: one logical change per commit. Code + its tests + its doc updates together.
- Conventional commit format: `type(scope): summary`
  - Types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `perf`, `security`
  - Example: `feat(auth): add session refresh endpoint`
- Summary in imperative mood, ≤72 chars. Body explains WHY when non-obvious.
- Never commit: secrets, `.env`, build artifacts, `node_modules`, large binaries, editor junk. Check `git status` before committing.

## Branches
- Never commit directly to `main`/`master` — always branch: `feat/<name>`, `fix/<name>`, `chore/<name>`.
- Keep branches short-lived; rebase/merge from main frequently to avoid drift.

## Safety — MUST
- Never force-push to shared branches (`main`, `develop`, anything with open PRs).
- Never rewrite published history without explicit confirmation.
- Never run `git reset --hard`, `git clean -fd`, or branch deletion on work that isn't backed up, without confirmation.
- Review the actual diff (`git diff --staged`) before every commit — know exactly what's going in.

## Pull requests
- PR description: what changed, why, how it was tested, any deferred items (link `docs/TECH_DEBT.md`).
- PRs should be reviewable in one sitting; split big work.
- All tests green before requesting review.

## Before pushing
1. Tests pass locally.
2. Lint/format clean.
3. Docs updated (see documentation.md).
4. No secrets in the diff.
