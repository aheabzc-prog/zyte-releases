# Distribution Architecture

ZYTE separates private development from public software distribution. This
repository (`aheabzc-prog/zyte-releases`) is the public distribution repository; it
contains public documentation, release metadata, and GitHub Releases assets,
not ZYTE source code.

## 1. Two repositories, two responsibilities

### Private source repository (not published)

- Contains all proprietary ZYTE source code, tests, internal documentation,
  build configuration, and packaging scripts.
- Runs development CI and release build/packaging workflows.
- Is accessible only to authorized maintainers and automation.
- Never becomes public and never publishes source code to the distribution
  repository.

### Public distribution repository (`aheabzc-prog/zyte-releases`)

- Contains this README, public documentation, security policy, proprietary
  license notice, issue templates, and public metadata.
- Hosts compiled installers, portable bundles, and update archives only as
  GitHub Release assets.
- Hosts release notes, signed update manifests, detached signatures, and
  SHA-256 checksums per release.
- Contains no proprietary source code, private configuration, credentials,
  API keys, signing keys, or publishing tokens.

## 2. Release flow

```text
Private source repository
  developer pushes release tag vX.Y.Z (or prerelease tag)
        |
        v
Private GitHub Actions (Windows x64)
  1. Verify tag/version match and run format/lint/check/tests/build
  2. Acquire official OpenCode CLI from anomalyco/opencode when bundling
     (checksum + API digest + structure verification)
  3. Package installer, portable bundle, strict update archive
  4. Generate update manifest, sign it with Ed25519, generate checksums
  5. Validate artifacts and metadata before any publication
        |
        |  least-privilege publish credential (GitHub App or fine-grained token)
        v
Public GitHub repository aheabzc-prog/zyte-releases
  6. Publish GitHub Release with the six verified assets
  7. Verify uploaded assets; update stable.json OR prerelease.json only
  8. Commit channel metadata to public main
        |
        v
Installed ZYTE applications
  9. Check GitHub Releases API / raw channel metadata without authentication
 10. Verify Ed25519 manifest signature with embedded public key
 11. Download update archive, verify SHA-256/size, stage and verify files
 12. Replace through zyte-updater.exe helper with backup, startup check, rollback
```

No public release exists yet, and the publishing step from the private
repository is not configured until the owner provides the missing repository
coordinates, publishing credential, and signing secret documented in
[`RELEASE_PROCESS.md`](RELEASE_PROCESS.md).

## 3. Trust boundaries and verification

- **Release authenticity:** Each update is described by
  `zyte-update-manifest.json`, signed with Ed25519 over its exact bytes. ZYTE
  embeds the public key (`2ce348308f5bc857760ce1557000f5c85adedd112fd65ff97abd7b138b830a1d`)
  and verifies the detached Base64 signature before trusting version, URLs,
  hashes, or notes. Only the private signing infrastructure holds the seed,
  supplied as the `ZYTE_UPDATE_SIGNING_KEY` GitHub Actions secret.
- **Transport and origin:** Clients retrieve releases only from the canonical
  public repository (`aheabzc-prog/zyte-releases`). Asset URLs are reconstructed
  from allowlisted repository/tag/asset names and must match GitHub Release
  metadata; arbitrary URLs from untrusted input are rejected.
- **Integrity:** Downloads are checked against exact size and SHA-256 from the
  verified manifest. Archives are extracted strictly by allowlist (only
  `zyte.exe` and `zyte-updater.exe` at the root for updates), with path
  traversal, absolute paths, unexpected entries, entry-count limits, size
  limits, and invalid executable headers rejected. Per-file SHA-256 hashes are
  verified before staging/installation.
- **Safe replacement:** Staged updates are applied by `zyte-updater.exe`, which
  validates the target installation directory, waits for ZYTE to exit, backs up
  existing files, replaces them, relaunches with a one-time startup token, and
  rolls back if the startup check fails. Settings live in `%APPDATA%\ZYTE` and
  are not replaced by an application update.
- **Provable integrity limits:** The Ed25519 signature protects update
  manifests and, through verified hashes, release artifacts. Windows
  Authenticode code signing of executables/installers is not currently part of
  the configuration; Windows may show unknown-publisher/SmartScreen prompts
  until signing is added. TLS and GitHub access control protect transport and
  hosting; no system can protect a machine already compromised locally.
- **Least privilege:** The private release job receives only the secrets needed
  for its job. Publishing credentials are scoped to `aheabzc-prog/zyte-releases`
  with Contents write access only (prefer a GitHub App installed only on that
  repository; a fine-grained personal access token limited to that repository
  is an alternative). No administration, workflow, or secret-management
  permissions are needed for publishing. Never use long-lived credentials in
  the public repository's code or in ZYTE binaries.
