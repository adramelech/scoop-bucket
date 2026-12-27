# MyXterm Scoop bucket

[![CI](https://github.com/adramelech/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/adramelech/scoop-bucket/actions/workflows/ci.yml)

[MyXterm](https://myxterm.org) is a free, open-source workstation for SSH, RDP, VNC, SFTP, FTP, S3, serial ports and tunnels on Windows, macOS and Linux.
This is its [Scoop](https://scoop.sh) bucket for Windows (x86_64).

## Install

```powershell
scoop bucket add myxterm https://github.com/adramelech/scoop-bucket
scoop install myxterm/myxterm
```

`myxterm` follows the newest stable release (the one GitHub marks "Latest"). For testers, `myxterm-rc` follows the
newest release, release candidates included: `scoop install myxterm/myxterm-rc`. The two keep separate data folders.

Start it from the Start menu (**Scoop Apps › MyXterm**) or run `myxterm`.

## Update and remove

```powershell
scoop update myxterm
scoop uninstall myxterm               # keeps your data
scoop uninstall myxterm --purge       # also deletes your saved sessions and settings
```

## Where your data is

Scoop installs MyXterm's portable build, which keeps everything in a `data` folder next to the program instead of your
user profile. The bucket tells Scoop to persist that folder, so it lives in `~\scoop\persist\myxterm\data` (`myxterm-rc\data` for the testers' manifest) and
survives updates and reinstalls:

```
data\
  config\              settings.toml, sessions.toml, tunnels.toml, credentials.toml
  logs\                session logs (default folder)
  cache\               temporary RDP launch files
  ssh\known_hosts      hosts trusted by MyXterm's own SSH engine
```

Saved passwords are never in `data`: they stay in Windows Credential Manager. `myxterm --paths` prints the exact paths.

## Checksums and signing

The manifest pins the SHA-256 of the `.zip` from the [GitHub release](https://github.com/adramelech/MyXterm/releases),
taken from the release's `SHA256SUMS`; Scoop checks it on every install. MyXterm's Windows builds are not code-signed
yet, so SmartScreen may ask once: **More info › Run anyway**.

## How it updates

`.github/workflows/excavator.yml` runs Scoop's `checkver` and `autoupdate` every few hours and commits the new version
and hash: `myxterm` reads GitHub's latest (stable) release, `myxterm-rc` the newest `v*` tag on the releases page. Test builds named `preview-…` are never published here. `.github/workflows/ci.yml` runs Scoop's manifest
tests and a real install, update-style reinstall and uninstall on Windows for every change.

Problems with the app: [MyXterm issues](https://github.com/adramelech/MyXterm/issues). License: Apache-2.0.
