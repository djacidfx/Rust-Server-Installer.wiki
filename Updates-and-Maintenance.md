# Updates and maintenance

[← Wipes](Wipes-and-Scheduling) · [Troubleshooting →](Troubleshooting)

## With the installer

Stop the server, then `check` to compare builds and `update` to stage a fresh validated copy (`sudo rustctl check` and `sudo rustctl update` on Ubuntu). `rollback` returns to the previous local version **and its saves**. Updates are never automatic. On Windows, `update` carries the current framework's plugin folder; [switching frameworks does not](Release-Status). The old batch installer's `UpdateServer.bat` has none of these checks.

## Safe maintenance sequence

1. Announce downtime.
2. Record the current build and configuration.
3. Stop the server gracefully; verify the latest world save.
4. Create and verify a restorable backup.
5. Update Rust through SteamCMD using the intended release/staging branch.
6. Validate installed files and build version.
7. Check mod framework and plugin compatibility **before** enabling them.
8. Start the server and inspect logs for errors.
9. Verify the world, permissions, and client connectivity.
10. If broken, stop and restore a known-good backup using the documented rollback plan.

## What not to do

- Do not update live files while a destructive wipe or restore is running.
- Do not assume a successful SteamCMD exit means plugins are compatible.
- Do not delete old backups until the updated server has been validated.
- Do not silently change from main to staging.
- Do not run the game process as SYSTEM or root.

## Scheduled maintenance

Optional daily backups, startup and wipe schedules are available. Automatic updates are not. Read the platform guide before enabling unattended jobs.

## Weekly checklist

Check free disk space, backups, scheduled maintenance status, logs, mod compatibility, server build, firewall exposure, and player reports. Once a month, perform a disposable restore test. Yes, actually restore it.
