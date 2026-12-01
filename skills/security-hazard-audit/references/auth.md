# Auth on every endpoint

## Find every endpoint

Anything a browser or a stranger can call counts, including things that do not look like routes.

| Stack | Where endpoints live |
|---|---|
| Next.js App Router | `app/**/route.{ts,js}`, and every exported function in a file or function marked `"use server"` |
| Next.js Pages Router | `pages/api/**` |
| SvelteKit | `+server.{ts,js}`, `actions` in `+page.server.{ts,js}` |
| Nuxt | `server/api/**`, `server/routes/**` |
| Remix / React Router | `loader` and `action` exports |
| Express, Fastify, Koa, Hono | `app.get/post/...`, `router.*`, `fastify.route`, plugin prefixes |
| tRPC | every `publicProcedure`; check what `protectedProcedure` actually verifies |
| Supabase Edge Functions | `supabase/functions/*`; `verify_jwt = false` in `supabase/config.toml` makes a function public |
| Firebase | `onCall`, `onRequest` in `functions/` |
| Convex | see `data-layers.md` |
| Serverless | `api/` (Vercel), `netlify/functions/`, Cloudflare Workers `fetch` handlers |

Server actions are the easiest to miss: each exported action is a public POST endpoint even if no page calls it, and it needs its own auth check.

## What each endpoint must do

- Get the caller's identity from a server-side session or a verified token (`getServerSession`, `auth()`, `supabase.auth.getUser()`, `verifyIdToken`, `ctx.auth`). A user id, email or role from the body, query string, a header or a cookie the server did not sign is not identity.
- Check the caller owns or may access the record it names (IDOR). Fetching `/api/notes/123` must check that note 123 belongs to the caller, not just that someone is signed in.
- Or be intentionally public and return nothing private.

`supabase.auth.getSession()` on the server reads the cookie without verifying it. Server code should use `getUser()` or verify the JWT.

## Middleware

- Check the `matcher` (Next.js) or route prefix actually covers every protected path, including `/api` and pages that call server actions. Matchers that exclude `/api` or use a negative lookahead often miss more than intended.
- Auth that lives only in middleware is fragile. Next.js versions before 12.3.5, 13.5.9, 14.2.25 and 15.2.3 let a caller skip middleware entirely with an `x-middleware-subrequest` header (CVE-2025-29927). Check the installed version; on those versions middleware-only auth is 🔴 for self-hosted apps (Vercel and Netlify deployments were not affected).
- Each route or action should still check auth itself, even when middleware does too.

## Leftovers

Debug, seed, test, reset and admin routes must be removed or require an admin in production. Look for `debug`, `seed`, `reset`, `admin`, `internal`, `test`, `dev` in route paths, and for guards like `if (process.env.NODE_ENV !== 'production')` that may not hold on the host.

## Webhooks

Every webhook verifies its signature using the raw request body before acting: Stripe `constructEvent`, Svix or `standardwebhooks` (Clerk, Resend), GitHub `X-Hub-Signature-256`, Twilio `validateRequest`. Parsing the body as JSON before verifying usually breaks the check, and some code then skips it on error.

## OAuth

The `state` parameter is random, tied to the user's session, checked on callback and used once. Redirect URLs after login are checked against an allowlist (open redirects leak codes and tokens).

## CORS

Flag APIs that reflect any `Origin` back in `Access-Control-Allow-Origin` while sending `Access-Control-Allow-Credentials: true`, or that allow `*` on endpoints that use cookies. Any site the user visits can then call the API as them.
