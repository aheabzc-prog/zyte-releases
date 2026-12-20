# Release Process

This document describes how official ZYTE releases are prepared from the
private source repository and published to the public `zyte-releases`
distribution repository. The public repository contains no source code, build
scripts, signing keys, publishing tokens, or executable release assets in its
Git history. Compiled release artifacts are hosted as GitHub Release assets.

> **Current state:** No public release has been published. There is no active
> publishing workflow in this public repository, no configured publishing
> credential here, and no signatures or checksums for a public release. The
> first release must not be published until every prerequisite below is
> configured and verified. Placeholder metadata must never be published as
> `"published": true`.

## 1. Versioning and channels

- ZYTE uses semantic versions: `MAJOR.MINOR.PATCH` for stable releases and
  `MAJOR.MINOR.PATCH-PRERELEASE` for prerelease builds.
- The GitHub Release tag must be `v` followed by the version, for example
  `v1.2.3` or `v1.3.0-beta.1`, and must match the private application package
  version.
- Stable releases have no prerelease suffix and set GitHub's prerelease flag to
  false.
- Prerelease builds have a semantic prerelease suffix and set GitHub's
  prerelease flag to true.
- Stable and prerelease metadata are independent. Publishing a prerelease
  updates only `metadata/prerelease.json`; publishing a stable release updates
  only `metadata/stable.json`.
- Published releases should be treated as immutable. Do not replace artifacts
  under an already published version; fix the problem, bump the version, and
  publish a new release. If a release must be withdrawn for security or
  integrity reasons, follow the incident/withdrawal steps at the end of this
  document.

## 2. Published artifacts

Each official GitHub Release in `aheabzc-prog/zyte-releases` must provide this
complete asset set:

| Asset | Required contents and purpose |
| --- | --- |
| `zyte-setup-windows-x64.exe` | Inno Setup per-user installer for Windows x64. Installs under `%LOCALAPPDATA%\Programs\ZYTE`, offers the bundled official OpenCode CLI runtime as a task enabled by default and optional to exclude, offers an optional desktop shortcut, and calls the uninstaller helper for ZYTE-owned cleanup. |
| `zyte-windows-x64-portable.zip` | Full portable bundle containing `zyte.exe`, `zyte-updater.exe`, `README.md`, `LICENSE`, `runtime/opencode/opencode.exe`, and `runtime/opencode/version.txt`. |
| `zyte-windows-x64.zip` | Strict self-update archive containing **only** `zyte.exe` and `zyte-updater.exe` at the archive root. The updater extractor rejects any unexpected entry. |
| `zyte-update-manifest.json` | Signed manifest (schema 1) describing the release, channel, version, tag, publication timestamp, notes, and the `windows-x86_64` update archive URL, size, archive SHA-256, and per-file SHA-256 hashes for `zyte.exe` and `zyte-updater.exe`. |
| `zyte-update-manifest.json.sig` | Base64-encoded detached Ed25519 signature over the exact bytes of `zyte-update-manifest.json`. |
| `SHA256SUMS.txt` | SHA-256 checksums for all release artifacts (`zyte-windows-x64.zip`, `zyte-windows-x64-portable.zip`, `zyte-setup-windows-x64.exe`, `zyte-update-manifest.json`, `zyte-update-manifest.json.sig`). |

No other binaries or placeholder files should be attached. The update archive
and the portable bundle are deliberately separate.

## 3. Prerequisites in the private source repository

Before the first release, the private source repository's release job must
satisfy all of these conditions:

1. **Tag and version check:** The release is triggered by a `v*` tag (or
   equivalent controlled release dispatch). The tag equals `v` plus the
   application package version, and the version follows semantic versioning.
2. **Windows x64 build quality gates:** Formatting, clippy with warnings denied,
   compilation, unit tests, documentation build, and release build for the
   Windows x64 target complete successfully on a Windows runner.
3. **Locked dependencies:** Cargo commands use the committed lockfile
   (`--locked`) and check all targets/features as configured.
4. **Required binaries:** `zyte.exe`, `zyte-updater.exe`, and the signing tool
   used only in the release job are built from the trusted source commit.
