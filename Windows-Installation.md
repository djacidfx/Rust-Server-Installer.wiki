# Windows installation

[← Preparation](Requirements-and-Preparation) · [Configuration →](Server-Configuration)

> **Development preview.** Windows 11 x64 has partial native test coverage. A full real-server run on Windows has not been completed. Use a test PC and data you can afford to lose.

## Requirements

Windows 11 x64, a local NTFS disk with at least 20 GiB free plus room for backups, internet access, 64-bit PowerShell (PowerShell 7 is preferred, Windows PowerShell 5.1 works) and an ordinary user account. Do not run the wizard as administrator.

## Guided first-time installation

1. Get the current source from the [repository](https://github.com/djacidfx/Rust-Server-Installer) (**Code → Download ZIP**). Before extracting, right-click the ZIP, choose **Properties**, tick **Unblock** if it is shown, and select OK.
2. Extract into a folder only you control, and double-click the included **Setup.bat**.
3. A new Windows PC refuses scripts until a setting is chosen. When nobody has chosen one, Setup and the launchers allow the installer's own scripts for their window only; no setting is saved. A setting chosen by you or your administrator is left in charge. See [Troubleshooting](Troubleshooting).
4. Choose **Install**. Press Enter to use the `WildCatRustServer` folder under your private LocalAppData folder.
5. Press Enter for **Quick Start**, then name the server. Leave the owner blank unless you have your own Steam64 ID. For LAN play choose **Advanced** and select network play only on a protected network.
6. Review the settings. SteamCMD and the server download into your private folder. Only the verified Microsoft runtime asks for elevation, if it is needed.
7. Start the server. The first world can take several minutes.
8. Open Rust, press **F1** and enter `client.connect 127.0.0.1:28015`, using your game port if you changed it. For other players see [Networking and connections](Networking-and-Connections).

## Managing the server

Use the `.bat` files in the installed server folder.

| File | Purpose |
| --- | --- |
| `OpenServerManager.bat` | The full menu |
| `StartServer.bat`, `StopServer.bat`, `RestartServer.bat` | Lifecycle |
| `BackupServer.bat`, `RestoreServer.bat` | Backups |
| `UpdateServer.bat` | Validated update with a way back |
| `WipeServer.bat` | **Destructive** map or blueprint wipe, after a verified backup |
| `ConfigureServer.bat` | Name, description, player limit, address and backup retention |

To stop, type `server.save` in the server console, wait for `Saving complete`, then type `quit` within 30 seconds. The manager reports success only when it can see a fresh save.

Menu choices also include `admin`, `admins`, `remove`, `schedule`, `startup`, `wipes`, `export`, `import`, `framework`, `map`, `diagnose`, `list` and `upgrade`. The [Windows guide](https://github.com/djacidfx/Rust-Server-Installer/blob/main/windows/README.md) explains each one.

## Running setup again

Setup recognizes a server it manages and opens management. Choose a new folder name for another server. It never imports or changes an older batch installation; see [Server migration](Server-Migration).

## First-run acceptance

Confirm that the server stays running, a world save is created and a Rust client can connect. A successful local start does **not** prove that internet players can reach you.

## The older batch installer

The [releases page](https://github.com/djacidfx/Rust-Server-Installer/releases) still offers the original standalone `Setup.bat`. It suggests `C:\SteamCMD` and `C:\RustServer` and generates its own `StartServer.bat`, `UpdateServer.bat` and `WipeServer.bat`. It has no verified backups or save checks, and it puts the RCON password on the server's command line. Do not run it over a server managed by the preview. If you already use it, back up its identity folder before any change.
