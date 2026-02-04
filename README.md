# Star Rupture - Pterodactyl Egg

Pterodactyl Egg for hosting your own StarRupture dedicated server.

## Features

- Automatic installation via SteamCMD (App ID: `3809400`)
- Runs the Windows dedicated server binary via Wine (`ghcr.io/ptero-eggs/yolks:wine_latest`)
- Auto-update on server start (configurable)
- DSSettings.txt configuration managed through Pterodactyl panel variables
- Savegame management (load, create new, save interval)

## Installation

1. Download `egg-star-rupture.json`
2. In your Pterodactyl panel, go to **Admin** -> **Nests** -> **Import Egg**
3. Upload the JSON file
4. Create a new server using the "Star Rupture" egg

## Configuration Variables

| Variable | Default | Description |
|---|---|---|
| Server Port | `7777` | UDP for gameplay, TCP for server management |
| Session Name | `Star Rupture Server` | Name displayed to players |
| Savegame Name | *(empty)* | Filename of save to load |
| Save Interval | `300` | Auto-save interval in seconds |
| Load Saved Game | `true` | Load existing save on start |
| Start New Savegame | `false` | Force new world creation (use once!) |
| Auto Update | `1` | Update server via SteamCMD on start |

## Ports

| Port | Protocol | Description |
|---|---|---|
| 7777 | UDP | Gameplay |
| 7777 | TCP | Manage Server functionality |

## Credits

- Docker image reference: [struppinet/starrupture-dedicated-server](https://github.com/struppinet/starrupture-dedicated-server)
- Reference egg: [gsrvtech/gameserver-templates](https://github.com/gsrvtech/gameserver-templates)
