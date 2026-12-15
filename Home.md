# WildCat Studio Rust Server Installer — Administrator Wiki

> **Recommended download: [2.0.0-rc.2](https://github.com/djacidfx/Rust-Server-Installer/releases/tag/v2.0.0-rc.2).** It is a pre-release, not a production-certified stable release, and full real-system qualification is still outstanding. Read [what has and has not been tested](https://github.com/djacidfx/Rust-Server-Installer/blob/main/docs/PLATFORMS.md), try it on a disposable server first and keep verified backups.

**[Online Administrator Handbook](https://wildcatstudio.us/rust-server-installer/handbook/)** (pictures, searchable) · **[Product page](https://wildcatstudio.us/rust-server-installer/)** · **[Release status and known issues](Release-Status)**

Welcome! This is the operations manual for installing, configuring, securing, updating, backing up, and eventually automating a Rust dedicated server without having to become a part-time archaeologist of forum posts.

## Start here

1. **New administrator?** Follow the complete [first-server walkthrough](First-Server-Walkthrough), then review [requirements and preparation](Requirements-and-Preparation).
2. Follow [Windows installation](Windows-Installation) or [Ubuntu installation](Ubuntu-Installation).
3. Review [Server configuration](Server-Configuration), then [Networking and connections](Networking-and-Connections).
4. Set up [Security and administrators](Security-and-Administrators) and [Backups and recovery](Backups-and-Recovery) **before** making destructive changes.
5. Read [Wipes and scheduling](Wipes-and-Scheduling) before trusting a schedule with your players' bases.
6. Keep [Updates and maintenance](Updates-and-Maintenance) and [Troubleshooting](Troubleshooting) handy.

## Build your first modded Rust server

**Want plugins? Start here:** [Modded server setup](Modded-Server-Setup) walks through adding a framework after a Windows installation, the Linux position, verification, and converting an existing vanilla server. Then use [free and paid plugin marketplaces](Plugin-Marketplaces), [plugin installation and configuration](Installing-and-Configuring-Plugins), [permissions and commands](Plugin-Permissions-and-Commands), and [modded server operations](Modded-Server-Operations).

> Free plugins can be excellent. Paid plugins can be excellent. Neither is a substitute for reading the installation instructions, unfortunately.

## Essential reference chapters

- [Community versus Modded server rules](Community-vs-Modded-Servers): choose the correct category before installing gameplay-changing plugins.
- [Secure RCON](RCON-and-Remote-Administration), [server console commands](Server-Console-Reference), and [networking](Networking-and-Connections).
- [Custom maps](Custom-Maps-and-Monuments), [server files](Server-Files-and-Identity), and [branding](Server-Branding-and-Discovery).
- [Performance](Performance-and-Monitoring), [migration](Server-Migration), [hosting choices](Hosting-Options-and-Costs), and [daily operations](Daily-Operations-Checklist).
- [Community management](Community-Management): moderation, rules, and responsible donations.

## Additional standalone references

- [Rust+ companion](Rust-Plus-and-Companion) — pairing, connectivity, and preserving `companion.id`.
- [DNS and custom domains](DNS-and-Player-Connections) — A/SRV records and connection testing.
- [Browser tags and wipe timer](Server-Tags-and-Wipe-Timer) — accurate listings; **a wipe timer does not delete files**.
- [Automation and services](Server-Automation-and-Services) — systemd, Windows tasks, safe shutdown and scheduling.
- [Logs and incident response](Logs-and-Incident-Response) — diagnosing failures and preserving evidence.
- [Glossary and FAQ](Glossary-and-FAQ) — beginner terminology and common questions.

## What the installer does

Windows and Ubuntu each have their own download. Setup installs a vanilla server through SteamCMD, can finish an interrupted installation, and gives you a manager with a dashboard and grouped menu to start, stop, update, back up, restore, wipe and schedule maintenance, clean up old version copies, upgrade the manager itself and run several separate servers. Screens can be enhanced, classic or plain. Both managers can also switch to Oxide/uMod, Carbon or a custom map. In 2.0.0-rc.2 none of this has been qualified on a real system yet; the Windows side had limited real-server testing in 2.0.0-rc.1. See [release status](Release-Status). Remote console (RCON) access is not provided. Player connections and internet hosting have not been tested.

## Common questions

**Can I host from home?** Possibly. You need adequate hardware, bandwidth, inbound connectivity, and router/firewall configuration. CGNAT can prevent ordinary port forwarding.

**Does the installer configure my router?** No. Router access is outside the machine and must not be silently modified.

**Can I wipe automatically?** Yes, as an opt-in schedule. It is off until you set it up. Read [Wipes and scheduling](Wipes-and-Scheduling) first.

**Is this an official Rust product?** No. This is an independent community utility, not endorsed by Facepunch Studios or Valve.

**What does it cost?** The installer is free software under GPLv3. [Support WildCat Studio](https://buymeacoffee.com/wildcatstudio) is optional; donations do not unlock features.

## Getting help

Check [Troubleshooting](Troubleshooting), then [open an issue](https://github.com/djacidfx/Rust-Server-Installer/issues) with OS version, installer version/commit, selected server branch, sanitized logs, and reproducible steps. **Never post RCON passwords, tokens, Steam credentials, or private addresses.**

---

**WildCat Studio** · [Project README](https://github.com/djacidfx/Rust-Server-Installer#readme) · [Issues](https://github.com/djacidfx/Rust-Server-Installer/issues) · [Support](https://wildcatstudio.us/support/)
*Your server. Your rules. Your responsibility to keep a backup.*

## Acknowledgments and Support

WildCat Studio develops and maintains this project. If you find it useful or build upon our work, I would appreciate acknowledgment of WildCat Studio as the original project creator.

If you would like to support continued development, voluntary donations are always appreciated but never required.

Support: <https://wildcatstudio.us/support/>

These requests are voluntary and do not impose additional conditions on the applicable software licenses. All existing copyright notices and third-party licensing obligations remain applicable.