5. **Signing secret:** A restricted GitHub Actions secret
   `ZYTE_UPDATE_SIGNING_KEY` holds the 32-byte Ed25519 private seed as 64 hex
   characters. Its derived public key must match the public key embedded in
   ZYTE and documented in [`../docs/UPDATES.md`](UPDATES.md):
   `2ce348308f5bc857760ce1557000f5c85adedd112fd65ff97abd7b138b830a1d`.
   The signing tool must refuse to sign if the secret-derived public key does
   not match the embedded key. The secret is never stored in this public
   repository, binaries, logs, or artifacts.
6. **Official OpenCode CLI acquisition:** The bundled OpenCode CLI runtime must
   come only from an official release of `anomalyco/opencode`:
   - Query the official repository's GitHub Releases API.
   - Reject drafts and unexpected tag formats.
   - Download the official `opencode-windows-x64.zip` and `SHA256SUMS`.
   - Verify the archive SHA-256 against the matching `SHA256SUMS` line and the
     GitHub API asset digest when reported.
   - Verify the archive contains exactly one root entry, `opencode.exe`, with a
     valid Windows `MZ` executable header.
   - Do not execute untrusted, user-supplied, or modified artifacts during
     publishing. If a version probe of the already checksum-verified official
     binary is required, run it only in an isolated verification step and
     capture only the expected version output. Never execute files from
     external contributors or untrusted branches.
   - Stage the verified `opencode.exe` and a plain-text `version.txt` with the
     official version for the installer and portable bundle.
7. **No secrets in artifacts:** No API keys, tokens, signing keys,
   certificates, private configuration, or developer credentials may be copied
   into build outputs, logs, or release metadata.

## 4. Build and validation steps in private CI

The private release build must perform these steps in order and stop on any
failure:

1. Check out the trusted release tag/commit and verify the version/tag match.
2. Run formatting, lint, compilation, tests, documentation, and release build
   on Windows x64.
3. Acquire and verify the official OpenCode CLI runtime as described above.
4. Package:
   - `zyte-windows-x64.zip` with only `zyte.exe` and `zyte-updater.exe`.
   - `zyte-windows-x64-portable.zip` with the two executables, `README.md`,
     `LICENSE`, and `runtime/opencode/{opencode.exe,version.txt}`.
   - `zyte-setup-windows-x64.exe` with Inno Setup using the verified staging
     input.
5. Generate `zyte-update-manifest.json` with the real version, tag, channel,
   UTC publication timestamp, notes, archive URL under
   `https://github.com/aheabzc-prog/zyte-releases/releases/download/<tag>/zyte-windows-x64.zip`,
   actual archive size, actual archive SHA-256, and actual per-file SHA-256
   hashes for `zyte.exe` and `zyte-updater.exe`.
6. Validate the manifest against [`../metadata/manifest.schema.json`](../metadata/manifest.schema.json)
   (with its channel marked `published: true` only in the publication work
   copy) and check product, channel, version/tag agreement, image/artifact
   names, and checksum formatting.
7. Sign the exact manifest bytes using the signing tool and
   `ZYTE_UPDATE_SIGNING_KEY`, producing `zyte-update-manifest.json.sig`, and
   self-verify the signature with the embedded public key before proceeding.
8. Generate `SHA256SUMS.txt` from the final files (update archive, portable
   bundle, installer, manifest, and signature).
9. Confirm that all six assets exist, are non-empty, and that no placeholder
   metadata is part of the release payload.

## 5. Publishing to the public repository

Publishing is performed by the private source repository's release job using
a credential scoped only to the public `zyte-releases` repository. The public
repository itself does not need any secret or write workflow for normal use.

1. **Repository coordinates:** Set the target repository variable (for example
   `ZYTE_RELEASES_REPOSITORY`) to `aheabzc-prog/zyte-releases` using the real
   GitHub owner.
2. **Least-privilege publishing credential:** Prefer a GitHub App installed
   only on `zyte-releases` with repository permission **Contents: Read and
   write** and no administration, workflow, issue, or secret-management
   permissions. A fine-grained personal access token limited to the single
   public repository with **Contents: Read and write** is an alternative when
   an App is not practical. Store the credential only in the private
   repository's GitHub Actions secrets; never commit it, print it, or embed it
   in ZYTE.
3. **Create or update the GitHub Release:** Publish the release in
   `aheabzc-prog/zyte-releases` under the matching `v...` tag with all six assets.
   Mark it as a prerelease only for semantic prerelease tags. Use the public
   release notes.
4. **Verify the uploaded release:** After upload, confirm the remote release
   has exactly the expected asset names, byte sizes, and digests reported by
   GitHub, and that the release tag, target commit, and notes match. Do this
   without executing release binaries in the publishing job.
