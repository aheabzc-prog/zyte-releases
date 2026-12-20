# Installing ZYTE

> **Status:** No public ZYTE release has been published yet. This document
> describes installation of official releases once they are available under
> [GitHub Releases](https://github.com/aheabzc-prog/zyte-releases/releases). Do
> not install binaries from unofficial mirrors or re-uploads.

## Supported platform

ZYTE currently supports **Windows x64** (64-bit x86 Windows desktop). The
installer is per-user and does not require administrator rights. Linux, macOS,
and Windows ARM64 builds are not currently published.

Exact minimum CPU, RAM, disk, and Windows version figures are not published.
Installation requires disk space for ZYTE and, if included, the bundled
official OpenCode CLI runtime (about 273 MB extracted at the time the upstream
archive was verified), plus space for settings, logs, caches, and staged
updates.

## Download only from official GitHub Releases

Once the first release is published, open:

- Latest release: `https://github.com/aheabzc-prog/zyte-releases/releases/latest`
- All releases and prereleases: `https://github.com/aheabzc-prog/zyte-releases/releases`

Replace `aheabzc-prog` with the actual GitHub owner of `zyte-releases`.

An official release publishes these assets:

| Asset | Description |
| --- | --- |
| `zyte-setup-windows-x64.exe` | Inno Setup per-user Windows installer. |
| `zyte-windows-x64-portable.zip` | Full portable bundle: `zyte.exe`, `zyte-updater.exe`, `README.md`, `LICENSE`, and the bundled runtime `runtime/opencode/opencode.exe` + `runtime/opencode/version.txt`. |
| `zyte-windows-x64.zip` | Strict self-update archive containing only `zyte.exe` and `zyte-updater.exe`. This is the archive downloaded by the in-app updater; it is not a complete portable bundle. |
| `zyte-update-manifest.json` | Signed update manifest containing version, tag, channel, archive URL, archive size and SHA-256, and per-file SHA-256 hashes for the update archive. |
| `zyte-update-manifest.json.sig` | Base64 detached Ed25519 signature over the exact bytes of `zyte-update-manifest.json`. |
| `SHA256SUMS.txt` | SHA-256 checksums of the release files. |

Release metadata is available without GitHub authentication from
[`../metadata/stable.json`](../metadata/stable.json) and
[`../metadata/prerelease.json`](../metadata/prerelease.json). Both are
currently marked `published: false` placeholders.

## Verify downloads before running

Every official release provides `SHA256SUMS.txt` with lines in this format:

```text
<64-character-lowercase-sha256>  <asset-name>
```

On Windows PowerShell, verify one or more downloaded files in the same folder
as the checksum file:

```powershell
$checksums = Get-Content .\SHA256SUMS.txt
foreach ($line in $checksums) {
    if ($line -match '^([0-9a-f]{64})  (.+)$') {
        $expected = $Matches[1]
        $name = $Matches[2]
        $actual = (Get-FileHash -Algorithm SHA256 -Path (Join-Path . $name)).Hash.ToLowerInvariant()
        if ($actual -ne $expected) { throw "Checksum mismatch for $name" }
        Write-Host "OK  $name"
    }
}
```

Also verify the release's `zyte-update-manifest.json.sig` using the embedded
public key described in [`UPDATES.md`](UPDATES.md) and
[`../SECURITY.md`](../SECURITY.md). If any hash or signature does not match,
do not run the file and report it as described in [`../SECURITY.md`](../SECURITY.md).

## Option 1: Windows installer

Run `zyte-setup-windows-x64.exe`.

- Installs ZYTE per user under `%LOCALAPPDATA%\Programs\ZYTE`.
- Requires no administrator rights.
- Installs `zyte.exe`, `zyte-updater.exe`, documentation, and the uninstaller.
- Provides a **Bundle the official OpenCode CLI runtime (recommended)** task,
  enabled by default. Clear this task to exclude the bundled runtime when you
  only want the editor or prefer to manage a different OpenCode installation.
- The optional **Create a desktop shortcut** task is unchecked by default.
  Start Menu shortcuts are created for ZYTE and its uninstaller.
- After installation, launch ZYTE from the Start Menu shortcut or installer
  completion page.

## Option 2: Portable bundle

1. Extract `zyte-windows-x64-portable.zip` to a writable folder of your choice.
2. Run `zyte.exe` from the extracted folder.
3. The bundle includes `zyte-updater.exe`, `README.md`, `LICENSE`, and the
   official bundled OpenCode CLI runtime under `runtime/opencode/`.

Portable extraction does not require the installer. ZYTE still keeps its
per-user configuration, logs, managed runtime, staged updates, and caches in
the standard Windows user locations listed below. Put the portable folder in
a location where you have write access so future signed self-updates can
replace its executables.

## First launch and data locations

ZYTE stores user data separately from user-managed OpenCode installations:

| Path | Contents |
| --- | --- |
| `%APPDATA%\ZYTE\config.toml` | ZYTE configuration: theme, window size, editor font size, AI/OpenCode settings, and update preferences. |
| `%LOCALAPPDATA%\ZYTE\logs` | Rotating ZYTE logs (`zyte.log`, 2 MB limit per file). |
| `%LOCALAPPDATA%\ZYTE\runtime\opencode` | ZYTE-managed OpenCode CLI runtime, versions, staging, and ownership manifests. |
| `%LOCALAPPDATA%\ZYTE\downloads` | ZYTE-managed downloaded update and runtime archives. |
| `%LOCALAPPDATA%\ZYTE\updates` | Staged ZYTE updates, helper copies, and backups. |
| `%LOCALAPPDATA%\ZYTE\state` | Update startup-verification markers and state records. |
| `%LOCALAPPDATA%\ZYTE\data`, `tmp` | ZYTE application data and temporary files. |
| `%LOCALAPPDATA%\Programs\ZYTE` | Default per-user installation folder. |

On first launch, if the bundled `runtime/opencode` folder is present, ZYTE
imports its official `opencode.exe` into the managed runtime directory. ZYTE
verifies runtime files and ownership records before using or replacing them.

Lite Mode needs no AI provider and works without OpenCode. AI Mode is opt-in
and starts a local OpenCode server only when you start it. Provider API keys
or credentials configured by you for OpenCode are not embedded in ZYTE and
are not included in releases or public metadata.

## Updating and uninstalling

- **Updates:** Use the in-app **Downloads & Updates** tab or download a newer
  official release. See [`UPDATES.md`](UPDATES.md).
- **OpenCode CLI:** Managed independently from ZYTE under the **OpenCode CLI**
  section of Downloads & Updates. Updating ZYTE does not automatically update
  OpenCode.
- **Uninstall:** Use Windows **Settings > Apps > ZYTE > Uninstall**, the Start
  Menu uninstaller, or the **Uninstall** section in Downloads & Updates.
  Uninstall removes only ZYTE-owned files and integration entries. It stops
  only OpenCode processes running from ZYTE's managed runtime, preserves your
  projects, credentials, user-managed OpenCode installations, and unrelated
  configuration, and asks separately whether to remove `%APPDATA%\ZYTE`
  settings and app data. A report of anything that could not be removed is
  written to `%TEMP%\zyte-uninstall-report.txt`.

