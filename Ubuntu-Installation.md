# Ubuntu installation

[← Preparation](Requirements-and-Preparation) · [Configuration →](Server-Configuration)

> **Release candidate** for vanilla servers. Use Ubuntu 24.04 LTS x86-64 with systemd, sudo and Python 3, and at least 20 GiB free under `/opt`. See [what has and has not been tested](https://github.com/djacidfx/Rust-Server-Installer/blob/main/docs/PLATFORMS.md).

The [online Administrator Handbook](https://wildcatstudio.us/rust-server-installer/handbook/#ubuntu) shows every step with screenshots.

## Install

1. Download the Ubuntu archive and `SHA256SUMS` from the [2.0.0-rc.1 pre-release](https://github.com/djacidfx/Rust-Server-Installer/releases/tag/v2.0.0-rc.1), check it with `sha256sum`, and extract it. Open a terminal in that folder.
2. Run:

```bash
sudo bash ubuntu-install.sh
```

3. Press Enter for **Install**, then Enter for **Quick Start**, and name the server. Leave the owner blank unless you have your own Steam64 ID.
4. Quick Start keeps the game on this computer. Choose **Advanced** and `0.0.0.0` for network play only on a protected network.
5. Read the review and type `INSTALL`. Read the Steam license and decide whether to agree. The download can take several minutes.
6. Start the server, then on the same PC press **F1** in Rust and enter `client.connect 127.0.0.1:28015`.

If setup stops during the download, run the same command again and type `FINISH`.

The server runs as the unprivileged `rustserver` account under `/opt/rustserver`.

## Manage

Run `sudo rustctl` for the menu, or use a command: `status`, `logs`, `start`, `stop`, `restart`, `backup`, `snapshots`, `verify`, `restore`, `check`, `update`, `rollback`, `wipe`, `wipes`, `schedule`, `startup`, `retention`, `export`, `import`, `instances`, `cleanup`, `appearance` and `about`. The menu shows a dashboard first; `a` shows every entry, `?` gives help and `/word` searches. Stop waits for a new automatic save before shutting down, and leaves Rust running if none appears. 

> **A reboot does not save.** In 2.0.0-rc.1 a reboot, shutdown or `systemctl stop` ends the game without saving, losing up to about a minute of play. Run `sudo rustctl stop` first.

## Upgrading and uninstalling

To upgrade, stop every server, then run `sudo bash ubuntu-install.sh --upgrade` from the newer archive and type `UPGRADE`. There is no uninstall command; the [Ubuntu 2.0.0-rc.1 guide](https://github.com/djacidfx/Rust-Server-Installer/blob/v2.0.0-rc.1/ubuntu/README.md) lists the manual steps.

## Several servers

After the first install, add another with `sudo bash ubuntu-install.sh --instance NAME` and manage it with `sudo rustctl --instance NAME`. Each needs its own ports, disk space and memory.

## Modded servers on Ubuntu

Rust servers on Linux, Ubuntu included, run Oxide/uMod and Carbon. 2.0.0-rc.1 of this installer does not install or manage them on Ubuntu; that automation is [built but not released](Release-Status). For now, follow the framework publisher's current Linux instructions on a server you manage yourself, and verify that the framework loads before adding plugins. Adding one by hand to a server this installer manages stops it updating or rolling that server back. See [modded setup](Modded-Server-Setup).

## Headless servers

A headless machine has no graphical browser. Documentation and optional support links must remain accessible as plain paths/URLs. Do not require desktop packages solely to run the server.

## Firewall and router caution

Do not assume opening a host firewall port also configures an upstream router or cloud firewall. Follow [Networking & connections](Networking-and-Connections) and validate from an independent client.

## Verification after installation

Check the installed build, log output, that a world save is created, stop and start behavior, a backup you have verified and restored, and a real client connection. The [Ubuntu 2.0.0-rc.1 guide](https://github.com/djacidfx/Rust-Server-Installer/blob/v2.0.0-rc.1/ubuntu/README.md) covers recovery.
