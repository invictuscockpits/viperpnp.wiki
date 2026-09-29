# Installation

## Requirements

- Windows 10 or 11, 64-bit
- Microsoft Edge WebView2 runtime (preinstalled on Windows 11 and current Windows 10; the installer fetches it automatically if missing)

Everything else is bundled: ViperPNP ships its own Java runtime and all dependencies. No Java, Python, or other software needs to be installed.

## Install

1. Download `ViperPNP_x64-setup.exe` from the [releases page](https://github.com/invictuscockpits/viperpnp/releases).
2. Run it. Windows SmartScreen may warn about builds that are not yet signed; choose "More info", then "Run anyway".
3. Launch ViperPNP from the Start menu.

First launch creates a default configuration. If you are coming from OpenPnP, see [Migrating from OpenPnP](Migrating-from-OpenPnP) to bring your machine setup across. Then take the tour in [The Interface](The-Interface).

## Where things live

| | Location |
|---|---|
| Configuration (machine, feeders, jobs) | `%APPDATA%\com.invictuscockpits.viperpnp\config` |
| Logs | `%LOCALAPPDATA%\com.invictuscockpits.viperpnp\logs` |

## Troubleshooting

- **Stuck on the loading screen:** the machine server did not start. Check `backend.err.log` in the logs folder and open an issue with its contents.
- **Machine will not connect:** confirm the controller's COM port exists in Windows Device Manager, and that no other program (including stock OpenPnP) is holding the port.
