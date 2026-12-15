# Automatic startup, shutdown, services and scheduled jobs

[Home](Home) · [Backups](Backups-and-Recovery) · [Updates](Updates-and-Maintenance)

**Status:** The installers provide launchers, save-checked stopping, daily backups, startup and wipe schedules. 2.0.0-rc.2 asks the game to save on an Ubuntu reboot or `systemctl stop` (not yet qualified on a real system); in 2.0.0-rc.1 these do **not** save the world. See [Windows](Windows-Installation) and [Ubuntu](Ubuntu-Installation). This chapter explains the underlying platform concepts.

## Ubuntu: systemd

A production service should use a dedicated unprivileged account, an explicit working directory, a validated start command, restart throttling, and a graceful stop procedure that **waits for world-save confirmation**. Avoid a bare `kill -9` except as a last-resort emergency. Do not copy a generic unit file with guessed paths.

Useful inspection commands **on the Ubuntu host**:

```bash
systemctl status YOUR-SERVICE-NAME
journalctl -u YOUR-SERVICE-NAME --since "1 hour ago" --no-pager
systemctl list-timers --all
```

Replace the placeholder with the real service name from your installed release. `systemctl status` does not prove a world was saved.

## Windows: services and Task Scheduler

The Windows manager's `startup`, `schedule` and `wipes` choices create per-user tasks that run only while you are signed in. A scheduled task needs the correct working directory, least-privilege account, access to the intended files, a sensible retry policy, and log capture. Running a server as SYSTEM merely to avoid permissions troubleshooting is unsafe.

## Scheduling rules

- One operation per server identity at a time: no overlapping backup/update/wipe/restore.
- A failed backup blocks a destructive wipe by default.
- Store the selected time zone and display the next run time.
- Treat missed jobs after a reboot explicitly; never replay several missed wipes.
- Stop gracefully, verify save completion, then proceed.
- Keep a readable audit log and report failures.
- Test recovery from power loss and partial updates.

## Acceptance checklist

Can you stop, start, restart, update, back up, and recover the server without corrupting player progress? Does the process run with limited permissions? Can a user disable automatic tasks? If not, automation is not ready for unattended use.
