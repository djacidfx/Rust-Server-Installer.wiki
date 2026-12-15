# Requirements and preparation

[← Home](Home) · [Windows →](Windows-Installation) · [Ubuntu →](Ubuntu-Installation)

## Before installing

- Use a computer you control, with administrative access when dependencies or services require it.
- Ensure a stable internet connection to download SteamCMD and Rust Dedicated Server (Steam app **258550**).
- Allow generous free disk space for downloads, worlds, logs, plugins, and **separate backups**.
- Plan memory and CPU capacity for your target player count, map size, and mods. Facepunch's [official Rust server requirements](https://wiki.facepunch.com/rust/Creating-a-server) currently specify **12 GB free RAM** and **15 GB free disk**, with SSD/NVMe highly preferred. Large maps and modded servers need additional headroom; 12 GB free RAM is not a total-system-RAM recommendation.
- Choose an installation directory that does not contain irreplaceable data.
- Decide whether your server will be local-only, LAN, or public internet-facing.
- Choose a server identity, hostname, world size/seed, player limit, and ports.
- Have your own SteamID64 available if you want owner permissions.
- The installer does not offer RCON and needs no password from you. Do not edit `server.cfg` to turn it on.

## Preflight checklist

1. Back up any existing Rust identity folder, configuration, and plugins.
2. Check free disk space on both the install volume and backup destination.
3. Confirm that another Rust instance is not using your proposed ports.
4. Determine whether your ISP uses CGNAT if you need internet players.
5. Confirm that you downloaded the release archive, not GitHub's "Source code" file, and check it against `SHA256SUMS`.
6. Prefer a non-production test server for new installer versions.

## Version awareness

Download the Windows or Ubuntu archive from the [2.0.0-rc.1 pre-release](https://github.com/djacidfx/Rust-Server-Installer/releases/tag/v2.0.0-rc.1). GitHub may still label the older 2023 batch installer "Latest"; it is retired, legacy and unsupported, and a different program.

## Terminology

**Server identity:** Directory namespace for world/configuration data. **World seed:** Input to procedural world generation. **Map wipe:** Removes selected world-save data. **Blueprint wipe:** Resets learned blueprints where supported. **RCON:** Remote console administration; treat access as privileged. **SteamCMD:** Valve's command-line Steam distribution client.

> **Rule of thumb:** If the only copy of your world is in the directory you are about to wipe, you do not have a backup. You have a countdown.
