# Security Hazard Audit

A Claude skill that checks your web app for the five mistakes that most often get small apps hacked or billed into the ground, confirms what it finds, and offers to fix it.

1. **Secret API keys exposed in the browser.** Also checks git history, committed `.env` files, config that bundles private variables, the live site, public source maps, downloadable `.env` and `.git` files, and login tokens leaking into analytics.
2. **Routes with no auth check.** Also checks server actions and backend functions, swapping an ID to see someone else's data, middleware that can be skipped, leftover debug and admin routes, unverified webhooks, and loose CORS.
3. **Database or storage rules turned off.** Also checks whether your public key can read private tables, upload limits on file storage, and whether email confirmation is off.
4. **No rate limits.** Also checks for limits bypassed with a fake IP, limits that reset on every deploy, sign-in limits that only count IPs, AI calls with no size cap, and missing spend caps.
5. **Users can set their own role.** Also checks for users picking an expensive AI model and unlimited text that ends up in your emails.

Ask Claude **"Is my app secure?"** in your repo. You get a one-screen report, and one more "yes" gets the fixes.

## Install

### Claude Code

```text
/plugin marketplace add panicbus/security-hazard-audit
/plugin install panicbus@panicbus
```

### Claude.ai and the Claude desktop app

Download `security-hazard-audit.zip` from [Releases](https://github.com/panicbus/security-hazard-audit/releases) and upload it in Claude's Skills settings.

### Manual

Copy `skills/security-hazard-audit` into `~/.claude/skills/`.

## Use it

In your project, ask:

> Is my app secure?

or run `/panicbus:security-hazard-audit`.

What happens:

1. **It checks on its own.** Code, git history, the built bundle, the live bundle, and your live Supabase project if the Supabase MCP or CLI is connected. Nothing is changed.
2. **It asks once.** If a finding depends on how your live app behaves (like whether your host lets callers fake their IP), it shows you a few harmless requests it wants to send and waits for a yes.
3. **You get a one-screen report.** Red, yellow, green, with the fix for each.
4. **It offers the fixes.** Say yes and it makes the smallest change that closes each hole, then runs your tests. It never commits or deploys on its own.

Say "details" any time for the full write-up with evidence and code.

## What a report looks like

The real report from the [demo app](https://github.com/panicbus/hazard-demo):

**Verdict:** Not safe to go live. Anyone can read every note, and any user can make themselves admin.

| # | | Finding | Status | Fix |
|---|---|---|---|---|
| 1 | 🔴 | Anyone can read every user's notes | Serious, confirmed | Owner check in the `notes` policy and in `GET /api/notes` |
| 2 | 🔴 | Users can make themselves admin or give themselves credits | Serious, confirmed | Whitelist fields in `PATCH /api/profile`; revoke update on `role` and `credits` |
| 3 | 🔴 | OpenAI key exposed in the browser | Serious, confirmed | Move the call behind `/api/summarize` |
| 4 | 🔴 | Admin reset route has no auth | Serious, confirmed | Remove it or require an admin |
| 5 | 🔴 | Rate limits skippable with a fake IP | Serious, confirmed | `trust proxy` set to the real hop count; limit `/api/summarize` |

**You'll need to:** rotate the OpenAI key at the provider.

Want me to fix all 5? Say "details" for the full write-up.

The rate-limit finding was reproduced in memory: 6 of 6 requests with fake `X-Forwarded-For` headers got through a limit of 2, while honest requests were blocked after 2.

## Try it on the demo

[hazard-demo](https://github.com/panicbus/hazard-demo) is a tiny app with all five hazards planted in it. Clone it, open it in Claude Code, and ask "Is my app secure?"

<details>
<summary>Answer key (spoilers)</summary>

1. **Secrets:** an OpenAI key in a committed `web/.env` with a `VITE_` prefix, called straight from the browser.
2. **Auth:** `GET /api/notes` trusts a `userId` from the query string, and `POST /api/admin/reset` has no auth at all.
3. **Database rules:** the `notes` policy is `USING (true)`, so anyone with the public anon key can read every note.
4. **Rate limits:** `trust proxy` is `true`, so the lookup limit can be skipped with a fake `X-Forwarded-For`, and `/api/summarize` calls OpenAI with no limit.
5. **Mass assignment:** `PATCH /api/profile` writes `req.body` straight to the database, and the "update own profile" RLS policy lets users set their own `role` and `credits` from the browser too.

</details>

## Supported stacks

Works on any web codebase. It goes deepest on Vite, Next.js, Create React App, Expo, SvelteKit and Nuxt frontends; Express, Fastify, Hono, Next.js API routes and server actions; and Supabase, Firebase, Convex, Prisma, Drizzle, plain Postgres, MongoDB, PocketBase and Appwrite backends. It reads live config when the Supabase or Firebase MCP or CLI is connected.

## Safety

- The audit is read-only. It changes nothing until you say yes to fixes, and database fixes are written as migration or rules files, not applied to your live project unless you ask.
- Found secrets are always redacted (`sk-a...9fQ2`) and never sent anywhere, not even to the provider to check whether they work.
- Apart from fetching your public pages and scripts, live requests only go out after you approve them, never write data or send email, use test values, and are capped at about 15 per check.
- Only run it on apps you own or are allowed to test.

This is a fast check for the most common, most expensive mistakes. It is not a penetration test.

## License

MIT. Made by [Panicbus Studios](https://panicbusapps.com).
