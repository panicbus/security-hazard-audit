# Security Hazard Audit

A Claude skill that checks your web app for the five mistakes that most often get small apps hacked or billed into the ground, confirms what it finds, and offers to fix it.

1. Secret API keys shipped to the browser
2. Routes with no auth check
3. Database or storage rules turned off or wide open
4. Rate limits missing, or bypassable with a fake IP header
5. Mass assignment (users setting their own `role` or `credits`)

Ask Claude **"Is my app safe to ship?"** in your repo. You get a one-screen report, and one more "yes" gets the fixes.

## Install

**Claude Code**

```
/plugin marketplace add panicbus/claude-skills
/plugin install panicbus@panicbus
```

**Claude.ai and the Claude desktop app**

Download `security-hazard-audit.zip` from [Releases](https://github.com/panicbus/claude-skills/releases) and upload it in Claude's Skills settings.

**Manual**

Copy `skills/security-hazard-audit` into `~/.claude/skills/`.

## Use it

In your project, ask:

> Is my app safe to ship?

or run `/panicbus:security-hazard-audit`.

What happens:

1. **It checks on its own.** Code, git history, the built bundle, the live bundle, and your live Supabase project if the Supabase MCP or CLI is connected. Nothing is changed.
2. **It asks once.** If a finding depends on how your live app behaves (like whether your host lets callers fake their IP), it shows you a few harmless requests it wants to send and waits for a yes.
3. **You get a one-screen report.** Red, yellow, green, with the fix for each.
4. **It offers the fixes.** Say yes and it makes the smallest change that closes each hole, then runs your tests. It never commits or deploys on its own.

Say "details" any time for the full write-up with evidence and code.

## What a report looks like

```
Verdict: Not safe to ship yet. Anyone can read every user's notes; fix that first.

|    | Finding                                         | Status             | Fix                                   |
|----|-------------------------------------------------|--------------------|---------------------------------------|
| 🔴 | notes table readable by anyone                  | Serious, confirmed | Replace USING (true) with an owner check |
| 🔴 | OpenAI key in the browser bundle                | Serious, confirmed | Move the call server-side, rotate the key |
| 🟡 | Rate limit bypassable with a fake IP header     | Minor, likely      | Trust 1 proxy hop                     |
| 🟢 | Mass assignment                                 | Safe               | None                                  |

You'll need to: rotate the OpenAI key at platform.openai.com.

Want me to fix 1 and 3? Say "details" for the full write-up.
```

## Try it on the demo

[hazard-demo](https://github.com/panicbus/hazard-demo) is a tiny app with all five hazards planted in it. Clone it, open it in Claude Code, and ask "Is my app safe to ship?"

<details>
<summary>Answer key (spoilers)</summary>

1. **Secrets:** an OpenAI key in a committed `web/.env` with a `VITE_` prefix, called straight from the browser.
2. **Auth:** `GET /api/notes` trusts a `userId` from the query string, and `POST /api/admin/reset` has no auth at all.
3. **Database rules:** the `notes` policy is `USING (true)`, so anyone with the public anon key can read every note.
4. **Rate limits:** `trust proxy` is `true`, so the lookup limit can be skipped with a fake `X-Forwarded-For`, and `/api/summarize` calls OpenAI with no limit.
5. **Mass assignment:** `PATCH /api/profile` writes `req.body` straight to the database, and the "update own profile" RLS policy lets users set their own `role` and `credits` from the browser too.

</details>

## Supported stacks

Works on any web codebase. It goes deepest on Vite, Next.js, Create React App, Expo, SvelteKit and Nuxt frontends; Express, Fastify, Hono, Next.js API routes and server actions; and Supabase, Firebase, Convex and plain Postgres backends. It reads live config when the Supabase MCP or CLI is connected.

## Safety

- The audit is read-only. It changes nothing until you say yes to fixes.
- Found secrets are always redacted (`sk-a...9fQ2`) and never sent anywhere.
- Live requests only go out after you approve them, never write data or send email, use test values, and are capped at about 15 per check.
- Only run it on apps you own or are allowed to test.

This is a fast check for the most common, most expensive mistakes. It is not a penetration test.

## License

MIT. Made by [Panicbus Studios](https://panicbusapps.com).
