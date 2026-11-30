# Secrets in the frontend

## What the browser can see

Client-exposed env var prefixes. Every variable with one of these must be meant to be public:

| Framework | Prefix |
|---|---|
| Vite | `VITE_` |
| Next.js | `NEXT_PUBLIC_` |
| Create React App | `REACT_APP_` |
| Expo | `EXPO_PUBLIC_` |
| SvelteKit | `PUBLIC_` |
| Nuxt | `NUXT_PUBLIC_` |
| Astro | `PUBLIC_` |

## Secret-shaped strings

Grep client code, built output and the live bundle for:

`sk-`, `sk-ant-`, `sk-proj-`, `sk_live_`, `rk_live_`, `whsec_`, `AKIA`, `ASIA`, `AIza`, `ghp_`, `gho_`, `github_pat_`, `glpat-`, `xox[abpr]-`, `SG.`, `re_` (Resend), `-----BEGIN`, and long base64 or hex literals.

Fine to expose: Stripe `pk_`, the Supabase anon or publishable key, PostHog `phc_`, Firebase web config, Sentry DSN, Mapbox `pk.`.

Not fine: anything else that can spend money, read private data, or act as the app. For JWT-shaped keys, base64-decode the middle segment and check the `role` claim; `service_role` must never reach the browser.

## Git history

1. Check for committed `.env*` files (other than `.env.example` with placeholders) and that `.env` is in `.gitignore`.
2. Run a scanner over full history. In order of preference:
   - `gitleaks detect --source . --no-banner --redact`
   - `trufflehog git file://. --only-verified`
   - `docker run --rm -v "$PWD:/repo" zricethezav/gitleaks detect --source /repo --redact`
   - Fallback: `git log -p --all -G 'sk-|sk_live_|api[_-]?key|secret|service_role|BEGIN .*PRIVATE'`
   Never add a scanner to the project's dependencies.

## The deployed bundle

1. Use an existing build (`dist/`, `build/`, `.next/static/`) or build into a temp directory outside the repo.
2. If a live frontend URL is known, fetch `index.html`, then each JS file it references, and grep those too. The deployed build can differ from local.
3. For each live JS file, request `<file>.js.map`. A 200 means source maps are published. Minor unless they reveal secrets or server code.

## OAuth tokens

Confirm third-party access and refresh tokens stay on the server and are never returned to the browser or written to client storage.

## Analytics and logging leaks

Tokens in URLs (invite links, password reset hashes, magic links, `?token=`, `#access_token=`) end up in analytics tools, logs and Referer headers. If the app sends pageviews or session recordings, check that query strings and hashes are stripped on sensitive routes.
