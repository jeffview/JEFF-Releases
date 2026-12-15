# JEFF Releases

Public release assets and signed update feeds for JEFF software. No account is required to download.

## Product feeds

Each product and channel uses its own fixed feed release tag. Never use the repository-wide latest release as a product update source.

- JEFF TV Store stable: `jeff-tv-store-stable-feed/update.json`
- Isolated integration channel: `jeff-tv-store-isolated-feed/update.json` (test package only)

Product-version release tags follow `jeff-tv-store-v<version>-<code>`. Other JEFF products are not integrated yet.

Update metadata is RSA-SHA256 signed and APKs are checked against the installed app certificate. Public files do not contain publisher credentials.

JEFF TV Store is based on Aurora Store, licensed under GPLv3 or later. Each APK release provides the complete corresponding source and build instructions alongside the APK. Upstream authors and license notices are preserved.

This repository is a release distribution node, not the private development archive.
