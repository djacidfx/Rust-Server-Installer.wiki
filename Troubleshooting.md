# Troubleshooting

[← Maintenance](Updates-and-Maintenance) · [Home](Home)

Check [known issues](Release-Status) first. It may not be you.

## Missing progress after a reboot (Ubuntu)

2.0.0-rc.2 asks the game to save on a reboot, shutdown or `systemctl stop` (not yet qualified on a real system). In 2.0.0-rc.1 these do not save the world: run `sudo rustctl stop` first.

## Plugins vanished after switching frameworks (Windows)

Do not run `update`, `framework` or `cleanup` yet. The old files are in `previous\game`. See [known issues](Release-Status).

## SteamCMD download fails

Check outbound network access, disk space, destination permissions, Steam distribution availability, and the exact failing URL/status. Avoid bypassing TLS verification. Retry only after identifying the cause.

## Server starts then exits

Inspect the first error in the console/log, verify executable files and permissions, check available memory and disk space, and confirm that configuration arguments are valid. World generation can take time; distinguish a slow start from a crash.

## Players cannot connect

First test `client.connect localhost:28015` **if using port 28015**. Then test from the LAN, then from an external network. Verify host firewall, router forwarding, CGNAT, game/query port settings, and whether the process is actually listening.

## Server not listed publicly

Direct connectivity and server-browser visibility are separate. Confirm Steam connectivity, query-port configuration, and current Rust requirements. Do not open RCON to the entire internet in an attempt to fix discovery.

## Wipe or update lost a world

Stop immediately, preserve logs and current files, disable scheduled tasks, and restore a verified backup to a disposable instance first. If no backup exists, avoid additional writes while assessing recovery options.

## Backups fail

Check destination capacity, permissions, file locks, save consistency, and retention settings. Never let a scheduled destructive wipe continue simply because backup verification was skipped.

## Windows PowerShell restrictions

A new PC has no script setting; the installer launchers then allow its own scripts for their window only. If a chosen setting blocks them, ask your administrator on a work or school PC. On your own PC, `Get-ExecutionPolicy -List` shows which line sets it; run it in PowerShell 7 if that is installed, because the two editions keep separate settings. See [Scripts are blocked](https://github.com/djacidfx/Rust-Server-Installer/blob/v2.0.0-rc.2/windows/README.md#scripts-are-blocked). "Not digitally signed" means the files are still marked as downloaded: unblock the ZIP and extract it again. Do not change the machine-wide setting as a quick fix.

## Ubuntu service won't start

Inspect service status and journal output, process ownership, working directory, executable permissions, ports, and configuration. Do not change ownership of the entire filesystem or run the game as root.

## Reporting a bug

[Open an issue](https://github.com/djacidfx/Rust-Server-Installer/issues) with:

- Windows/Ubuntu version and architecture.
- Installer version, branch, and commit if known.
- Main or staging Rust branch.
- Vanilla/Oxide/Carbon selection.
- Expected vs actual behavior and reproduction steps.
- Relevant **sanitized** logs and exit codes.

Remove RCON passwords, access tokens, Steam credentials, and private addresses. Screenshots of secrets are still secrets, just with better lighting.
