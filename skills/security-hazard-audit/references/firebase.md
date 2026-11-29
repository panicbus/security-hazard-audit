# Firebase

## Rules files

Read `firestore.rules`, `database.rules.json` and `storage.rules` in the repo. Flag:

- `allow read, write: if true;` or a `.read`/`.write` of `true` on anything private.
- `if request.auth != null` on data that belongs to one user. Any signed-in user (including one who just made a free account) gets everyone's data. Rules should compare `request.auth.uid` to the document's owner field or path segment.
- Write rules that do not restrict which fields change. Use `request.resource.data.diff(resource.data).affectedKeys().hasOnly([...])` to block clients from setting `role`, `credits` and similar.
- Rules that expire by date (the default test-mode rule). They either already lock everyone out or were replaced with something open.
- Storage rules without `request.resource.size` and `request.resource.contentType` limits on uploads.

## Live rules

The repo's rules may not match what is deployed. If the Firebase CLI is installed and logged in, compare without deploying anything. If rules cannot be read live, say the check covered repo rules only.

## Other Firebase checks

- Cloud Functions callable with `onCall` or `onRequest`: check `context.auth` / ID token verification as with any API route.
- The Admin SDK service account JSON must never be in the client or the repo.
- App Check is a useful extra layer against abuse of paid backends, not a replacement for rules.
