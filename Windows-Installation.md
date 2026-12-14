# Windows installation

[← Preparation](Requirements-and-Preparation) · [Configuration →](Server-Configuration)

> **Release candidate.** Windows 11 x64 has been tested with real Rust servers on a test computer, from that computer only. Player connections, internet hosting and standard (non-administrator) accounts have not been tested. See [what has and has not been tested](https://github.com/djacidfx/Rust-Server-Installer/blob/main/docs/PLATFORMS.md).

## Requirements

Windows 11 x64, a local NTFS disk with at least 20 GiB free plus room for backups, internet access, 64-bit PowerShell (PowerShell 7 is preferred; the Windows PowerShell 5.1 that comes with Windows also works) and an ordinary user account. Do not run the wizard as administrator.

The [online Administrator Handbook](https://wildcatstudio.us/rust-server-installer/handbook/#windows) shows every step with screenshots.

## Guided first-time installation

1. Download the Windows archive and `SHA256SUMS` from the [2.0.0-rc.1 pre-release](https://github.com/djacidfx/Rust-Server-Installer/releases/tag/v2.0.0-rc.1) and compare the checksum with `Get-FileHash`. Before extracting, right-click the ZIP, choose **Properties**, tick **Unblock** if it is shown, and select OK.
2. Extract into a folder only you control, and double-click the included **Setup.bat**.
3. A new Windows PC refuses scripts until a setting is chosen. When nobody has chosen one, Setup and the launchers allow the installer's own scripts for their window only; no setting is saved. A setting chosen by you or your administrator is left in charge. See [Troubleshooting](Troubleshooting).
4. Choose **Install**. Press Enter to use the `WildCatRustServer` folder under your private LocalAppData folder.
5. Press Enter for **Quick Start**, then name the server. Leave the owner blank unless you have your own Steam64 ID. For LAN play choose **Advanced** and select network play only on a protected network.
6. Review the settings. SteamCMD and the server download into your private folder. Only the verified Microsoft runtime asks for elevation, if it is needed.
7. Start the server. The first world can take several minutes.
8. Open Rust, press **F1** and enter `client.connect 127.0.0.1:28015`, using your game port if you changed it. For other players see [Networking and connections](Networking-and-Connections).

If setup stops part way (a lost connection, a closed window), run it again with the same folder name and type the RESUME phrase shown.

## Managing the server

The manager opens with a dashboard (state, players, build, disk space, last backup, next wipe, warnings) and a grouped menu. Type `a` for every entry, `?` for help, `/word` to search, and choose `appearance` for enhanced, classic or plain screens or arrow keys.

Use the `.bat` files in the installed server folder.

| File | Purpose |
| --- | --- |
| `OpenServerManager.bat` | The full menu |
| `StartServer.bat`, `StopServer.bat`, `RestartServer.bat` | Lifecycle |
| `BackupServer.bat`, `RestoreServer.bat` | Backups |
| `UpdateServer.bat` | Validated update with a way back |
| `WipeServer.bat` | **Destructive** map or blueprint wipe, after a verified backup |
| `ConfigureServer.bat` | Name, description, player limit, address and backup retention |

To stop, **run `StopServer.bat` first**. Then in the server console type `server.save`, wait for `Saving complete`, and type `quit` within 30 seconds. The manager reports success only when it can see a fresh save.

If the console was closed or quit without running stop, or after a crash or a Windows restart, check the world and then choose `confirm` in the menu. Until you do, wipes, updates and rollback are blocked.

Menu choices also include `admin`, `admins`, `remove`, `schedule`, `startup`, `wipes`, `export`, `import`, `framework`, `map`, `diagnose`, `list`, `cleanup` (delete older version copies), `appearance`, `about` and `upgrade`. The [Windows 2.0.0-rc.1 guide](https://github.com/djacidfx/Rust-Server-Installer/blob/v2.0.0-rc.1/windows/README.md) explains each one.

> **Before you use `framework`:** copy `game\oxide` or `game\carbon` somewhere safe. Switching or removing a framework does not carry plugins, settings or data, and the prompt does not say so. See [known issues](Release-Status).

## Running setup again

Setup recognizes a server it manages and opens management. Choose a new folder name for another server. It never imports or changes an older batch installation, and old saves cannot be imported; see [Moving from a batch installation](https://github.com/djacidfx/Rust-Server-Installer/blob/main/docs/MIGRATION.md).

## Upgrading and uninstalling

To upgrade, stop the server, run `Setup.bat` from the newer archive, choose **Manage**, then `upgrade`. There is no uninstall command: turn off the startup, backup and wipe tasks, stop the server, export the backups you want, and delete that server's folder under LocalAppData.

## First-run acceptance

Confirm that the server stays running, a world save is created and a Rust client can connect. A successful local start does **not** prove that internet players can reach you.

## Next steps

[Modded server setup](Modded-Server-Setup) · [Plugins](Installing-and-Configuring-Plugins) · [Troubleshooting](Troubleshooting)

Do not solve a file-permission problem by granting Everyone full control of a drive or folder.

## The older batch installer

The [releases page](https://github.com/djacidfx/Rust-Server-Installer/releases) still offers the original standalone script, `Rust.Server.Install.Script.bat`. It suggests `C:\SteamCMD` and `C:\RustServer` and generates its own `StartServer.bat`, `UpdateServer.bat` and `WipeServer.bat`. It has no verified backups or save checks, and it puts the RCON password on the server's command line. Do not run it over a server managed by this installer. If you already use it, back up its identity folder before any change.
