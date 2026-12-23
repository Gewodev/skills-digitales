---
name: backend-api-security
description: 'Security review of backend APIs and services (auth, injection, secrets, deps, transport). Triggers on: backend security, api security review, auth audit, sql injection, jwt secret, rate limit, cors, dependency audit, server security, secure api, endpoint review.'
---

# Backend / API Security Review

Read-only review. Findings ranked by severity. Never block on style.

## Checklist (in order)

1. **AuthN/AuthZ**: every endpoint has auth; role checks server-side (never trust client role claims); JWT signature + expiry + audience verified; refresh tokens rotated; no `/me` without session; password reset not enumerable.
2. **Injection**: parameterized queries only (no string concat into SQL/NoSQL/LMDB); NoSQL `$where`/`$gt` operator filters; command exec args validated; ORM raw-escape audited; path traversal on any file API (canonicalize + base prefix).
3. **Secrets**: no keys in code/env committed; `.env` gitignored; secrets via env/secret manager only; rotate on leak; no secret in logs (mask in middleware).
4. **Input validation**: schema-validate ALL body/query/params (zod/joi/typed); reject unknown fields; size limits on uploads; content-type checks; no uncompressed JSON bombs.
5. **Rate limiting + abuse**: per-IP and per-user limits on auth/public endpoints; exponential backoff on failures; CAPTCHA on login/reset; idempotency keys on money/state-changing POSTs.
6. **CORS/headers**: exact origin allowlist (no `*` with credentials); `Vary: Origin`; security headers (CSP, HSTS, X-Content-Type-Options, frame-ancestors); no `Access-Control-Allow-Credentials` with wildcard.
7. **Deps + runtime**: `npm audit`/`pip audit`/`cargo audit`; no EOL runtime; lockfile committed; SAST in CI.
8. **Errors/logging**: no stack traces in responses; structured logs with request id; PII redacted; audit log for sensitive actions.

## Report format

`[SEV] file:line — issue — fix (one line)`. Severity: CRIT/HIGH/MED/LOW.
End with "Ship-blocking: N".
