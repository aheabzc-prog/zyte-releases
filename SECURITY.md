# Security Policy

## Supported versions

No public ZYTE release has been published yet. After the first public release,
security fixes are provided for the latest stable release on the supported
platform (currently Windows x64). Prerelease builds are provided for testing
and are not supported for security updates.

## Reporting a vulnerability

Do not report security vulnerabilities in a public issue, discussion, or pull
request.

Once this repository exists at `https://github.com/aheabzc-prog/zyte-releases`,
report vulnerabilities privately through GitHub's private vulnerability
reporting / Security Advisories feature:

`https://github.com/aheabzc-prog/zyte-releases/security/advisories/new`

The repository owner must enable private vulnerability reporting in the
repository settings. If that channel is not enabled yet, open a minimal
public issue asking the maintainers to enable private security reporting; do
not include vulnerability details, exploit steps, or sensitive data in that
issue.

Replace `aheabzc-prog` with the real GitHub owner before using these links.

Please include:

- Affected ZYTE version and whether it came from the installer or portable
  bundle.
- Windows version and architecture.
- A clear description of the issue and its security impact.
- Minimal reproduction steps or a proof of concept that does not contain
  real credentials or private user data.
- Relevant logs with secrets, tokens, API keys, aheabzc-progs, and personal paths
  redacted.

Never include passwords, API keys, access tokens, signing keys, certificates,
or private configuration files in a report or attachment.

## Scope

In scope:

- ZYTE release artifact integrity and authenticity.
- Update manifest Ed25519 signature verification, checksum verification, archive
  extraction, and update/rollback handling.
- Installer and complete uninstall behavior.
- Managed OpenCode runtime download/verification and process handling.
- Accidental exposure of credentials or user data by ZYTE.
- Security issues in the public distribution repository's metadata or links.

Out of scope:

- Vulnerabilities in user-managed OpenCode installations or third-party
  provider services; report those to the respective upstream project.
- Issues requiring a compromised local machine, physical access, or
  unsupported/prerelease builds.
- Social engineering or denial-of-service reports without a concrete ZYTE
  security impact.

## Release verification information

Application updates are signed with Ed25519. The update manifest
(`zyte-update-manifest.json`) is published together with its Base64 detached
signature (`zyte-update-manifest.json.sig`); ZYTE embeds the corresponding
public key and rejects manifests whose signature does not verify. The current
public key (hex) is published in [`metadata/stable.json`](metadata/stable.json),
[`metadata/prerelease.json`](metadata/prerelease.json), and
[`docs/UPDATES.md`](docs/UPDATES.md).

No private signing keys, publishing tokens, or credentials are stored in this
public repository or embedded in ZYTE binaries.

This policy and the public metadata design are not a promise of a bug bounty
or response-time guarantee. Do not test against third-party systems or user
data.

