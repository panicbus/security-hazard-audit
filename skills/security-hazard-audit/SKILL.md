---
name: security-hazard-audit
description: Find, confirm and fix the five holes that most often sink small web apps (leaked keys, open routes, open database rules, missing rate limits, mass assignment). Use for "is my app secure?" or a security check before going live.
---

# Security hazard audit

Check a web app for five hazards, confirm what you find, give a short report, and offer to fix it. The user should have to answer at most one question before the report and one after it.

1. Secret keys exposed in the browser
2. Routes with no auth check
3. Database or storage rules turned off or wide open
4. Rate limits missing or bypassable
5. Mass assignment (clients setting fields they should not)

## Rules

- Only audit an app the user owns or is allowed to test.
- Change nothing during the audit: no edits, commits, branches, dependency installs in the project, or writes to any database, bucket, deploy target or provider account.
- Never print a secret in full. Show type, file:line and a redacted form (`sk-a...9fQ2`). Never send a found secret anywhere or use it.
- A leaked secret is fixed by rotating it at the provider. Removing it from code or history is not enough.
- Do everything you can without asking. Never list something as "needs a human" if a tool you have could check it.

## Steps

### 1. Scope

From the repo, note the frontend, backend, data layer, hosting (and whether the API sits behind a proxy), live URLs (check `vercel.json`, `netlify.toml`, `render.yaml`, `fly.toml`, README, env examples, CORS config), paid APIs, and which provider CLIs or MCP connections are available. Then read only the reference files that match:

- Always: `references/secrets.md`, `references/rate-limits.md`
- Supabase or Postgres: `references/supabase.md`
- Firebase: `references/firebase.md`

Skip checks that do not apply and say so in one line.

### 2. Check automatically

Run these without asking. They are read-only.

1. **Secrets.** Client-exposed env vars, secret-shaped strings, committed `.env` files, a secret scanner over full git history, the built bundle, and the live bundle and `.map` files if a URL is known. Details in `references/secrets.md`.
2. **Auth.** List every endpoint (API routes, server actions, handlers, edge and backend functions, webhooks). Each must take identity from the server-side session or a verified token, never from a client-sent user id, or be intentionally public and return nothing private. Check middleware matchers actually cover `/api` and server actions, ids are checked against the caller (IDOR), debug, seed and admin routes are gone or gated in production, webhooks verify signatures, and OAuth `state` is single-use.
3. **Database and storage rules.** Use the matching reference. When a provider CLI or MCP is connected, check the live project, not just migrations.
4. **Rate limits.** Paid calls and abusable endpoints are limited, the limiter is shared across instances, and the client IP cannot be faked. Details in `references/rate-limits.md`. Reproduce an IP bypass locally (in memory, no network) when you can.
5. **Mass assignment.** Every create and update validates an explicit field list. No client path can set `role`, `admin`, `plan`, `credits`, `balance`, `verified`, `ownerId` or similar. Unbounded strings that reach emails or other users' screens get length limits.

### 3. Ask once, then confirm live

Collect every finding that depends on live behavior (proxy header handling, deployed limits, live config you could not read). Draft probes that follow the rules in `references/rate-limits.md` under "Live probes": no writes, test values only, about 15 requests each at most.

Ask a single question that covers everything you need: the probes (URL, method, headers, count, why each is safe) plus anything missing, such as the live API URL or which Supabase project to read. Run the probes only after a clear yes. If the answer is no, or nobody is there to answer, skip the probes and put the exact commands in the details.

Mark each finding **Confirmed** (probe, local reproduction, or live config), **Likely** (clear from code, deployment unverified), or **Disproved** (downgrade to safe).

### 4. Short report

Keep it to one screen. Use exactly this shape:

```
**Verdict:** One sentence. Is the app in danger, and what's the first fix.

| | Finding | Status | Fix |
|---|---|---|---|
| 🔴 | Rate limits bypassable with a fake IP header | Serious, confirmed | Trust 1 proxy hop (app.ts:35) |
| 🟡 | Logo bucket accepts any file type | Minor | Set MIME and size limits |
| 🟢 | Secrets, auth, database rules, mass assignment | Safe | None |

**You'll need to:** (only if something truly needs a person, such as rotating a key or a dashboard setting no tool could reach; at most three lines)

Want me to fix 1 and 2? Say "details" for the full write-up.
```

Severity: 🔴 Serious means an anonymous or ordinary user can read others' data, act as someone else, gain privileges, or run up real cost now, or a live secret is exposed. 🟡 Minor means a real weakness with limited impact or unusual conditions. Group every safe hazard into one 🟢 row. Order rows by severity.

Do not add sections, stack summaries, or explanations to the short report.

### 5. Details, on request

If the user says "details", give for each 🔴 and 🟡: what is wrong (file:line), how it could be abused, the evidence (probe output or reproduction), and the fix as a short snippet. Then list any probes you skipped with their exact commands.

### 6. Fix, on request

If the user says yes to fixes, apply the smallest change that closes each hole, then run the project's typecheck, lint and tests if they exist. Show a short summary of what changed. Do not commit, push or deploy unless asked. For leaked secrets, remove them from code but remind the user the key must still be rotated at the provider.