5. **Update channel metadata:** Populate only the matching channel file:
   - Stable tag update `metadata/stable.json`.
   - Prerelease tag update `metadata/prerelease.json`.
   Replace the placeholder values with the actual verified release data, set
   `"published": true`, `"placeholder": false`, `"status": "published"`, and
   fill `release` with version, tag, channel, release date, title, notes,
   `minimum_supported_version` (or `null`), supported OS/architecture
   (`windows` / `x86_64` for current releases), `release_page_url`, signature
   verification information, and the artifact list with real sizes and
   SHA-256 values. Validate the file against
   [`../metadata/manifest.schema.json`](../metadata/manifest.schema.json).
6. **Commit atomically and verify:** Commit the metadata update to `main` in
   `zyte-releases`. Confirm the raw metadata URLs and GitHub Release URLs are
   live and reflect the same version/tag. If any step fails before the
   verified release is fully published, stop and leave placeholder/previous
   metadata untouched; never publish invalid or placeholder release data.

## 6. Required configuration and exact missing requirements

The current project provides the intended architecture, manifest format,
verification rules, and release tooling, but the public publishing workflow is
**not yet operational** because these external inputs must be supplied by the
repository owner:

1. **Real GitHub owner:** Replace every `aheabzc-prog` placeholder with the actual
   GitHub user or organization that will own the public repository.
2. **Public repository creation:** Create `aheabzc-prog/zyte-releases` (public)
   and upload the contents of `public/`. Enable Issues and private
   vulnerability reporting for the public repository.
3. **Public signing key synchronization:** Confirm the signing seed stored as
   the private repository's `ZYTE_UPDATE_SIGNING_KEY` secret derives the public
   key embedded in ZYTE and listed in the metadata documentation. The seed
   must remain an Actions secret.
4. **Publishing credential:** Create the GitHub App or fine-grained token with
   Contents write access limited to `zyte-releases`, and store its credentials
   in the private repository's Actions secrets (recommended names:
   `ZYTE_RELEASES_APP_ID`, `ZYTE_RELEASES_INSTALLATION_ID`,
   `ZYTE_RELEASES_APP_PRIVATE_KEY`, or a single
   `ZYTE_RELEASES_PUBLISH_TOKEN` for a fine-grained token).
5. **Repository variable:** Configure `ZYTE_RELEASES_REPOSITORY` (for example
   `aheabzc-prog/zyte-releases`) in the private repository's Actions variables.
6. **Private CI workflow update:** Extend the private release job to publish to
   the public repository and update the channel metadata as described in
   section 5. No public workflow is committed until these credentials and the
   target repository exist; a workflow that could silently publish placeholder
   or invalid assets is intentionally avoided.
7. **Product metadata reconciliation:** The public proprietary license notice
   contains `[YEAR] [COPYRIGHT OWNER]` placeholders and must be completed by
   the owner. The private project's licensing metadata and packaged `LICENSE`
   file must also be made consistent with the intended proprietary terms
   before publishing official binaries. Windows Authenticode code signing for
   the installer/executables is not currently configured; plan for it if
   SmartScreen/publisher reputation is required. The Ed25519 manifest signature
   protects update authenticity independently of Authenticode.
8. **Manual smoke test:** Before treating a published release as stable, test
   installation, bundled runtime import, update check/download/install,
   rollback/failure handling, and complete uninstall on a real Windows x64
   machine. CI alone does not launch the GUI.

## 7. Withdrawal and incident handling

If a published release has an integrity, security, or severe functional
problem:

1. Remove or replace the affected GitHub Release assets only under controlled
   maintainer access; do not silently overwrite assets under an existing tag.
2. Update the affected channel metadata to `"published": false`,
   `"placeholder": false`, `"status": "withdrawn"`, `"release": null` (and a
   clear `message`), validate it against the schema, and publish the new
   metadata commit promptly. Leave the other channel untouched.
3. Preserve unaffected releases and notify users through the repository issue
   tracker/release notes without exposing exploit details or credentials.
4. Rotate credentials immediately if a publishing token, GitHub App key, or
   signing secret may have been exposed. Remember that changing the Ed25519
   signing key requires embedding a new public key in a ZYTE update signed by
   the old key (or a controlled manual update) and updating the public schema
   documentation.

