# Release status, known issues and what is next

[Home](Home) · [Windows](Windows-Installation) · [Ubuntu](Ubuntu-Installation) · [Troubleshooting](Troubleshooting)

**Current version: 2.0.0-rc.1, a release candidate.** It has been tested with real servers on one Windows 11 and one Ubuntu 24.04 virtual machine. No player has joined yet, and internet hosting is untested.

- [Download 2.0.0-rc.1](https://github.com/djacidfx/Rust-Server-Installer/releases/tag/v2.0.0-rc.1) (GitHub may still label the 2023 batch installer "Latest"; it is retired, legacy and unsupported, and a different program)
- [Product page](https://wildcatstudio.us/rust-server-installer/)
- [Online Administrator Handbook](https://wildcatstudio.us/rust-server-installer/handbook/)
- [What has and has not been tested](https://github.com/djacidfx/Rust-Server-Installer/blob/main/docs/PLATFORMS.md)

## Known issues in 2.0.0-rc.1

Read these before you learn them the expensive way.

### Ubuntu: a reboot does not save the world

A reboot, shutdown or `systemctl stop` ends the game without a save. You can lose the play since the last automatic save, up to about a minute. Run `sudo rustctl stop` first.

### Windows: switching frameworks leaves your plugins behind

`framework` does not carry plugins, their settings or data when you switch or remove a framework, and its confirmation does not say so. The old files stay in the `previous` installation only until a later update or switch sets it aside; `cleanup` then deletes that copy.

- Before switching, copy `game\oxide` or `game\carbon` (and `game\HarmonyMods` and `game\HarmonyConfig`, if present) somewhere outside the server folder.
- Already switched? Copy what you need out of `previous\game` before you run `update`, `framework` or `cleanup`. `rollback` also brings the old installation back, **with its earlier saves**.
- `HarmonyMods` and `HarmonyConfig` are not carried by `update` either.

### Windows: Carbon updates itself

Carbon's own updater is left switched on. A server start can replace Carbon's files with downloads that no checksum has checked.

## Linux, Ubuntu and modding

Rust dedicated servers on Linux, Ubuntu included, run Oxide/uMod and Carbon. **2.0.0-rc.1 does not install or manage them on Ubuntu.** The automation is built in the development version and is not released. On a server rc.1 manages, adding a framework by hand stops the manager updating or rolling it back.

## Built, but not released

These are in the source on `main`. **They are not in any download**, and most have only automated tests behind them.

- Both platforms: uninstall, rename, clone, archive, Server Doctor and support report.
- Windows: crash restart with limits; plugin listing, disable and enable; plugin files carried across framework changes and included in backups; Carbon self-update switched off.
- Ubuntu: Oxide/uMod, Carbon, custom maps and plugin management; local server console and player moderation; saving on shutdown and reboot; settings editor, presets, saved maps and rotation; network report.

The platform guides on `main` describe these too. For your download, use the [Windows 2.0.0-rc.1 guide](https://github.com/djacidfx/Rust-Server-Installer/blob/v2.0.0-rc.1/windows/README.md) or the [Ubuntu 2.0.0-rc.1 guide](https://github.com/djacidfx/Rust-Server-Installer/blob/v2.0.0-rc.1/ubuntu/README.md).

## Planned

Not available: the Windows settings editor and map rotation (in review), player and performance history, notifications and automatic updates. Progress is tracked in [issue #50](https://github.com/djacidfx/Rust-Server-Installer/issues/50). No dates are promised.
