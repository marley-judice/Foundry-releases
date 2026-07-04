# Foundry — Releases

This repository is the **public release channel** for [Foundry](https://pagefifty.com). It holds only built artifacts — nothing else:

- `Foundry-<version>-arm64.dmg` — the installer (first install / manual download)
- `Foundry-<version>-arm64-mac.zip` — the update payload (electron-updater applies this in place)
- `latest-mac.yml` — the update feed the app polls to learn what the newest version is

The application source code is **private** and lives elsewhere. This repo exists so that installed copies of Foundry can check for and download updates from a public, unauthenticated endpoint, while the source stays closed.

Releases are signed with a Developer ID certificate and notarized by Apple, so they install without a Gatekeeper warning.

Downloads are on the [Releases](https://github.com/marley-judice/Foundry-releases/releases) page.
