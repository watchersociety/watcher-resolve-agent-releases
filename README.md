# Watcher Resolve Agent releases

This public repository is the signed binary release channel for **Watcher
Resolve Agent**, the macOS application that connects an eligible Watcher
Society member's local Codex installation to their own licensed DaVinci
Resolve Studio installation.

Install only from this repository's
[Releases](https://github.com/watchersociety/watcher-resolve-agent-releases/releases)
page. Every published version includes:

- architecture-specific notarized DMG and ZIP files for Apple silicon and
  Intel Macs;
- `latest-mac.yml` for integrity-bound updates;
- a versioned release manifest with SHA-256 digests, supported macOS and
  Resolve Studio versions, and rollback information; and
- the non-secret verification readback used to authorize publication.

Do not use an unsigned attachment, a file copied from chat, or a build from a
source checkout. A missing release means that no public package has passed the
required signing, notarization, legal, clean-machine, and production-canary
gates yet.

Watcher Resolve Agent does not include DaVinci Resolve, a Blackmagic license,
provider credentials, or Watcher Music masters. Use is governed by the current
[Watcher Society Terms](https://watchersociety.com/terms) and the
version-specific local-production license delivered by the application.

Support and security reports: [Watcher Society support](https://watchersociety.com/support).
