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
- `status` — `live` (default), `off` or `test`. Controls whether the file as a
  whole is served: see "Switching extensions off" below.
- The app requests the file with a 10-minute time bucket (`?t=<bucket>`) so a
  changed index is picked up within that window even though the CDN caches it.
- `packs: [{ "manifestUrl": "..." }]` is also accepted instead of `manifests`.
- Each manifest must carry `id` + `title` + `shortDescription` + `author`, and
  for every video `id`, `title` and `durationSec`; a `screenshot` or a
  `gallery`/`videos[].thumbnail` image is used for the card art.

Serving this file is what makes the pack list editable without shipping a new
app build.

## Status: the switch, without deleting anything

`status` may be written for the whole file and for every entry:

```json
{
  "schemaVersion": 1,
  "version": 7,
  "status": "live",
  "manifests": [
    "https://aerialpacks.stream/api/packs/demo/manifest.json",
    { "manifestUrl": "https://provider.example/api/packs/forest/manifest.json", "status": "off" }
  ]
}
```

- `live` — served. A missing `status` counts as `live`, so older files keep
  working.
- `off` — hidden. At file level this closes the whole store; at entry level it
  hides that one pack while keeping its data in the file. Hidden means "not in
  the app's catalog": the panel is hidden or the pack disappears from the list.
  A pack a customer has already added keeps playing — purchases are never taken
  away by this field.
- `test` — visible **only in our test builds** (a stamped `tb<N>` tag or a config
  that declares itself the test configuration). Production builds treat `test` as
  `off`.
- Any other value counts as `off` and is logged as
  `Extensions: unknown index status "..."` — a typo cannot keep the store open.
- The file-level status wins: an entry marked `live` inside a `status: "test"`
  file is still test-only.

`off` resolves to an empty but valid catalog, so it **overwrites the cached
list** — a client that had the packs cached before the switch will not keep
showing them. Two honest limits:

1. A client that is offline cannot see the switch and keeps using its cache (and
   could not buy anything anyway until it is online).
2. This only closes the store in the app. A checkout URL that a customer already
   has, or an alternate client, is stopped server-side — for us that is
   `LAVA_CHECKOUT_LIVE` in the `aerial` Worker (see `extensions-server`), which
   makes `/checkout/*` answer `not_configured`.

Practical force-majeure drill:

1. Sales off: set `status` to `off` here (or, for a per-pack problem, `off` on
   that entry) **and** flip the Worker's `LAVA_CHECKOUT_LIVE` to `0` for a hard
   stop of new invoices. The app needs no rebuild and no new release.
2. Keep what people paid for: leave the Worker, D1 and the media hosts alone.
3. Back on: `status` back to `live`, bump `version`, and re-enable
   `LAVA_CHECKOUT_LIVE`.

A remote switch (a phone widget flipping this file, or a Worker endpoint serving
the same schema with its own state) is planned; the file stays the contract.
