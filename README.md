# BrowseBoard releases

This repository hosts desktop packages and automatic-update metadata. Application source remains in a separate private repository.

## Latest release

- **Windows:** [Download BrowseBoard 1.0.12](https://github.com/KALIPEM/BrowseBoard-Releases/releases/tag/v1.0.12): Windows x64 installer and portable app.
- **Mac and Linux:** [Download BrowseBoard 1.0.11](https://github.com/KALIPEM/BrowseBoard-Releases/releases/tag/v1.0.11): macOS Apple Silicon and Intel DMG/ZIP packages, and Linux x64 archive.

SHA-256 checksums are included with each release.

Installed Windows copies support automatic updates. Version 1.0.11 verifies BrowseBoard’s Ed25519 update signatures before installation. Mac, Linux and portable copies update manually.

Windows binaries are not Authenticode signed. Mac packages are ad-hoc signed, not Developer ID signed or notarized. Update signatures are separate from OS publisher signing.

[Changelog](https://browseboard.netlify.app/changelog/)
