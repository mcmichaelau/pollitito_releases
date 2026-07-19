# Pollitito — Releases

Public download host for [Pollitito](https://pollitito.app), the on-device Mac
activity tracker with local-model recaps and focus scoring.

This repository holds **no source code** — only the signed release builds. See
the [latest release](https://github.com/mcmichaelau/pollitito_releases/releases/latest).

## Download

macOS on Apple Silicon:

**[Download Pollitito.dmg](https://github.com/mcmichaelau/pollitito_releases/releases/latest/download/Pollitito.dmg)**

Every build is signed with a Developer ID, notarized by Apple, and stapled, so
it opens without Gatekeeper warnings.

## Verifying a download

Each release lists the SHA-256 of its DMG. To check the file you received:

```bash
shasum -a 256 Pollitito.dmg
```
