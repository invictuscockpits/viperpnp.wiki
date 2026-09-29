# Migrating from OpenPnP

ViperPNP uses OpenPnP's configuration format directly. Migrating means copying your existing OpenPnP configuration folder into ViperPNP's configuration folder. Your machine setup, feeders, parts, packages, vision settings, boards, and jobs all carry over.

## Where the configurations live

| | Location |
|---|---|
| OpenPnP | `%USERPROFILE%\.openpnp2` (e.g. `C:\Users\you\.openpnp2`) |
| ViperPNP | `%APPDATA%\com.invictuscockpits.viperpnp\config` |

Paste either path into the Explorer address bar to open it.

## Steps

1. **Install ViperPNP and run it once.** The first launch creates the configuration folder with defaults. Close ViperPNP completely before continuing (it writes its configuration on exit, which would overwrite your copy).
2. **Back up your OpenPnP folder.** Copy `.openpnp2` somewhere safe. The migration does not touch it, but you want a fallback regardless.
3. **Copy your configuration in.** Delete the contents of ViperPNP's `config` folder, then copy the *contents* of `.openpnp2` into it: `machine.xml`, `packages.xml`, `parts.xml`, `vision-settings.xml`, and the `boards`, `jobs`, and `scripts` folders if you have them.
4. **Launch ViperPNP.** Your machine, feeders, parts, and jobs appear as they were.

## After migrating

- **Connect manually the first time.** ViperPNP does not auto-connect on startup (repeated connect attempts can reset some controllers in a loop). Press Connect, then Enable and Home as usual.
- **Verify your cameras by image, not by name.** Open the camera panes and confirm the top camera shows the downward view and the bottom camera shows the upward view. If they are crossed, use the Swap button on the Cameras card.
- **Photon feeders need a bus scan** after every backend start before they report present.

## Things to know

- **Board file paths in jobs are absolute.** OpenPnP job files reference board files by full path. If your boards folder moved (for example, you copied a config from another computer), re-add the boards from their new location or keep the same folder structure.
- **Configuration version migration is automatic.** ViperPNP tracks OpenPnP's development configuration format. Older OpenPnP configurations are upgraded on first load, and a backup of the pre-upgrade files is written to the `backups` folder inside the configuration directory.
- **Going back:** your original `.openpnp2` is untouched, so stock OpenPnP keeps working with your original configuration. Note that changes made in one program do not appear in the other; they are separate copies.
