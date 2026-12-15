# Backups and recovery

[← Security](Security-and-Administrators) · [Wipes →](Wipes-and-Scheduling)

> Both installers make SHA-256 verified copies of a stopped server's identity folder. A restore has been checked once each on a real Windows and Ubuntu server, so test a restore yourself.

## Using the installer

| Task | Windows (menu or `.bat`) | Ubuntu |
| --- | --- | --- |
| Back up (stop first) | `backup` | `sudo rustctl backup` |
| List and check (stop first on Ubuntu) | `snapshots`, `verify` | `sudo rustctl snapshots`, `sudo rustctl verify ID` |
| Restore | `restore` | `sudo rustctl restore ID` |
| Copy to another disk | `export`, `import` | `sudo rustctl export ID FOLDER`, `sudo rustctl import FOLDER` |
| Keep a limited number | `edit` | `sudo rustctl retention` |

Every copy is kept unless you turn retention on. A restore first makes a safety copy and then replaces the whole identity, including admin roles. Copies contain passwords and player data, so keep them private. 2.0.0-rc.2 includes plugin files, settings and data in backups. Plugin folders are not included in 2.0.0-rc.1: there, copy `oxide` or `carbon` yourself, especially [before switching frameworks](Release-Status).

## What to protect

At minimum, preserve the full server identity directory, including world/save data, configuration, player data, and relevant plugin/framework state. Record the Rust build, server branch, map source, and installed framework versions needed to restore the world.

## Manual backup workflow

1. Identify the exact server identity and destination.
2. Confirm enough free space on a **separate** backup destination.
3. Stop the server gracefully or use a verified game-compatible save/snapshot procedure.
4. Confirm the save operation completed before copying mutable files.
5. Copy the identity directory and any required external configuration/plugin state.
6. Label the backup with server identity, date/time, and build version.
7. Verify the archive or copy can be read.
8. Test restoration on a disposable instance.

A backup made while files are changing may be inconsistent. “The copy command returned zero” is not a restore test.

## Suggested policy

For active servers, consider daily backups plus backups before updates, wipes, map changes, and plugin upgrades. Retain multiple generations according to available storage and your community's needs. Keep at least one copy off the server's primary disk.

## Restore procedure

1. Stop the target server and disable scheduled maintenance temporarily.
2. Take a safety copy of the current state, even if damaged.
3. Verify the backup's identity, integrity, and compatibility.
4. Restore into a disposable directory or test server first.
5. Confirm configuration, world loading, and player data.
6. Restore to the intended target only after validating the result.
7. Re-enable maintenance schedules and verify the next run.

## Scheduled backups

`schedule` (Windows) and `sudo rustctl schedule` (Ubuntu) add an optional daily backup at 04:00. A running server is skipped, so check that backups are actually being made.
