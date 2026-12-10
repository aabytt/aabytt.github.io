# Aerial extensions index

`extensions.json` is the catalog the Aerial app reads (default URL
`https://aabytt.github.io/aerial/extensions.json`). The app fetches every listed
manifest, builds a card from its metadata and hides the Extensions panel
entirely when this file is missing or lists no manifests.

- `manifests` — absolute `https://` URLs of pack manifests (one per pack).
  A URL may be a static file or a dynamic endpoint (e.g. the Worker's
  `/api/packs/<id>/manifest.json`, which serves metadata publicly and gates the
  media behind an entitlement).
- `version` — **content version of this file: bump it on every change** (integer,
  starting at 1), and update `updatedAt`. The app reads it, keeps it with its
  cached list and logs `Extensions: the manifest index changed without a version
  bump` when the list changed but the number did not. `schemaVersion` stays 1.
- The app requests the file with a 10-minute time bucket (`?t=<bucket>`) so a
  changed index is picked up within that window even though the CDN caches it.
- `packs: [{ "manifestUrl": "..." }]` is also accepted instead of `manifests`.
- Each manifest must carry `id` + `title` + `shortDescription` + `author`, and
  for every video `id`, `title` and `durationSec`; a `screenshot` or a
  `gallery`/`videos[].thumbnail` image is used for the card art.

Serving this file is what makes the pack list editable without shipping a new
app build.
