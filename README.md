# ZYTE

ZYTE is a lightweight, native code editor for 64-bit Windows, designed to stay
responsive on low-resource machines. It provides a complete offline-capable
**Lite Mode** editor and an optional **AI Mode** that integrates with a locally
managed [OpenCode](https://github.com/anomalyco/opencode) CLI runtime.

ZYTE is **proprietary software**. This repository is the public distribution
channel for official release documentation, metadata, release notes, and
checksums. It does **not** contain ZYTE source code. See [LICENSE](LICENSE).

> **Maintainer setup note:** This repository contains the placeholder
> `aheabzc-prog` for the future GitHub owner of `zyte-releases`. Replace
> `aheabzc-prog` in this README, the metadata files, and the documentation links
> with the actual GitHub user or organization before making the repository
> public. Remove this setup note once configured.
>
> **No public release has been published yet.** The metadata files under
> [`metadata/`](metadata/README.md) are explicit placeholders; they do not
> describe downloadable artifacts. Official downloads will appear under
> [GitHub Releases](https://github.com/aheabzc-prog/zyte-releases/releases) after
> the first verified release is published.

## What ZYTE does

### Lite Mode editor

Lite Mode is the core editor and runs independently of AI Mode, OpenCode, and
any AI provider account.

- Native Windows desktop user interface with Dark, Light, and System themes.
- Multi-tab editing with line numbers, horizontal and vertical scrolling,
  undo/redo, and unsaved-change prompts when closing modified tabs or exiting.
- Syntax highlighting for Rust, JavaScript, TypeScript, Python, JSON/JSONC,
  TOML, YAML, C, C++, C#, Java, Go, HTML, CSS, Shell, Markdown, and plain text.
- Find and replace with match count, case-sensitive and whole-word options,
  match highlighting, and next/previous navigation.
- Go to Line, auto-indent on Enter, matching-bracket highlighting, and line
  commands: toggle comment, duplicate line, delete line, move line up/down,
  indent/outdent.
- Editor font zoom persisted in the user configuration.
- File open, open folder, save, save as, and close operations using native
  Windows dialogs. UTF-8 text is supported, Windows (CRLF) and Unix (LF) line
  endings are preserved, and invalid UTF-8 or binary files are rejected.
- Lazy file-explorer tree with expand/collapse, refresh, folders-first sorting,
  and active-file highlighting.
- Status bar showing cursor position, language, line ending, modified state,
  theme, mode, and version.

### Optional AI Mode and OpenCode CLI

AI Mode is opt-in and only starts or connects to a local OpenCode server when
you explicitly start it. Lite Mode never starts an OpenCode process. The
AI panel supports sessions for the open folder, streaming assistant responses,
interrupting a running response, and answering permission requests.

- ZYTE can install, update, repair, reinstall, verify, and remove a
  **ZYTE-managed** official OpenCode CLI runtime under
  `%LOCALAPPDATA%\ZYTE\runtime\opencode`.
- The Windows installer offers a bundled official OpenCode CLI runtime
  component, enabled by default and optional to exclude.
- Official OpenCode archives are downloaded only from the official
  `anomalyco/opencode` GitHub Releases source and verified before use.
- AI Mode chooses an explicitly configured OpenCode binary first, otherwise the
  verified managed runtime when preferred, then `opencode` on `PATH`. Distinct
  status messages identify not installed, executable missing, damaged, startup
  failed, provider authentication missing, and provider unavailable states.
- ZYTE does not embed provider credentials. User-managed OpenCode installations,
  provider API keys, and credentials are never modified or removed.

### Distribution and updates

- Dedicated **Downloads & Updates** tab with sections for ZYTE Application,
  OpenCode CLI, Update Preferences, and Uninstall.
- Signed application updates from GitHub Releases using a detached Ed25519
  signature over the update manifest, SHA-256 integrity checks, strict archive
  extraction, resumable downloads, staged installation, and rollback if a
  relaunched update fails its startup check.
- Stable and prerelease channels are independent. Stable releases are used by
  default; prerelease versions are offered only when prerelease updates are
  enabled.
- Updating ZYTE never automatically updates OpenCode. The managed OpenCode
  runtime is managed independently from the OpenCode CLI section.
- Complete uninstall removes only ZYTE-owned executables, managed runtime,
  caches, updates, temporary files, verified integration entries, and
  optionally ZYTE settings on explicit confirmation. It never removes projects,
  user-managed OpenCode, API keys, credentials, or unrelated files and writes a
  report of anything that could not be removed.

## Supported platforms

The current release target is **Windows x64** (64-bit x86 Windows).

- Supported operating system: Windows desktop (`windows`).
- Supported architecture: `x86_64`.
- No Linux, macOS, or Windows ARM64 builds are currently published.
- The installer installs per user under `%LOCALAPPDATA%\Programs\ZYTE` and
  does not require administrator rights.
- No minimum CPU, RAM, or disk-space figures are published; ZYTE is designed
  for low-resource machines, and the bundled optional OpenCode runtime makes
  full installers larger than the editor alone.
- ZYTE does not ship its source code; building from source is not part of the
  public distribution.

See [`docs/INSTALLATION.md`](docs/INSTALLATION.md) for installation, data
locations, and uninstall details.

## Installation

Official downloads are distributed only through this repository's
[GitHub Releases](https://github.com/aheabzc-prog/zyte-releases/releases) page.
No public release assets exist yet.

When a release is available, use one of these assets:

| Asset | Purpose |
| --- | --- |
| `zyte-setup-windows-x64.exe` | Recommended per-user Windows installer. The official OpenCode CLI runtime is bundled by default and can be excluded in the installer components. Optional desktop shortcut. |
| `zyte-windows-x64-portable.zip` | Full portable bundle containing ZYTE, its updater helper, documentation, and the bundled OpenCode runtime. Extract and run `zyte.exe`. |
| `zyte-windows-x64.zip` | Strict in-app self-update payload containing only `zyte.exe` and `zyte-updater.exe`. It is not a full portable package and is normally downloaded by ZYTE itself. |

Basic installation steps:

1. Open the [latest verified release](https://github.com/aheabzc-prog/zyte-releases/releases/latest)
   once published and download the installer or full portable bundle.
2. Compare the SHA-256 hash of every downloaded file with the release's
   `SHA256SUMS.txt`. See [`checksums/README.md`](checksums/README.md) and
   [`docs/INSTALLATION.md`](docs/INSTALLATION.md).
3. Run `zyte-setup-windows-x64.exe`, or extract
   `zyte-windows-x64-portable.zip` and run `zyte.exe`.
4. On first launch, a bundled OpenCode runtime is imported into the managed
   runtime directory if present. Lite Mode is immediately usable without an
   OpenCode installation or AI provider.

Do not download ZYTE binaries from third-party mirrors or unofficial
re-uploads. If a file is missing, has an unexpected hash, or its release does
not match the signed metadata, do not run it.

## Download and update instructions

- **Latest release:** `https://github.com/aheabzc-prog/zyte-releases/releases/latest`
- **All releases:** `https://github.com/aheabzc-prog/zyte-releases/releases`
- **Machine-readable channel metadata:** [`metadata/stable.json`](metadata/stable.json)
  and [`metadata/prerelease.json`](metadata/prerelease.json)
- **Update verification and lifecycle:** [`docs/UPDATES.md`](docs/UPDATES.md)

To update ZYTE, open **Downloads & Updates** inside ZYTE and check for updates,
or download the latest official release from GitHub Releases. Before download
or installation, ZYTE verifies the Ed25519 signature of
`zyte-update-manifest.json` using its embedded public key, then verifies the
archive size and SHA-256 checksum, extracts only the allowed executables into a
staging directory, and verifies their per-file hashes. Installation uses a
separate `zyte-updater.exe` helper that waits for ZYTE to exit, backs up the
installed files, replaces the application and updater executables, relaunches
with a one-time startup token, and rolls back if the new version fails its
startup check. User settings are preserved.

OpenCode CLI updates are separate from ZYTE application updates. A ZYTE update
does not update OpenCode. Use the OpenCode CLI section in Downloads & Updates
or the installer to manage the ZYTE-managed runtime explicitly.

## System requirements

Verified requirements for the current Windows x64 distribution:

- 64-bit x86 Windows desktop environment.
- A standard user account for per-user installation; administrator rights are
  not required by the default installer.
- Enough disk space for ZYTE plus the optional bundled OpenCode runtime
  (approximately 273 MB extracted for the official OpenCode CLI binary at the
  time of verification), and space for user settings and logs.
- Internet access is required only for update checks, AI Mode provider access
  configured in OpenCode, and installing/updating the managed OpenCode runtime.
  Lite Mode editing does not require OpenCode or AI provider credentials.

Exact minimum Windows version, CPU, RAM, and display requirements are not
separately published; do not assume compatibility with unsupported platforms
such as Linux, macOS, or Windows ARM64.

## Screenshots

Screenshots are not yet available for public distribution. The placeholders
below are reserved for verified images of the public release.

- **Screenshot placeholder 1 â€” Main editor (Lite Mode):** _Image not yet
  captured. Expected: editor window with file explorer, tab bar, syntax
  highlighting, and status bar._
- **Screenshot placeholder 2 â€” Downloads & Updates:** _Image not yet captured.
  Expected: Downloads & Updates tab showing ZYTE Application, OpenCode CLI,
  Update Preferences, and Uninstall sections._
- **Screenshot placeholder 3 â€” AI Mode panel:** _Image not yet captured.
  Expected: optional AI panel with session and status information._

Screenshots will be added only after they are captured from an official
release build. No placeholder image files are committed.

## Bug reports, feature requests, and support

- **Bug reports:** use the [GitHub issue tracker](https://github.com/aheabzc-prog/zyte-releases/issues)
  and the bug report template. Include the ZYTE version, Windows version and
  architecture, installation type (installer or portable), and concise
  reproduction steps.
- **Feature requests:** use the feature request template. There is no guarantee
  of inclusion or a support timeline.
- **Security issues:** do **not** open a public issue. Follow
  [`SECURITY.md`](SECURITY.md) for private vulnerability reporting once the
  repository is created and private reporting is enabled.
- **Secrets and private data:** never post API keys, passwords, access tokens,
  private configuration, personal file contents, or credentials in issues.
  Redact logs and paths before sharing them.
- **OpenCode itself:** OpenCode CLI is a separate project. Refer to the
  [official OpenCode repository](https://github.com/anomalyco/opencode) for its
  documentation and support channels.

Source code is proprietary and is not shared through this repository. See
[`CONTRIBUTING.md`](CONTRIBUTING.md); unsolicited source code or patch pull
requests are not accepted.

## License

ZYTE is proprietary software. Copyright and all rights are reserved by the
copyright owner identified in [LICENSE](LICENSE) (currently a placeholder to
be completed by the copyright owner). No open-source license applies to ZYTE.
The official OpenCode CLI and other third-party components are governed by
their own separate licenses.

