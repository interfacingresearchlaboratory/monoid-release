# MONOid Desktop — Release Artifacts

This repository hosts signed and notarized release artifacts for the [MONOid](https://usemonoid.com) desktop app. It contains no source code.

The installed app checks this repo on launch and automatically downloads newer versions.

## What's here

Each [release](https://github.com/interfacingresearchlaboratory/monoid-release/releases) includes:

| File | Purpose |
|------|---------|
| `MONOid-x.y.z-mac.zip` | macOS app bundle (used by the auto-updater) |
| `MONOid-x.y.z.dmg` | macOS disk image (manual install) |
| `latest-mac.yml` | Update metadata (version, hash, file size) |
| `*.blockmap` | Differential download maps |

## Downloading

- **Auto-update** — If you already have MONOid installed, updates are applied automatically on launch. No action needed.
- **Manual install** — Download the latest `.dmg` from the [Releases](https://github.com/interfacingresearchlaboratory/monoid-release/releases) page.

## Update channels

- **Stable** releases (e.g. `1.0.0`) are offered to all users.
- **Prerelease** builds (e.g. `1.1.0-beta.1`) are only offered to users already running a prerelease version.

## Code signing and notarization

All macOS artifacts are signed with a Developer ID certificate and notarized by Apple. Gatekeeper will not block installation.

## Security

If you discover a security issue with the desktop app or its update mechanism, please report it to [security@usemonoid.com](mailto:security@usemonoid.com).

## Links

- [MONOid website](https://usemonoid.com)
- [Download page](https://usemonoid.com/download)
