# Release status, known issues and what is next

[Home](Home) · [Windows](Windows-Installation) · [Ubuntu](Ubuntu-Installation) · [Troubleshooting](Troubleshooting)

## 2.0.0-rc.2: Recommended prerelease

**2.0.0-rc.2 is the recommended download.** It is a pre-release, not a production-certified stable release. It passes the automated tests on Windows and Ubuntu and fixes known data-loss and security defects in 2.0.0-rc.1, but **it has not been run against a real Rust server yet. Full real-system qualification is outstanding.** Try it on a disposable server first and keep verified backups.

- [Download 2.0.0-rc.2](https://github.com/djacidfx/Rust-Server-Installer/releases/tag/v2.0.0-rc.2)
- [Product page](https://wildcatstudio.us/rust-server-installer/)
- [Online Administrator Handbook](https://wildcatstudio.us/rust-server-installer/handbook/)
- [What has and has not been tested](https://github.com/djacidfx/Rust-Server-Installer/blob/main/docs/PLATFORMS.md)
- [Release notes](https://github.com/djacidfx/Rust-Server-Installer/blob/v2.0.0-rc.2/RELEASE_NOTES.md)

## 2.0.1-beta.1: Development preview

[2.0.1-beta.1](https://github.com/djacidfx/Rust-Server-Installer/releases/tag/v2.0.1-beta.1) is for testing and feedback, on disposable servers only. It has not been run against a real Rust server.

## 2.1.0-alpha.1: Experimental remote administration preview

[2.1.0-alpha.1](https://github.com/djacidfx/Rust-Server-Installer/releases/tag/v2.1.0-alpha.1) is for testing and feedback, on disposable servers only. It has not been run against a real Rust server, and its remote features have not been tried against a real host or panel.

## 2.0.0-rc.1: Superseded, with known defects

[2.0.0-rc.1](https://github.com/djacidfx/Rust-Server-Installer/releases/tag/v2.0.0-rc.1) stays available. It was tested with real servers on one Windows 11 and one Ubuntu 24.04 virtual machine, but it has defects that rc.2 fixes. If you still run it:

- **Backup retention can delete a newer backup**, including the one just made after the clocks go back. Set retention to keep all backups and keep a copy elsewhere.
- **Ubuntu: a reboot, shutdown or `systemctl stop` does not save the world.** Run `sudo rustctl stop` first.
- **Windows: switching or removing a framework leaves plugins, settings and data behind**, and `cleanup` can later delete them. Copy `game\oxide` or `game\carbon` first.
- **Windows: `HarmonyMods` and `HarmonyConfig` are not carried** by `update` or `framework`.
- **Windows: Carbon's own updater is left on**, so a server start can replace Carbon's files with downloads that no checksum has checked.
- It does not install or manage Oxide/uMod or Carbon on Ubuntu.

## What is next

Real-system qualification of 2.0.0. No date is promised. Progress is tracked in the [issues](https://github.com/djacidfx/Rust-Server-Installer/issues).
