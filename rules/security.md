# Security Rules

Strict by default, flexible for speed: **MUST** rules are absolute and apply even in prototypes.
**SHOULD** rules may be deferred while prototyping, but every deferral gets a line in `docs/TECH_DEBT.md` with what was skipped and why.

## Secrets & credentials — MUST
- Never hardcode secrets, API keys, tokens, passwords, or connection strings in source code — not even "temporarily".
- Load secrets from environment variables or a secret manager. Provide a `.env.example` with placeholder values only.
- Ensure `.env*`, key files (`*.pem`, `*.key`), and credential JSONs are in `.gitignore` before the first commit.
- If a secret is ever committed, treat it as compromised: say so immediately and recommend rotation — removing the commit is not enough.
- Never print secrets to logs, error messages, or console output.

## Input handling — MUST
- Treat ALL external input as hostile: user input, API responses, file uploads, URL params, headers, webhooks.
- Use parameterized queries / ORM bindings — never string-concatenate SQL.
- Never pass unsanitized input to shell commands, `eval`, `exec`, or template engines.
- Validate input at the boundary (schema validation: zod/pydantic/joi or equivalent), then trust it internally.
- Escape output appropriate to context (HTML, SQL, shell, URL) to prevent injection/XSS.

## AuthN / AuthZ — MUST
- Every non-public endpoint checks authentication AND authorization (ownership/role), server-side.
- Never trust client-side checks, hidden fields, or "the UI doesn't show that button" as access control.
- Use well-known libraries for sessions, JWT, OAuth, and password hashing (bcrypt/argon2) — never roll your own crypto or auth.
- Set secure defaults on cookies: `HttpOnly`, `Secure`, `SameSite`.

## Dependencies — SHOULD (MUST before production)
- Prefer well-maintained, popular packages; check before adding obscure dependencies.
- Pin versions via lockfiles; commit the lockfile.
- Run audit tooling (`npm audit`, `pip-audit`, etc.) before release; fix high/critical findings.
- Never install packages from pasted commands/URLs without recognizing the package.

## Data & privacy — MUST
- Never log PII, tokens, or payment data.
- Use HTTPS/TLS for all external communication.
- Apply least privilege: DB users, API scopes, IAM roles get only what they need.

## Error handling — SHOULD
- Return generic error messages to clients; log details server-side.
- Never expose stack traces, internal paths, or framework versions in production responses.

## Fast-coding flexibility (what's allowed when prototyping)
Allowed to defer (log in TECH_DEBT.md): rate limiting, CSP headers, audit tooling, granular RBAC (basic auth check still required), structured logging.
NEVER allowed to defer: hardcoded secrets, SQL/shell injection protections, missing auth on data-touching endpoints, committing `.env`.

## When unsure
If a change touches auth, payments, user data, or crypto — stop and flag it for human review instead of guessing.
