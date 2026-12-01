# Firebase

## Rules files

Read `firestore.rules`, `database.rules.json` and `storage.rules` in the repo (paths are set in `firebase.json`). Flag:

- `allow read, write: if true;` or a `.read`/`.write` of `true` on anything private.
- `if request.auth != null` on data that belongs to one user. Any signed-in user (including one who just made a free account) gets everyone's data. Rules should compare `request.auth.uid` to the document's owner field or path segment.
- `allow list` or `allow read` (which includes list) on a collection where only `get` of your own document should be allowed. A list rule lets anyone page through the whole collection.
- Write rules that do not restrict which fields change. Use `request.resource.data.diff(resource.data).affectedKeys().hasOnly([...])` to block clients from setting `role`, `credits` and similar. On create, check `request.resource.data.keys().hasOnly([...])` and that the owner field equals `request.auth.uid`.
- Rules that expire by date (the default test-mode rule). They either already lock everyone out or were replaced with something open.
- Recursive wildcards (`match /{document=**}`) with permissive rules. They apply to every subcollection, and an open rule anywhere overrides stricter rules elsewhere because rules are OR'd.
- Storage rules without `request.resource.size` and `request.resource.contentType` limits on uploads.

## Live rules

The repo's rules may not match what is deployed. Read the deployed rules without deploying anything, in this order:

1. The Firebase MCP, if connected: its security rules tool (`firebase_get_security_rules` in current versions) for Firestore, Realtime Database and Storage.
2. The Rules API with a logged-in `gcloud`:

   ```bash
   TOKEN=$(gcloud auth print-access-token)
   curl -s -H "Authorization: Bearer $TOKEN" "https://firebaserules.googleapis.com/v1/projects/<project>/releases"
   curl -s -H "Authorization: Bearer $TOKEN" "https://firebaserules.googleapis.com/v1/<rulesetName>"
   ```

   The releases list names the live ruleset for `cloud.firestore` and each Storage bucket.
3. Realtime Database: `firebase database:get /.settings/rules --project <project>` with a logged-in Firebase CLI.

If none of these work, say the check covered repo rules only.

Never run `firebase deploy`, even with `--only` or `--dry-run`, during the audit.

## Unauthenticated probes

These go in the single question in step 3. They use only the public web config and read at most one item:

- Realtime Database: `curl -s "https://<db>.firebaseio.com/.json?shallow=true"` (or the `firebasedatabase.app` URL). Anything other than `Permission denied` means the root is readable: 🔴 **Confirmed**.
- Firestore: `curl -s "https://firestore.googleapis.com/v1/projects/<project>/databases/(default)/documents/<collection>?pageSize=1"` for each collection that should be private. Documents coming back without a token is **Confirmed**.

Report only that data came back and its shape, never the data.

## Other Firebase checks

- Cloud Functions callable with `onCall` or `onRequest`: check `context.auth` / `request.auth` or ID token verification as with any API route (see `auth.md`).
- The Admin SDK service account JSON must never be in the client or the repo.
- App Check is a useful extra layer against abuse of paid backends, not a replacement for rules.
