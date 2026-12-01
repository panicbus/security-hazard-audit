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

Config can also inline variables into the bundle whatever they are named. Check:

- The `env` key in `next.config.js`/`.ts`. Every value there ships to the browser.
- Vite `define` and `envPrefix`. An empty or broad `envPrefix` (for example `''`) exposes every variable.
- Webpack `DefinePlugin` or `EnvironmentPlugin`, and Nuxt `runtimeConfig.public`.
- SvelteKit `$env/static/private` or `$env/dynamic/private` imported in anything that runs in the browser.

## Secret-shaped strings

Grep client code, built output and the live bundle with this pattern. Each prefix is anchored and needs a realistic key length, because bare prefixes such as `re_`, `sk-`, `key-` and `SG.` match thousands of ordinary names (`store_state`, `task-list`, `SG.prototype`) in minified code:

```bash
P='\b(sk-(proj-|svcacct-|admin-|ant-)?[A-Za-z0-9_-]{20,}|(sk|rk)_live_[A-Za-z0-9]{20,}|sk_test_[A-Za-z0-9]{20,}|whsec_[A-Za-z0-9]{20,}|sb_secret_[A-Za-z0-9_-]{20,}|(AKIA|ASIA)[A-Z0-9]{16}|AIza[A-Za-z0-9_-]{35}|(ghp|gho|ghu|ghs|ghr)_[A-Za-z0-9]{36}|github_pat_[A-Za-z0-9_]{50,}|glpat-[A-Za-z0-9_-]{20,}|npm_[A-Za-z0-9]{36}|xox[abpr]-[A-Za-z0-9-]{10,}|SG\.[A-Za-z0-9_-]{22}\.[A-Za-z0-9_-]{43}|re_[A-Za-z0-9_]{20,}|r8_[A-Za-z0-9]{30,}|gsk_[A-Za-z0-9]{40,}|hf_[A-Za-z0-9]{30,}|xai-[A-Za-z0-9]{40,}|key-[a-f0-9]{32})\b|-----BEGIN [A-Z ]*PRIVATE KEY|hooks\.slack\.com/services/[A-Za-z0-9/]+|discord(app)?\.com/api/webhooks/[0-9]+/[A-Za-z0-9_-]+|"private_key"|[a-z+]+://[^:/@ ]*:[^@/ ]+@'
```

It covers OpenAI and Anthropic (`sk-`), Stripe, Supabase secret keys, AWS, Google (`AIza`), GitHub, GitLab, npm, Slack, SendGrid, Resend, Replicate, Groq, Hugging Face, xAI, Mailgun, private keys, Slack and Discord webhooks, service account JSON, and connection strings with a password (`postgres://`, `mysql://`, `mongodb+srv://`, `redis://`). Also look by eye for long base64 or hex literals assigned to names like `key`, `secret` or `token`.

`AIza` keys are expected in Firebase web config; flag them only outside that config or when the key is unrestricted in Google Cloud. `sk_test_` keys are a 🟡 finding, not 🔴, unless the test account holds anything real.

Fine to expose: Stripe `pk_`, the Supabase anon key or `sb_publishable_` key, PostHog `phc_`, Firebase web config, Sentry DSN, Mapbox `pk.`, Convex deployment URLs.

Not fine: anything else that can spend money, read private data, or act as the app. For JWT-shaped keys, base64-decode the middle segment and check the `role` claim; `service_role` must never reach the browser.

Never let matches print in full. Locate files first, then show matches redacted:

```bash
grep -rlEI "$P" dist/                     # which files
grep -rnoEI "$P" dist/ | awk '{
  i=index($0,":"); f=substr($0,1,i-1); r=substr($0,i+1); j=index(r,":");
  l=substr(r,1,j-1); m=substr(r,j+1); n=length(m);
  if (m ~ /:\/\//)  out=substr(m,1,index(m,"://")+2) "***";
  else if (n >= 20) out=substr(m,1,6) "..." substr(m,n-3);
  else              out=substr(m,1,4) "... (" n " chars)";
  print f ":" l ": " out }'
```

Connection strings print as the scheme only, short matches as their first 4 characters and length, so no part of a password or short key is shown.

## Git history

1. Check for committed `.env*` files (other than `.env.example` with placeholders) and that `.env` is in `.gitignore`.
2. Run a scanner over full history. In order of preference:
   - `gitleaks git --redact --no-banner .` (gitleaks 8.19 or later; older versions: `gitleaks detect --source . --redact --no-banner`)
   - `trufflehog git file://. --no-verification --json | jq -c '{d: .DetectorName, commit: .SourceMetadata.Data.Git.commit, file: .SourceMetadata.Data.Git.file, line: .SourceMetadata.Data.Git.line}'`. Never use `--only-verified` or default verification: it sends each found secret to its provider. The `jq` step drops the raw secret from the output.
   - `docker run --rm -v "$PWD:/repo" -e GIT_CONFIG_COUNT=1 -e GIT_CONFIG_KEY_0=safe.directory -e GIT_CONFIG_VALUE_0=/repo zricethezav/gitleaks git --redact --no-banner /repo`. The `safe.directory` setting stops git in the container refusing the mounted repo as "dubious ownership".
   - Whatever scanner runs, a non-zero exit with an error (not a leak report), or output with no "commits scanned" line, means the scan did not happen. Report history as ⚪ not checked, never as clean.
   - Fallback, which lists commits and files but not the secrets: `git log --all --format='%h %ad %s' --date=short --name-only -G 'sk-|sk_live_|sb_secret_|api[_-]?key|secret|service_role|BEGIN .*PRIVATE'`. Inspect a hit with `git show <commit> -- <file> | grep -HnoEI --label=<file> "$P"` piped through the redaction above.
   Never add a scanner to the project's dependencies.

## The deployed bundle

1. Use an existing build (`dist/`, `build/`, `.next/static/`, `.svelte-kit/output/`). If none exists and dependencies are installed, build into a temp directory outside the repo. If dependencies are not installed, skip the local build and rely on the live bundle.
2. If a live frontend URL is known, fetch `index.html`, then each JS file it references, then the chunks those files import (Vite dynamic imports, Next.js `_buildManifest.js`), and grep them all. The deployed build can differ from local.
3. For each live JS file, request `<file>.js.map`. A 200 with JSON means source maps are published. Minor unless they reveal secrets or server code.
4. Request `/.env`, `/.env.local`, `/.env.production`, `/.git/config` and `/.git/HEAD` on each live origin. Many hosts answer every path with the SPA's `index.html`, so only count it as exposed if the body looks like the real file (`KEY=value` lines, `[core]`, `ref: refs/`). An exposed `.env` is 🔴; an exposed `.git` is 🔴 because the whole source and history can be downloaded.

These are ordinary GETs of public files and do not need approval.

## OAuth tokens

Confirm third-party access and refresh tokens stay on the server and are never returned to the browser or written to client storage.

## Analytics and logging leaks

Tokens in URLs (invite links, password reset hashes, magic links, `?token=`, `#access_token=`) end up in analytics tools, logs and Referer headers. If the app sends pageviews or session recordings, check that query strings and hashes are stripped on sensitive routes.
