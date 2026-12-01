# Other data layers

For any data layer, answer three questions:

1. **Can the browser reach the data directly**, without going through server code you wrote? If yes, the database's own rules are the only protection, and they must check the caller's identity against the owner of each record.
2. **If only server code reaches it**, does every path that reads or writes check identity and ownership? (See `auth.md` and `mass-assignment.md`.)
3. **Are credentials to the database server-only?** A connection string or admin key in the browser is 🔴.

## Convex

- Every exported `query`, `mutation` and `action` is public: anyone with the deployment URL can call it. Functions only meant to be called by other functions must be `internalQuery`, `internalMutation` or `internalAction`.
- Each public function that touches private data must call `ctx.auth.getUserIdentity()` (or the auth helper the app uses), reject a null identity, and check the record's owner against it. A `userId` argument is not identity.
- `args` validators should be explicit. `v.any()` or passing a whole client object to `ctx.db.insert` / `ctx.db.patch` is mass assignment.
- HTTP actions in `convex/http.ts` are public routes; webhooks there need signature checks.
- If the Convex MCP or CLI is available, list functions with it (read only) to catch ones the code search missed.

## Prisma, Drizzle and plain Postgres

- Usually only the server reaches the database, so the audit is about endpoints, not RLS. Skip the RLS checks unless the database is exposed through PostgREST, Hasura, PostGraphile or similar.
- `DATABASE_URL` must never carry a client-exposed prefix or appear in client code.
- Raw queries built with string concatenation or template strings outside the ORM's tagged helpers (`$queryRawUnsafe`, `sql.raw`) are an "Also noticed" SQL injection.
- If Hasura or PostGraphile is used, check its permissions for the anonymous and user roles the same way as RLS.

## MongoDB

- The connection string (`mongodb+srv://...`) must stay on the server.
- Query objects built straight from the body or query string allow operator injection (`{ "password": { "$ne": null } }`). Cast inputs to strings or validate them.
- If the Atlas Data API or App Services rules are used from the browser, check those rules compare the user id to the document owner.

## PocketBase

- Collection API rules: an empty rule means public; `null` (locked) means admin only. Private collections need rules like `@request.auth.id = owner`.
- `@request.auth.id != ""` on per-user data lets any signed-in user read everyone's records.
- Update rules should stop users from changing privileged fields, for example `@request.body.role:isset = false`.

## Appwrite

- Collection and document permissions: `Role.any()` or `Role.users()` on per-user data is open to everyone or every signed-in user. Use `Role.user(id)` on each document.
- Server API keys must stay on the server.

## Anything else

Apply the three questions above, find where the data layer's access rules live, and state in the report which parts were checked from code only.
