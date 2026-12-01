# Supabase

## From the code

- RLS is enabled on every table in exposed schemas (usually `public`). Tables with RLS on and no policies are locked to the anon and authenticated roles, which is fine when the browser never touches tables directly.
- Flag policies with `USING (true)` or `WITH CHECK (true)` on private data, policies that only check `auth.role() = 'authenticated'` or `auth.uid() is not null` on per-user data (any new account sees everything), and policies that compare against a client-supplied value instead of `auth.uid()`.
- Flag `SECURITY DEFINER` functions executable by `anon` or `authenticated`, and views in exposed schemas that bypass RLS (views run as their owner unless created with `security_invoker = true`). A view or function that exposes `auth.users` is 🔴.
- The service-role or `sb_secret_` key and the database URL never reach the client.
- **Column privileges.** RLS is row-level. If users can update their own row (often `profiles`) from the browser, they can also set `role`, `plan`, `credits` or similar on it unless column privileges are revoked or a trigger blocks the change. Check for a `REVOKE UPDATE` on those columns or a guarding trigger.
- Storage buckets: public buckets should have insert and update policies scoped to the user's folder (`(storage.foldername(name))[1] = auth.uid()::text`), plus server-side `file_size_limit` and `allowed_mime_types`. Limits enforced only in the browser do not count. Leave SVG out of public buckets that render in a browser. A `select` policy on `storage.objects` that is open lets anyone list every file in the bucket.
- Edge Functions: `verify_jwt = false` in `supabase/config.toml` makes a function public. That is right for webhooks (which must then check signatures) and wrong for anything else.
- Realtime: if the app uses private channels or broadcast with sensitive data, check `realtime.messages` has RLS policies. Postgres Changes follow table RLS.
- Auth: if the app treats an account's email as proof of owning that address (invites, team membership, emails sent showing that address), "Confirm email" must be on, or those flows must require `email_confirmed_at`.
- Suggest a CI test that fails when any table in `public` has `rowsecurity = false`, so future tables cannot go live without RLS.

## Against the live project

If the Supabase MCP or a linked Supabase CLI is available, check the live project instead of trusting migrations. Read only.

- Security advisors: MCP `get_advisors` with type `security`, or the dashboard Security Advisor.
- RLS status:

  ```sql
  select schemaname, tablename, rowsecurity from pg_tables
  where schemaname not in ('pg_catalog','information_schema','auth','storage','extensions','realtime','supabase_functions','vault','graphql','graphql_public','pgsodium','net','cron');
  ```

- Policies: `select schemaname, tablename, policyname, cmd, roles, qual, with_check from pg_policies;`
- Buckets: `select id, public, file_size_limit, allowed_mime_types from storage.buckets;`
- Storage policies: the `pg_policies` rows where `schemaname = 'storage'`.
- Privileged columns clients can write. Supabase grants table-wide `INSERT` and `UPDATE` to `anon` and `authenticated` by default, so only sensitive-looking columns are worth listing:

  ```sql
  select c.table_name, c.column_name,
    has_column_privilege('authenticated', format('%I.%I', c.table_schema, c.table_name), c.column_name, 'UPDATE') as auth_update,
    has_column_privilege('authenticated', format('%I.%I', c.table_schema, c.table_name), c.column_name, 'INSERT') as auth_insert,
    has_column_privilege('anon', format('%I.%I', c.table_schema, c.table_name), c.column_name, 'UPDATE') as anon_update
  from information_schema.columns c
  where c.table_schema = 'public'
    and c.column_name ~* '(role|admin|plan|tier|credit|balance|verified|owner|user_id|org_id|team_id|stripe|subscription|quota|limit)';
  ```

  A `true` only matters when an RLS `UPDATE` or `INSERT` policy (from the policies query) also lets that role reach the row. Both together is 🔴 mass assignment.

- Definer functions callable by clients:

  ```sql
  select n.nspname, p.proname from pg_proc p join pg_namespace n on n.oid = p.pronamespace
  where p.prosecdef and n.nspname not in ('pg_catalog','information_schema','auth','storage','extensions','realtime','vault','pgsodium','graphql','graphql_public','net','cron','supabase_functions')
    and (has_function_privilege('anon', p.oid, 'execute') or has_function_privilege('authenticated', p.oid, 'execute'));
  ```

- Edge Functions: MCP `list_edge_functions` shows each function's `verify_jwt` setting.

Only run `SELECT` queries. If several projects are available and it is unclear which is production, include that in the single question in step 3.

## Anon key probe

The strongest proof that a table is open is reading it with the public anon key, exactly as an attacker would. This touches live data, so it goes in the single question in step 3. For each suspect table:

```bash
curl -s "https://<ref>.supabase.co/rest/v1/<table>?select=*&limit=1" \
  -H "apikey: <anon or publishable key>" -H "Authorization: Bearer <anon or publishable key>"
```

A row coming back is **Confirmed**; `[]` or a permission error is **Disproved** for anonymous readers. Report only the column names and row count, never the data. For storage, `POST /storage/v1/object/list/<bucket>` with `{"prefix":"","limit":1}` shows whether anyone can list files. Never send a write, and never use the service-role key.

## Settings the tools usually cannot read

Exposed schemas list, "Confirm email", Auth rate limits and custom SMTP go under "You'll need to" only if they matter for a finding, with the dashboard path: Project Settings, then API for exposed schemas; Authentication, then Providers, then Email for "Confirm email"; Authentication, then Rate Limits.
