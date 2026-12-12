# CLAUDE_MDs — Reusable Claude Code Rule Files

A drop-in set of `CLAUDE.md` rules for any project: strict-but-flexible security, always-on documentation, context-first workflow, good practices, git hygiene, and testing standards.

## Files

| File | Purpose |
|------|---------|
| `CLAUDE.md` | Master file — order of operations, hard rules, references the rest |
| `rules/security.md` | Security rules. MUST = absolute, SHOULD = deferrable with a TECH_DEBT.md entry |
| `rules/documentation.md` | Always write docs; always read `docs/*.md` for context before coding |
| `rules/good-practices.md` | Code quality, simplicity, scope discipline |
| `rules/git-workflow.md` | Commits, branches, PR safety |
| `rules/testing.md` | What to test, test quality, prototyping flexibility |

## How to use

**Per project** — copy everything into the project root:
```bash
cp -r ~/Projects/CLAUDE_MDs/CLAUDE.md ~/Projects/CLAUDE_MDs/rules <your-project>/
```
Claude Code reads `CLAUDE.md` automatically; the `@rules/...` references pull in the rest.

**Globally** — merge the contents into `~/.claude/CLAUDE.md` to apply to every project (keep it lean; global context loads on every session).

**Already have a CLAUDE.md?** Add one line to it:
```markdown
Follow all rules in @rules/security.md, @rules/documentation.md, @rules/good-practices.md, @rules/git-workflow.md, @rules/testing.md
```

## Design philosophy
- **MUST vs SHOULD**: MUST rules never bend. SHOULD rules bend during prototyping but every deferral is logged in `docs/TECH_DEBT.md` — fast coding without silent corner-cutting.
- **Docs as source of truth**: the `docs/` folder is read before every task and updated with every change, so context survives across sessions.
- **Small files over one giant file**: edit one concern without touching the rest; drop files you don't want.
