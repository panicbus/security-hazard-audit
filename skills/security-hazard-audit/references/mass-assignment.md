# Mass assignment

A client must never decide which fields get written. Every create and update should pick allowed fields explicitly.

## Patterns to search for

| Stack | Red flag |
|---|---|
| Any | `{...req.body}`, `{...body, id}`, `Object.assign(record, body)`, `_.merge(record, body)` |
| Prisma | `data: req.body`, `data: body`, `data: input` where input is not a narrowed schema |
| Drizzle | `.values(body)`, `.set(body)` |
| Mongoose | `new Model(req.body)`, `Model.create(req.body)`, `findByIdAndUpdate(id, req.body)`, `$set: req.body` |
| Sequelize / TypeORM | `Model.create(req.body)`, `update(req.body)`, `repo.save({...body})` |
| Supabase / Firebase client | browser code calling `.update(form)`, `.insert(form)`, `setDoc(ref, form)`, `updateDoc(ref, form)` with whole objects; the database rules must then block privileged fields (see `supabase.md` column privileges and `firebase.md` `affectedKeys`) |
| Convex | mutation `args` typed as `v.any()` or a whole-table object passed to `ctx.db.patch` / `insert` |

Validation libraries help only when they drop unknown keys:

- Zod strips unknown keys by default. `.passthrough()`, `.catchall()`, `z.any()`, `z.record()` and `z.unknown()` let them through.
- Yup, Joi and class-validator keep unknown keys unless configured to strip or reject them (`stripUnknown`, `whitelist: true`, `forbidNonWhitelisted`).
- A schema that includes `role` or `credits` as an optional field does not help.

## Fields clients must never set

`role`, `admin`, `isAdmin`, `plan`, `tier`, `credits`, `balance`, `verified`, `emailVerified`, `ownerId`, `userId`, `orgId`, `teamId`, `stripeCustomerId`, `subscriptionStatus`, `createdAt`, `id`, and anything a billing webhook or admin is supposed to set.

## Cost settings

In AI and other paid features, the client must not choose `model`, `max_tokens`, `n`, image size or count, tools, or the system prompt. If it can, a free user can switch to the most expensive model or the largest output. Set these on the server, or check them against an allowlist.

## Length limits

Unbounded strings that reach emails, notifications, other users' screens or paid APIs (names, bios, messages, prompts) need a server-side maximum length. Without one they can fill an email with spam or run up token costs.

## Fix

Pick fields explicitly (`const { title, body } = parsed`) or use a strict schema, set ownership and privileged fields from the session on the server, and add database-level protection (column privileges, rules) when the browser writes to the database directly.
