# Distribution

This repository distributes Magnum. Binaries are attached to [GitHub Releases](https://github.com/wenod/magnum-exp/releases), not stored in git; development happens in a private repository.

## Releases

Each version is a release tagged `vX.Y.Z`, named `Magnum X.Y.Z · Beta`, with its notes. The newest is marked latest, and [magnumade.com](https://magnumade.com) and its install scripts download from it.

- A patch version (2.10.1) is fixes and small things; a minor version (2.11.0) a change worth a headline.
- The macOS build is published first. The Linux and Windows builds are added to the same release when they finish.

## Assets

| File | Platform | What it is |
| --- | --- | --- |
| `Magnum_<version>_aarch64.dmg` | macOS, Apple silicon | Installer, signed and notarized |
| `Magnum-macos-aarch64.app.tar.gz` | macOS, Apple silicon | The app, for self-update |
| `Magnum-linux-x86_64.tar.gz` | Linux x86_64 | The app, with its `install.sh` |
| `Magnum-linux-aarch64.tar.gz` | Linux arm64 | The app, with its `install.sh` |
| `Magnum-windows-x86_64.zip` | Windows 10/11 x64 | The app (beta, not yet code-signed) |
| `magnum-node-linux-x86_64.gz`, `magnum-node-linux-aarch64.gz` | Linux | The node Magnum installs on a remote machine over SSH |
| `magnum-node-macos-aarch64.gz`, `magnum-node-macos-x86_64.gz` | macOS | The node, for remote Macs |
| `*.sig` | | Signature of the file it's named after |
| `latest.json` | | Update feed |

## Updates

`latest.json` names the newest version, its notes, and the archive and signature for `darwin-aarch64`, `linux-x86_64` and `linux-aarch64`. Magnum reads it, downloads the archive for its platform, and installs it only if the signature checks against the key built into the app. Linux appears in it once the Linux builds have landed on the release.

Windows isn't in the feed yet: the Windows build doesn't update itself. Run the installer again for a new version.

## Platform support

- **macOS**: Apple silicon
- **Linux**: x86_64 and arm64, glibc 2.35+ (e.g. Ubuntu 22.04 or newer)
- **Windows**: 10 and 11, x64 (beta)
- **Remote machines**: Linux (x86_64, arm64) and macOS, reached over SSH
