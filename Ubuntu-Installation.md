# Ubuntu installation — development track

[← Preparation](Requirements-and-Preparation) · [Configuration →](Server-Configuration)

> **Development preview** for vanilla servers. Use an isolated Ubuntu 24.04 LTS x86-64 machine with systemd, sudo and Python 3, with at least 20 GiB free under `/opt`.

## Install

1. Get the current source from the [repository](https://github.com/djacidfx/Rust-Server-Installer) and extract it. Open a terminal in that folder.
2. Run:

```bash
sudo bash ubuntu-install.sh
```

3. Press Enter for **Install**, then Enter for **Quick Start**, and name the server. Leave the owner blank unless you have your own Steam64 ID.
4. Quick Start keeps the game on this computer. Choose **Advanced** and `0.0.0.0` for network play only on a protected network.
5. Read the preview and type `INSTALL`. Read the Steam license and decide whether to agree. The download can take several minutes.
6. Start the server, then on the same PC press **F1** in Rust and enter `client.connect 127.0.0.1:28015`.

The server runs as the unprivileged `rustserver` account under `/opt/rustserver`.

## Manage

Run `sudo rustctl` for the menu, or use a command: `status`, `logs`, `start`, `stop`, `restart`, `backup`, `snapshots`, `verify`, `restore`, `check`, `update`, `rollback`, `wipe`, `wipes`, `schedule`, `startup`, `retention`, `export`, `import` and `instances`. Stop waits for a new automatic save before shutting down, and leaves Rust running if none appears. A plain `systemctl stop` has no save check.

## Several servers

After the first install, add another with `sudo bash ubuntu-install.sh --instance NAME` and manage it with `sudo rustctl --instance NAME`. Each needs its own ports, disk space and memory.

## Modded servers on Ubuntu

The Ubuntu installer supports vanilla servers only. To run Oxide/uMod or Carbon on Linux, follow the framework publisher's current Linux instructions on a server you manage yourself, and verify that the framework loads before adding plugins. See [modded setup](Modded-Server-Setup).

## Headless servers

A headless machine has no graphical browser. Documentation and optional support links must remain accessible as plain paths/URLs. Do not require desktop packages solely to run the server.

## Firewall and router caution

Do not assume opening a host firewall port also configures an upstream router or cloud firewall. Follow [Networking & connections](Networking-and-Connections) and validate from an independent client.

## Verification after installation

Check the installed build, log output, that a world save is created, stop and start behavior, a backup you have verified and restored, and a real client connection. The [Ubuntu guide](https://github.com/djacidfx/Rust-Server-Installer/blob/main/ubuntu/README.md) covers recovery.
