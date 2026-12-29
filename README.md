# MAGI Desktop Releases

Public installers and signed automatic-update files for MAGI Desktop. Application source code is maintained in a separate private repository.

## Download

Open [the latest release](https://github.com/sayfievjasurbek/MAGI-releases/releases/latest) and select the installer for your computer:

- **Windows:** `.msi` or setup `.exe` (64-bit).
- **macOS Apple Silicon:** `aarch64.dmg` for M-series Macs.
- **macOS Intel:** `x64.dmg` for Intel Macs.
- **Linux:** `.AppImage`, `.deb`, or `.rpm` (64-bit).

macOS installers are ad-hoc signed and are not Apple-notarized. This release channel targets macOS, Windows, and Linux; it does not provide an iOS app.

## Automatic updates

Install a package from this repository once. The app checks for newer versions at launch and automatically downloads and installs signed updates from this release channel. The updater manifest is [latest.json](https://github.com/sayfievjasurbek/MAGI-releases/releases/latest/download/latest.json).

If your existing installation came from the previous release channel, replace it once with an installer from here. It cannot switch channels just because the source repository changed.

Only installers, signatures, updater manifests, and release notes are published here. Signing private keys, credentials, and application source code are never published in this repository.

[Open the MAGI student website](https://magi-university-ivaz.vercel.app)
