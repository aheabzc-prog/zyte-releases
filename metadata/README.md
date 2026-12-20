# Public release metadata

`metadata/stable.json` and `metadata/prerelease.json` are machine-readable
channel descriptors for the public `zyte-releases` distribution repository.
They are designed to be fetched without GitHub authentication:

- Stable metadata: `https://raw.githubusercontent.com/aheabzc-prog/zyte-releases/main/metadata/stable.json`
- Prerelease metadata: `https://raw.githubusercontent.com/aheabzc-prog/zyte-releases/main/metadata/prerelease.json`

Replace `aheabzc-prog` with the GitHub user or organization that owns
`zyte-releases` before publishing. No authentication token is required to read
either raw file, although GitHub may apply unauthenticated rate limits.

## Current state

Both channel files are **placeholders**. They have:

- `"published": false`
- `"placeholder": true`
- `"status": "awaiting-first-release"`
- `"release": null`

No public ZYTE release has been published. Clients must treat this state as
"no release available" and must not attempt to download or execute anything
from placeholder metadata.

## Channels are independent

`stable.json` and `prerelease.json` are maintained separately:

- The stable channel has `"channel": "stable"` and `"prerelease": false`.
- The prerelease channel has `"channel": "prerelease"` and `"prerelease": true`.
- Enabling prerelease updates in ZYTE affects only which channel a client reads;
  it never changes the stable channel.
- A published stable release contains no prerelease version, and a published
  prerelease contains a prerelease version with a matching `v...` tag.

## Schema and validation

Every metadata file must validate against [`manifest.schema.json`](manifest.schema.json)
(JSON Schema draft-07). The schema enforces:

- Product identifier `zyte`, schema version `1`, and repository URLs for the
  `zyte-releases` repository.
- Separate channel/prerelease consistency and version/tag prerelease rules.
- Clearly separated placeholder, published, and withdrawn states. A placeholder
  cannot contain a release object, and a published state must contain the full
  release object.
- Real release fields: version, tag, release date, title, notes, minimum
  supported version (or `null`), supported operating systems and architectures,
  release page URL, artifact names/URLs/sizes/SHA-256 hashes, per-file hashes
  for update archives, and public Ed25519 signature verification information.
- No empty hashes or empty placeholder strings in published release data.

Additional properties are allowed on the root document, release objects, and
artifact objects so new platforms, artifact types, and update mechanisms can be
added additively. Clients should ignore unknown properties. Breaking changes to
existing fields require a new `schema_version`.

To validate locally with a JSON Schema validator such as `ajv-cli` (draft-07):

```text
ajv validate -s metadata/manifest.schema.json -d metadata/stable.json
ajv validate -s metadata/manifest.schema.json -d metadata/prerelease.json
```

## Publication rules

Metadata files are updated only after a real release has been built, tested,
packaged, signed, and uploaded to GitHub Releases:

1. Replace `aheabzc-prog` everywhere in this repository with the real owner.
2. Build and validate all release artifacts from the private source repository.
3. Generate the signed update manifest and verify its Ed25519 signature.
4. Compute SHA-256 checksums for every uploaded asset.
5. Populate only the matching channel file (`stable.json` or `prerelease.json`)
   with the verified values and set `"published": true`,
   `"placeholder": false`, `"status": "published"`, and a complete `release`
   object.
6. Validate the populated file against `manifest.schema.json` before committing.
7. Never publish fabricated versions, URLs, hashes, signatures, or release
   notes. If a release is withdrawn, use the `withdrawn` state
   (`"published": false`, `"placeholder": false`, `"status": "withdrawn"`,
   `"release": null`) rather than leaving a broken published descriptor.

The signed client update manifest (`zyte-update-manifest.json`) and its detached
signature (`zyte-update-manifest.json.sig`) are published as release assets on
GitHub Releases. See [`../docs/UPDATES.md`](../docs/UPDATES.md) for the
verification flow and [`../docs/RELEASE_PROCESS.md`](../docs/RELEASE_PROCESS.md)
for the release checklist.

