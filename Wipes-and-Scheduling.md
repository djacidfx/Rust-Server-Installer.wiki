# Wipes and scheduling

[← Backups](Backups-and-Recovery) · [Updates →](Updates-and-Maintenance)

## Know what you are deleting

**Map wipe:** Resets selected world/map save data. **Blueprint wipe:** Resets learned blueprint progress where supported. **Combined wipe:** Both. The exact files and behavior depend on server version, identity, and mod state. Never guess a deletion glob.

## With the installer

Stop the server, then use `wipe` (Windows menu or `WipeServer.bat`) or `sudo rustctl wipe map|blueprints|both`. You see the exact files, type a confirmation and get a verified safety backup first. Other player databases are kept. Blueprint wipes on Ubuntu have automated tests only.

On Ubuntu every wipe also leaves a full identity copy in a `.wipe-*` folder under the game folder, which retention does not remove.

## Safe manual wipe

1. Announce maintenance to players.
2. Confirm the **correct server identity** and intended wipe type.
3. Record world seed/size, branch, and build.
4. Stop the server gracefully and verify a fresh save.
5. Create and verify a backup.
6. Inspect the wipe operation's exact target files; avoid broad wildcards.
7. Perform the selected wipe once.
8. Restart, verify world generation and admin access, and confirm player connections.
9. Log what was removed and where the backup lives.

## In-game wipe timer versus actual wipe execution

Facepunch's [wipe timer](https://wiki.facepunch.com/rust/server-wipe-timer) tracks the announced wipe date and drives some in-game event timing. **It does not itself safely stop the server, create backups, delete the intended world files, or restart the server.** See [tags and wipe timer](Server-Tags-and-Wipe-Timer) for `PrintWipe` verification. Automated deletion is a separate, opt-in installer schedule, described below.

## Scheduled wipes

Automatic wipes are **off** until you set one up with `wipes`. Choose weekly, biweekly, monthly or a number of days, then the first date, time and scope, and type the confirmation.

| | Windows | Ubuntu |
| --- | --- | --- |
| Runs | While you are signed in | As a system timer |
| Running server | Must already be stopped | Stopped with a save check |
| Restart afterwards | No | Optional, if it was running |

Both require a verified backup before deleting anything, and a missed time is skipped. Warn players yourself. Check the history after each run.

## Forced wipes

Rust's official update/wipe requirements are distinct from an administrator's chosen schedule. Do not hard-code a universal forced-wipe date or assume all forced wipes include blueprints. Check current [Facepunch server guidance](https://wiki.facepunch.com/rust/Creating-a-server) and release information.

## Scheduling edge cases

A robust scheduler needs to handle daylight-saving changes, a server powered off at the scheduled time, duplicate triggers, overlapping backups/updates, and a previously failed wipe. It must not execute multiple missed destructive jobs automatically on reboot.

## Before enabling unattended wipes

Test on a disposable identity, confirm backup restoration, inspect task/service permissions, verify the next scheduled time, and check that an unexpected restart cannot trigger a second wipe. Your players will notice.
