---
name: security-review-frontend
description: 'Security review of React/TypeScript frontend code (XSS, injection, secrets, deps). Triggers on: security review, security audit, check for vulnerabilities, XSS, insecure, sanitize, secrets in code, dependency audit, review this component for security, frontend security, safe to ship.'
---

# Security Review — Frontend (React/TS + Tailwind)

Read-only review. Report findings ranked by severity; never block on style.

## Checklist (in order)

1. **XSS**: `dangerouslySetInnerHTML`, `innerHTML`, `document.write`, `eval`,
   `new Function`, template strings into `href` (`javascript:`), unescaped
   user input in rendered text. Prefer React text nodes; if HTML is required,
   sanitize with DOMPurify and allowlist tags.
2. **Injection into IPC/native**: in Tauri apps, any string that reaches
   `invoke()` command args, `shell.open`, `fs` paths, or `eval`-side Rust.
   Paths must be canonicalized and constrained; commands must validate args
   server-side (see tauri-secure-bridge).
3. **Secrets**: scan for keys, tokens, passwords, cookies in source, env files
   committed, `ANTHROPIC_AUTH_TOKEN`-like strings, hardcoded URLs with creds.
   Secrets go in env/secret store, never in the repo. If found: report, do not
   print the value.
4. **Auth/state**: tokens in localStorage (XSS-readable) vs httpOnly cookies;
   session expiry; sensitive data in Redux/context persisted to disk.
5. **Deps**: `npm audit --production` (or `bun audit`); check for known CVEs in
   top 10 deps; flag anything EOL.
6. **Network**: `fetch`/axios to user-controlled URLs (SSRF), missing
   `Content-Security-Policy`, `postMessage` without origin check, WebSocket
   without wss.

## Output format

```
## Security review: <file/feature>
- [CRITICAL|HIGH|MED|LOW] <file:line> — <issue> — fix: <one line>
Verdict: ship / fix-first / needs-work (counts by severity)
```

## Rules

- Read the actual code before claiming a finding; cite line numbers.
- No finding without a concrete fix.
- If the codebase has no tests, say so once; do not repeat per finding.
