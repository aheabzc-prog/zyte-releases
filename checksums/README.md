# Checksums and Integrity Verification

> **No public ZYTE release has been published yet.** This directory contains
> no checksum records for unreleased or fabricated artifacts. Checksums are
> generated and published only with real, verified releases.

## Where official checksums live

For each official release in `aheabzc-prog/zyte-releases`, SHA-256 checksums are
generated automatically during the release process and attached to the GitHub
Release as `SHA256SUMS.txt`. The signed update manifest
(`zyte-update-manifest.json`) also contains:

- The exact size and SHA-256 of `zyte-windows-x64.zip`.
- Per-file SHA-256 hashes for `zyte.exe` and `zyte-updater.exe` inside the
  update archive.
- A detached Ed25519 signature in `zyte-update-manifest.json.sig` verified
  with ZYTE's embedded public key.

`SHA256SUMS.txt` uses lowercase hexadecimal hashes and two spaces before each
file name, compatible with common checksum tools:

```text
<64-character-lowercase-sha256>  <asset-filename>
```

The release's `SHA256SUMS.txt` covers the release files:

- `zyte-windows-x64.zip`
- `zyte-windows-x64-portable.zip`
- `zyte-setup-windows-x64.exe`
- `zyte-update-manifest.json`
- `zyte-update-manifest.json.sig`

## Verify downloads on Windows

Download the release assets and `SHA256SUMS.txt` from the same official GitHub
Release into one folder. In PowerShell, run from that folder:

```powershell
$checksums = Get-Content .\SHA256SUMS.txt
foreach ($line in $checksums) {
    if ($line -match '^([0-9a-f]{64})  (.+)$') {
        $expected = $Matches[1]
        $name = $Matches[2]
        if (-not (Test-Path -LiteralPath (Join-Path . $name))) {
            throw "Missing file: $name"
        }
        $actual = (Get-FileHash -Algorithm SHA256 -LiteralPath (Join-Path . $name)).Hash.ToLowerInvariant()
        if ($actual -ne $expected) {
            throw "Checksum mismatch for $name"
        }
        Write-Host "OK  $name"
    }
}
```

Alternative single-file check using Windows' built-in tool:

```text
certutil -hashfile zyte-setup-windows-x64.exe SHA256
```

Compare the output with the corresponding line in `SHA256SUMS.txt`.

## Signature verification information

- Manifest asset: `zyte-update-manifest.json`
- Signature asset: `zyte-update-manifest.json.sig`
- Algorithm: Ed25519
- Signature encoding: Base64 detached signature over the exact bytes of the
  manifest file
- Current public key (32 bytes, lowercase hex):
  `2ce348308f5bc857760ce1557000f5c85adedd112fd65ff97abd7b138b830a1d`
- Public verification metadata:
  [`../metadata/stable.json`](../metadata/stable.json),
  [`../metadata/prerelease.json`](../metadata/prerelease.json), and the full
  fields in [`../docs/UPDATES.md`](../docs/UPDATES.md).

ZYTE verifies the signature before trusting any manifest content. When
downloading manually, verify `SHA256SUMS.txt` hashes and treat files with
unexpected hashes or invalid signatures as untrusted; do not run them. See
[`../SECURITY.md`](../SECURITY.md) for reporting integrity problems.

## Rules for this directory

- Never commit checksum entries for artifacts that do not exist.
- Never invent hashes, signatures, versions, or download URLs.
- Never distribute checksums through unofficial mirrors.
- Do not edit `SHA256SUMS.txt` by hand; regenerate it from verified release
  artifacts in the trusted private release pipeline.

