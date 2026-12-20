# GitHub Actions and Publishing Requirements

This public distribution repository intentionally contains **no active
workflow** that publishes releases or modifies metadata. Release builds are
performed from the private ZYTE source repository, and publishing credentials
must never be committed to this public repository.

A workflow is not committed here yet because the actual public repository
owner, the signing secret, and a least-privilege publishing credential are
external configuration that the repository owner must provide first. Creating
a placeholder workflow that could publish fake or invalid release data would
be unsafe.

## Missing external configuration

Before automated publishing can be enabled, the owner must configure:

1. **Public repository:** Create `aheabzc-prog/zyte-releases` as a public repository
   and upload the contents of `public/`. Replace every `aheabzc-prog` placeholder
   in this repository with the actual GitHub user or organization before
   publishing metadata or docs. Enable Issues and private vulnerability
   reporting.
2. **Signing secret (private source repository only):**
   `ZYTE_UPDATE_SIGNING_KEY` â€” a 64-hex-character Ed25519 private seed whose
   derived public key matches the key embedded in ZYTE and documented in
   `docs/UPDATES.md` and `metadata/stable.json`:
   `2ce348308f5bc857760ce1557000f5c85adedd112fd65ff97abd7b138b830a1d`.
   Store it only as a GitHub Actions secret in a protected release environment
   if available. Never commit it, print it, store it in this public repository,
   or embed it in ZYTE binaries.
3. **Publishing credential (private source repository secrets only):**
   - **Recommended: GitHub App** installed only on `aheabzc-prog/zyte-releases`,
     with repository permission **Contents: Read and write** and no
     administration, workflows, issues, or secrets permissions. Suggested
     private-repository secret names:
     `ZYTE_RELEASES_APP_ID`, `ZYTE_RELEASES_INSTALLATION_ID`,
     `ZYTE_RELEASES_APP_PRIVATE_KEY`.
   - **Alternative:** fine-grained personal access token limited to only
     `aheabzc-prog/zyte-releases` with **Contents: Read and write** (for example,
     secret `ZYTE_RELEASES_PUBLISH_TOKEN`). Do not use a broad classic token.
   Note: the public repository reader does not need authentication for GitHub
   Releases API or raw metadata; these credentials are used only by the
   private release job to publish.
4. **Target repository variable (private source repository only):**
   `ZYTE_RELEASES_REPOSITORY` set to `aheabzc-prog/zyte-releases` with the real
   owner. The target name should also be checked against the
   `zyte-releases` metadata repository name in the private workflow.
5. **Private release CI changes:** Implement the publish/metadata-update steps
   in the private source repository's release workflow. The public repository
   does not need a workflow with write permissions or secrets for publishing.

## Permissions and security rules

- Private source workflow top-level permissions should default to
  `contents: read`; grant `contents: write` only to the specific release job
  when publishing to the public repository via the scoped credential (or use
  the GitHub App installation token for the public repository only).
- Never use `pull_request_target` or similar triggers that expose release
  secrets to untrusted pull request code.
- Pin third-party GitHub Actions to full commit SHAs where practical and use
  trusted official actions for checkout/upload steps.
- Do not print secrets, tokens, private keys, or credential values in logs.
  Mask derived values and fail closed when required secrets/variables are
  missing.
- Prefer a protected GitHub Actions environment for release jobs with required
  reviewers or branch/tag restrictions if the repository plan supports it.

## Safe automated publishing sequence

A future private release workflow must perform all checks and fail closed on
any mismatch:

1. **Validate version:** Checkout the release tag/commit; require tag equals
   `v` plus package version and semantic version format is valid.
2. **Build and test:** Run formatting, clippy (`-D warnings`), check, tests,
   documentation, and release build for Windows x64 using `--locked`, on
   Windows.
3. **Verify bundled OpenCode CLI (if bundled):** Fetch only from the official
   `anomalyco/opencode` GitHub Releases API; reject drafts/unexpected tags;
   verify `opencode-windows-x64.zip` against official `SHA256SUMS` and GitHub
   API digest, require exactly one root entry `opencode.exe` with valid `MZ`
   header, and stage `opencode.exe` plus `version.txt`. Never execute
   untrusted/user-supplied artifacts. Any version probe (`--version`) must be
   limited to the checksum-verified official binary in an isolated step and
   must match the official release tag.
4. **Package release artifacts:** Build `zyte-windows-x64.zip` containing only
   `zyte.exe` and `zyte-updater.exe`; build
   `zyte-windows-x64-portable.zip`; build the Inno Setup installer
   `zyte-setup-windows-x64.exe`. Verify expected files exist and no extra
   files are included.
5. **Generate update manifest:** Write `zyte-update-manifest.json` with real
   archive URL under `https://github.com/<owner>/zyte-releases/releases/download/<tag>/zyte-windows-x64.zip`,
   exact size, exact SHA-256, and per-file SHA-256 values for `zyte.exe` and
   `zyte-updater.exe`. Validate against
   `metadata/manifest.schema.json` using the appropriate channel values.
6. **Sign and self-verify:** Run the private signing tool with
   `ZYTE_UPDATE_SIGNING_KEY` to produce `zyte-update-manifest.json.sig`, then
   verify the signature with the embedded public key. The signing tool must
   refuse mismatched keys.
7. **Generate checksums:** Create `SHA256SUMS.txt` from the final update
   archive, portable bundle, installer, manifest, and signature. Ensure all
   files are non-empty and no placeholder metadata is present.
8. **Publish GitHub Release:** Use the scoped token/App installation token to
   create a release in `aheabzc-prog/zyte-releases` under the exact tag with all
   six assets. Set prerelease only for semantic prerelease tags. Fail if any
   upload fails or any asset name/size differs.
9. **Verify uploaded release:** Query the public repository's GitHub Releases
   API and confirm tag, asset names, sizes, and digests match the local
   verified files before updating metadata.
10. **Update only the matching channel metadata:** Update
    `metadata/stable.json` for stable or `metadata/prerelease.json` for
    prerelease, leaving the other file untouched. Set `"published": true`,
    `"placeholder": false`, `"status": "published"`, fill the complete
    `release` object from verified values, validate against the schema, commit
    to the public repository's `main`, and verify the raw metadata URL serves
    the new content.
11. **Never publish on invalid input:** Any failure before a verified release
    is live must leave placeholder or previous metadata unchanged. Never
    commit fabricated checksums, versions, URLs, signatures, or placeholder
    metadata marked as published. Never let the workflow silently publish
    invalid assets.

## Current validation coverage

The private project's Windows CI validates formatting, clippy, compilation,
unit tests, documentation, release build, and packaging of the strict update
archive. The signed end-to-end public release publication requires the
external credentials and configuration above and has not yet been executed for
the public `zyte-releases` repository. See
[`../../docs/RELEASE_PROCESS.md`](../../docs/RELEASE_PROCESS.md) for the full
release protocol and exact remaining requirements.