- **No untrusted execution during publishing:** The release pipeline validates
  downloaded OpenCode assets by checksum/API digest/archive structure before
  any optional version probe, and never executes untrusted release artifacts or
  user-submitted files. Published ZYTE binaries are built only from the
  trusted private source commit.

## 4. Metadata and channel independence

Public metadata lives in `metadata/`:

- `stable.json`: stable channel descriptor.
- `prerelease.json`: prerelease channel descriptor.
- `manifest.schema.json`: JSON Schema (draft-07) validating both channel files,
  with separate placeholder, published, and withdrawn states. Both current
  files are clearly marked placeholders (`published: false`,
  `placeholder: true`, `release: null`) because no public release exists.

Clients can retrieve public data without GitHub authentication from GitHub
Releases API (`https://api.github.com/repos/aheabzc-prog/zyte-releases/releases/latest`
for stable) or raw metadata (`raw.githubusercontent.com`). The public files
support product identifier, application version, channel, release date,
title, notes, minimum supported version, supported operating systems and
architectures, artifact names/URLs/SHA-256 checksums, per-file hashes,
signature verification information, and release page URL. Extra properties are
allowed so future platforms and update mechanisms can be added additively.

Stable and prerelease channels are independent: `stable.json` never points at
a prerelease version, `prerelease.json` only describes semantic prereleases,
and updating one file never modifies the other. Prereleases are considered by
ZYTE only when prerelease updates are enabled.

## 5. Separation of ZYTE and OpenCode distribution

| Aspect | ZYTE application | OpenCode CLI |
| --- | --- | --- |
| Upstream owner | ZYTE copyright owner | Separate official `anomalyco/opencode` project |
| Public distribution | `aheabzc-prog/zyte-releases` GitHub Releases | Official OpenCode releases from `anomalyco/opencode` |
| Contents in this public repository | Documentation, metadata, checksums, signatures info only | No OpenCode binaries or configuration |
| Release lifecycle | Signed ZYTE updates and Downloads & Updates tab | Independently installed/updated/removed by ZYTE's managed runtime system |
| Update coupling | Updating ZYTE never automatically updates OpenCode | Managed OpenCode operations are separate from ZYTE app updates |
| Ownership boundary | ZYTE installation files and its own settings | Managed runtime under `%LOCALAPPDATA%\ZYTE\runtime\opencode`; user-managed OpenCode is never modified |

The optional bundled OpenCode CLI in the installer/portable bundle comes
directly from the official upstream release, verified by checksum and archive
structure, and is imported into the managed runtime on first launch. No
OpenCode source, API keys, user credentials, developer credentials, private
OpenCode configuration, user-specific settings, or private runtime data are
stored in this public repository. ZYTE does not embed provider API keys.

## 6. Local data ownership

| Location | Owner and purpose |
| --- | --- |
| `%LOCALAPPDATA%\Programs\ZYTE` | Default per-user installation directory (executables, docs, bundled runtime before import). |
| `%APPDATA%\ZYTE\config.toml` | User settings, theme/font size, `[opencode]` settings, and update preferences. |
| `%LOCALAPPDATA%\ZYTE\runtime\opencode` | ZYTE-managed OpenCode versions, ownership manifests, `current.json`, staging. |
| `%LOCALAPPDATA%\ZYTE\logs`, `downloads`, `updates`, `state`, `data`, `tmp` | ZYTE logs, downloads, staged updates/backups/helper, startup markers, application data, temporary files. |
| User-managed OpenCode binaries/config | Owned by the user; ZYTE never overwrites or deletes them. |
| User projects and files | Owned by the user; never removed by updates or uninstall. |

Complete uninstall stops only OpenCode processes whose executable path is
inside ZYTE's managed runtime, removes the managed runtime and ZYTE-owned
local directories, removes ZYTE executables and verified ZYTE shortcuts and
integration entries pointing to the installation, and removes `%APPDATA%\ZYTE`
only when the user explicitly confirms settings/app-data removal. It writes a
report of remaining files to `%TEMP%\zyte-uninstall-report.txt` and schedules
locked running helper copies for deletion on reboot.

## 7. Current limitations

- No public release has been published; both channel metadata files are
  placeholders.
- The public repository contains no active publishing workflow. The private
  release pipeline must be configured with the actual public repository
  owner, a least-privilege publishing credential, and the signing secret as
  listed in [`RELEASE_PROCESS.md`](RELEASE_PROCESS.md) and
  [`../.github/workflows/README.md`](../.github/workflows/README.md).
- Public metadata uses `aheabzc-prog` as an explicit placeholder until the owner
  creates the repository and replaces it.
- Authenticode signing and public support SLAs are not configured; see
  [`RELEASE_PROCESS.md`](RELEASE_PROCESS.md) and [`../SECURITY.md`](../SECURITY.md).

