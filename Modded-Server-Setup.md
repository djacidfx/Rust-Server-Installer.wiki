# Modded Rust server: first installation, start to finish

[← Home](Home) · [Plugin sources →](Plugin-Marketplaces) · [Plugin installation →](Installing-and-Configuring-Plugins)

> **Status:** The Windows manager can switch a server between vanilla, Oxide/uMod and Carbon. Both have been installed on a real Windows server and loaded a small test plugin. Third-party plugins have not been tested, so treat your first attempt as a test. Those runs were with 2.0.0-rc.1. 2.0.0-rc.2 manages both frameworks on Windows and Ubuntu, and has not been qualified on a real system yet. Do not assume every plugin or framework is compatible.

> **Still on 2.0.0-rc.1?** Switching frameworks there does not carry plugins, settings or data, and Carbon's own updater is left on. Upgrade, or read the [known issues](Release-Status) first.

> **Pictures and a first plugin:** the website has a [modding guide](https://wildcatstudio.us/rust-server-installer/#modding) and a [first-plugin walkthrough](https://wildcatstudio.us/rust-server-installer/handbook/#mod-start).

## Community or Modded listing?

Before installing gameplay-changing plugins, read [Facepunch's server classification policy](Community-vs-Modded-Servers). Administrative-only plugins may be permitted under Community, but gathering changes, kits, and player-facing UI generally require Modded. Do not assume choosing a framework automatically settles your listing obligations.

## 1. Decide what you are building

**Vanilla:** No plugin framework. Best for your first server and for establishing a baseline.
**Oxide/uMod:** A plugin framework with a large existing Rust plugin ecosystem. Plugins commonly use C# source files.
**Carbon:** An alternative framework with its own compatibility, extension, and administration capabilities. Verify each plugin and extension against the framework version you actually install.

**Choose one framework for a given installation unless official compatibility instructions explicitly support a different arrangement.** Do not drop both frameworks' runtime files into one folder and hope they negotiate custody of the server.

## 2. Before you run setup

1. Check [requirements](Requirements-and-Preparation), [networking](Networking-and-Connections), and [security](Security-and-Administrators).
2. Choose a **new empty installation directory** and a unique server identity. If converting an existing server, back up its entire identity and configuration first.
3. Record your intended Rust branch (main or staging), game/query ports, map seed/size, player cap, and admin SteamID64.
4. Check whether your preferred plugins support your chosen framework and current Rust build. Do this **before buying** anything.
5. Have a separate backup location ready. Leave RCON disabled unless you can configure it securely.

## 3. Windows: add a framework

1. Install and start a vanilla server first ([Windows installation](Windows-Installation)). The framework switch works on the stable build only.
2. Stop the server, open `OpenServerManager.bat` and choose `framework`, then `oxide` or `carbon`.
3. The installer downloads the project's official GitHub release, checks it against the digest GitHub records, builds a fresh server, keeps your world and retains the previous installation for `rollback`.
4. Start the server and read the console and logs for the framework's initialization messages. A vanilla process starting is not proof that the framework loaded.
5. Install **one small, trusted plugin** and confirm it works. See [plugin installation](Installing-and-Configuring-Plugins).
6. Test with a real Rust client, then back up the world and copy the `oxide` or `carbon` folder separately.

`update` reinstalls the current framework and carries its plugin folder. Choose `framework`, then `none`, to return to vanilla; copy your plugin folder first, because it does not come along.

## 4. Ubuntu

On Ubuntu, 2.0.0-rc.2 adds a framework with `framework`; see the [Ubuntu guide](https://github.com/djacidfx/Rust-Server-Installer/blob/v2.0.0-rc.2/ubuntu/README.md). With 2.0.0-rc.1, or on a server you manage yourself, follow the [official SteamCMD instructions](https://developer.valvesoftware.com/wiki/SteamCMD) and the framework publisher's current Linux instructions. Use a dedicated unprivileged account and check the logs to confirm startup.

## 5. Convert an existing vanilla server

1. Schedule downtime and notify players.
2. Record the Rust build, server identity, map source, and plugins (if any).
3. Gracefully stop and verify a world save.
4. Make a **verified** backup of the full identity directory and server configuration.
5. On a server the Windows installer manages, use `framework` as in section 3. Copy any existing `oxide` or `carbon` folder somewhere safe first. Do not copy framework files in by hand: the manager then refuses `framework` and `update`. On a server you manage yourself, follow the framework's official instructions without deleting the identity directory.
6. Start and verify the existing world loads and framework initialization succeeds.
7. Add plugins individually; check dependencies and configuration.
8. Test owner permissions and client login; if anything fails, restore your backup.

## 6. First plugin recommendations

Start with an administrator quality-of-life plugin, a basic welcome/message plugin, or a permission/role utility **only if it is maintained and compatible**. Avoid installing a large economy, kits, teleportation, and raid-protection stack simultaneously: diagnosing twenty failures at once is a hobby nobody asked for.

## 7. Completion checklist

- [ ] Correct server build and branch.
- [ ] Selected framework reports successful initialization.
- [ ] Correct identity/world loaded; existing data preserved if converting.
- [ ] Plugin directory exists and one test plugin loads without errors.
- [ ] Owner SteamID64 works; no unnecessary global permissions.
- [ ] RCON protected or disabled.
- [ ] Game client connects; public connectivity tested separately if needed.
- [ ] Backup created **and restore-tested**.
- [ ] Update and plugin compatibility plan recorded.

Continue with [plugin sources](Plugin-Marketplaces), [plugin installation](Installing-and-Configuring-Plugins), and [permissions](Plugin-Permissions-and-Commands).
