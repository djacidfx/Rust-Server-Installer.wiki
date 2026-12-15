# Ubuntu installation

[← Preparation](Requirements-and-Preparation) · [Configuration →](Server-Configuration)

> **Release candidate** for vanilla servers. Use Ubuntu 24.04 LTS x86-64 with systemd, sudo and Python 3, and at least 20 GiB free under `/opt`. See [what has and has not been tested](https://github.com/djacidfx/Rust-Server-Installer/blob/main/docs/PLATFORMS.md).

The [online Administrator Handbook](https://wildcatstudio.us/rust-server-installer/handbook/#ubuntu) shows every step with screenshots.

## Install

1. Download the Ubuntu archive and `SHA256SUMS` from the [recommended 2.0.0-rc.2 pre-release](https://github.com/djacidfx/Rust-Server-Installer/releases/tag/v2.0.0-rc.2), check it with `sha256sum`, and extract it. Open a terminal in that folder.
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

> **Saving on reboot.** 2.0.0-rc.2 asks a running game to save before a reboot, shutdown or `systemctl stop`; this is not yet qualified on a real system, so `sudo rustctl stop` first is still the safer habit. In 2.0.0-rc.1 a reboot does not save at all.

## Upgrading and uninstalling

To upgrade, stop every server, then run `sudo bash ubuntu-install.sh --upgrade` from the newer archive and type `UPGRADE`. To remove a server use `uninstall`; the [Ubuntu guide](https://github.com/djacidfx/Rust-Server-Installer/blob/v2.0.0-rc.2/ubuntu/README.md) explains what it keeps.

## Several servers

After the first install, add another with `sudo bash ubuntu-install.sh --instance NAME` and manage it with `sudo rustctl --instance NAME`. Each needs its own ports, disk space and memory.

## Modded servers on Ubuntu

Rust servers on Linux, Ubuntu included, run Oxide/uMod and Carbon, and 2.0.0-rc.2 installs and manages both. This has not been qualified on a real system yet, so try it on a disposable server. 2.0.0-rc.1 does not manage them on Ubuntu. See [modded setup](Modded-Server-Setup).

## Headless servers

A headless machine has no graphical browser. Documentation and optional support links must remain accessible as plain paths/URLs. Do not require desktop packages solely to run the server.

## Firewall and router caution

Do not assume opening a host firewall port also configures an upstream router or cloud firewall. Follow [Networking & connections](Networking-and-Connections) and validate from an independent client.

## Verification after installation

Check the installed build, log output, that a world save is created, stop and start behavior, a backup you have verified and restored, and a real client connection. The [Ubuntu guide](https://github.com/djacidfx/Rust-Server-Installer/blob/v2.0.0-rc.2/ubuntu/README.md) covers recovery.
