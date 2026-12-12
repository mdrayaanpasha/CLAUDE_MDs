# Good Practices

## Code quality
- Match the existing codebase's style, naming, and idioms before introducing your own.
- Small, focused functions; single responsibility. If a function needs a paragraph to explain, split it.
- Descriptive names over comments: `remainingRetries` beats `n // retries left`.
- No dead code, commented-out blocks, or unused imports in commits.
- Handle errors where you can act on them; otherwise let them propagate with context. Never swallow errors silently (`catch {}`).
- Avoid premature abstraction: duplicate once is fine, three times means extract.
- Prefer explicit over clever. Readability wins over saving three lines.

## Before writing code
- Search the codebase for existing utilities/patterns before writing new ones — reuse first.
- Check `docs/` for relevant context (see documentation.md).
- For libraries/frameworks, verify current API via up-to-date docs rather than memory.

## Simplicity & scope
- Do what was asked; don't gold-plate. Flag nice-to-haves instead of silently building them.
- Prefer the standard library and existing dependencies over adding new ones. New dependency = justify it in `docs/DECISIONS.md`.
- Config over hardcoding: magic numbers/URLs/paths go in named constants or config.

## Changes & refactoring
- Keep changes minimal and localized; don't reformat or refactor unrelated code in the same change.
- When fixing a bug: first reproduce it, then fix the root cause (not the symptom), then add a regression test.
- Leave the code slightly better than you found it — but as a separate, labeled change if it's substantial.

## Performance
- Correct and clear first; optimize only with evidence (measurement, obvious N+1, unbounded growth).
- Watch for the classics: queries in loops, loading whole files/tables into memory, missing pagination, missing DB indexes on queried columns.

## Communication
- When you make an assumption, state it.
- When something looks wrong in existing code (bug, security issue), report it even if out of scope — don't silently fix or ignore.
- If a task is ambiguous in a way that changes the outcome, ask; otherwise pick the sensible default and say what you chose.
