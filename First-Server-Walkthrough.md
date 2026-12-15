# Your first Rust server — beginner walkthrough

[Home](Home) · [Windows](Windows-Installation) · [Ubuntu](Ubuntu-Installation) · [Modded setup](Modded-Server-Setup)

**Goal:** Go from an empty machine to a running Rust server that you can join, administer, and back up. This chapter works for people who have never hosted a game server before. It uses the Windows and Ubuntu installers, version 2.0.0-rc.2, the recommended pre-release (not yet qualified on a real system); the [online handbook](https://wildcatstudio.us/rust-server-installer/handbook/) shows the same journey with screenshots. See [what has and has not been tested](https://github.com/djacidfx/Rust-Server-Installer/blob/main/docs/PLATFORMS.md).

## 0. Decide where the server will run

**Same PC as the game:** simplest test; resources are shared. **Spare PC on your LAN:** better isolation, router configuration required for internet players. **VPS/dedicated host:** always-on but requires remote-access and provider firewall knowledge. **Managed game host:** provider handles much of the OS; may not allow this installer.

[Facepunch's official requirements](https://wiki.facepunch.com/rust/Creating-a-server) currently state **12 GB free RAM and 15 GB free disk**, with SSD/NVMe strongly preferred. Large maps, plugins, logs, and backups need additional capacity. Do not confuse free RAM with total installed RAM.

## 1. Prepare

1. Update Windows or Ubuntu, check disk space, and create a new empty installation folder.
2. Write down a short server identity, player-facing hostname, map seed/size, and intended player count.
3. Choose game UDP port **28015** and query UDP port **28017** as an *example*; keep them distinct and free. Query defaults may depend on RCON settings; set it explicitly.
4. Choose **vanilla** for the first smoke test, or follow [modded server setup](Modded-Server-Setup) for Oxide/uMod or Carbon.
5. Decide whether this is LAN-only or public. A public server may need router forwarding and cloud firewall changes.
6. Prepare a backup location outside the game directory.

## 2. Install

**Windows:** Follow [Windows installation](Windows-Installation): unblock the ZIP, extract it, double-click `Start-Installer.bat` and take Quick Start.

**Ubuntu:** Follow [Ubuntu installation](Ubuntu-Installation): run `sudo bash ubuntu-install.sh` and take Quick Start.

SteamCMD installs Rust Dedicated Server using app **258550**, anonymously. You need a Rust-owning Steam account to join as a player, not to download the dedicated server.

## 3. First start and success check

1. Check the settings in the setup summary. Do not edit `server.cfg`; change settings with `edit`.
2. Start the server and allow several minutes for initial world generation.
3. Look for a successful startup message, confirm a world save exists, and inspect logs for fatal errors.
4. On the **same computer** launch Rust, press **F1**, and enter `client.connect localhost:28015` (replace port if changed).
5. On a second LAN computer, use the server's LAN IP. Test external connectivity separately.
6. If a client cannot connect, follow [network troubleshooting](Networking-and-Connections) before buying more hardware.

## 4. Become the owner

Stop the server, then add your **real 17-digit SteamID64**. On Windows open `OpenServerManager.bat`, choose `admin`, answer `ownerid` and your ID. On Ubuntu run `sudo rustctl admin ownerid YOUR_STEAM64_ID`. Start the server, reconnect and check your permissions.

## 5. Save, back up, and test restore

Stop the server (on Ubuntu with `sudo rustctl stop`), then use the installer's **backup** and **verify**. Use **export** to keep a copy on another disk. Backups made with 2.0.0-rc.1 hold no plugin files; with any version, keep your own copy of plugins you care about. Test a restore on a disposable server. See [backups](Backups-and-Recovery). A backup that nobody has restored is a theory.

## 6. Make it public — optional

Give the host a stable LAN IP or DHCP reservation. Forward the **game and query UDP ports** to that host; keep RCON TCP closed. The installers do not use it. Test from outside the LAN. If the ISP uses CGNAT, ordinary router forwarding may not work. See [networking](Networking-and-Connections).

## 7. Add plugins only after baseline works

For a modded server, confirm the framework loaded, install one compatible plugin, inspect its logs, configure permissions, and test with a non-admin account. Then add plugins gradually. [Full modded tutorial](Modded-Server-Setup).

## 8. Before inviting players

- [ ] Game client connects.
- [ ] Server identity and map match your plan.
- [ ] Owner account works and RCON is restricted/disabled.
- [ ] Backup and test restore succeeded.
- [ ] Ports and public/private listing match your intention.
- [ ] Rules, wipe schedule, and contact information are published.
- [ ] You know how to stop, update, and recover the server.

**Next:** [daily operations](Daily-Operations-Checklist). Welcome to server administration. The players will immediately ask for more plugins.
