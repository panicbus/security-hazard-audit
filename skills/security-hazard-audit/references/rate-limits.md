# Rate limits, client IPs and live probes

## What needs a limit

- Every paid call: LLMs, embeddings, image generation, email, SMS, maps. Per-user and global, or a budget.
- Auth flows: sign-up, sign-in, magic links and codes, password reset. Note when the auth provider enforces these instead (Supabase Auth, Firebase Auth); if a CLI or MCP can read those settings, read them.
- Anything that sends email or SMS, creates public records, or lets one user affect another (invites, contact forms, queues).
- Lookups that could be swept in bulk (phone, email, code lookups).

## Common gaps

- **Counting after the call.** If cost is recorded only after a paid call returns, parallel bursts slip past. Cost should be reserved before the call.
- **In-memory stores.** A limiter that keeps counts in process memory resets on every deploy and is not shared across instances or serverless invocations. On serverless it is effectively no limit. It needs Redis, KV, a database, or the platform's limiter.
- **No spend cap.** Recommend a hard monthly spend or volume cap in each paid provider's console as a backstop.
- **Per-IP only.** Attackers rotate IPs cheaply. Sign-in, password reset and code checks also need a limit per account or per target email or phone (credential stuffing and code guessing come from many IPs). Endpoints that need a session should key on the user id, not the IP.
- **No size caps on paid calls.** A request limit does not cap cost if one request can send a huge prompt or ask for a huge output. Paid calls need a server-side maximum input length and a fixed `max_tokens` (or the equivalent for images, audio and email batch size). See `mass-assignment.md` for clients choosing the model.

## Client IP trust

Per-IP limits are only as good as the IP the server believes.

Find how the app derives the client IP:

| Framework | Setting |
|---|---|
| Fastify | `trustProxy` option |
| Express | `app.set('trust proxy', ...)` |
| Koa | `app.proxy` and `proxyIpHeader` |
| Hono, Next.js, edge functions | manual reads of `x-forwarded-for`, `x-real-ip` |
| express-rate-limit, @fastify/rate-limit | `keyGenerator` |

Red flags:

- `trustProxy: true` or `trust proxy` set to `true`: the framework uses the left-most `X-Forwarded-For` entry, which the caller controls.
- Code that splits `x-forwarded-for` and takes index `[0]`.

Whether this is exploitable depends on the host. If the host's edge replaces `X-Forwarded-For`, the spoofed value is thrown away. If it appends to it, every per-IP limit can be bypassed. Do not assume either way for a given host; confirm with a probe. Some hosts provide their own trusted header (Cloudflare `CF-Connecting-IP`, Fly `Fly-Client-IP`); keying on that is a good fix.

Fix: trust exactly the number of proxy hops the host adds (for example `trustProxy: 1`), or key on the host's trusted header, or on the right-most entry that the host appended.

### Reproduce locally first

When the project's framework and limiter are installed, build a tiny in-memory test with the same settings (Fastify `app.inject`, supertest for Express) and a limit of 2. Send 6 requests with different fake `X-Forwarded-For` values and 4 honest ones. If the fake ones all pass and the honest ones hit 429, the code-level bypass is proven. This needs no network and changes no files in the project (write the test in a temp directory).

A test file outside the project will not find the project's `node_modules` on its own. Load the project's own copies with `createRequire`:

```js
import { createRequire } from 'node:module';
const require = createRequire('/abs/path/to/project/package.json');
const express = require('express');
const rateLimit = require('express-rate-limit');
```

Use `require.resolve` and dynamic `import()` for ESM-only packages. If the framework or limiter is not installed, skip the reproduction and say so rather than installing anything.

## Live probes

Live probes confirm what the host actually does. They are the only step that needs the user's approval. The same rules cover the database read probes in `supabase.md` and `firebase.md`. Fetching public pages, scripts and source maps (see `secrets.md`) is not a probe.

Every probe must:

- hit only endpoints that do not create records, send email or SMS, charge money, or change state (lookups, status checks, public GETs);
- use obvious test values (`+15555550100`, `test@example.com`, `203.0.113.x` for fake IPs), never real user data or found secrets;
- send about 15 requests at most, one at a time;
- stop at the first 429 once it has shown what it needed.

If a finding could only be confirmed with a request that writes or sends something, do not probe it. Give the user the command instead.

### IP spoof probe template

Pick the public endpoint with the lowest per-IP limit that does not write anything.

```bash
for i in $(seq 1 12); do
  curl -s -o /dev/null -w '%{http_code} ' -X POST "https://<api>/<lookup-endpoint>" \
    -H 'content-type: application/json' \
    -H "X-Forwarded-For: 203.0.113.$i" \
    -d '<harmless test body>'
done; echo
```

Read the result: if requests keep returning 2xx past the endpoint's limit, the bypass is **Confirmed**. If a 429 appears at the limit, the host replaces the header and the finding is **Disproved**. Note that the probe itself used up some of your own IP's quota for a few minutes.
