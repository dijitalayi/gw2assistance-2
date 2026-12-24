<img src="./docs/banner.svg" width="100%" alt="Guild Wars 2 Assistant, companion dashboard" />

Track your account progression, check your inventory across all characters and follow the trading post and in-game events from one place. Built on the official [Guild Wars 2 API](https://wiki.guildwars2.com/wiki/API:Main).

## Features

| Area | What you get |
| --- | --- |
| **Dashboard** | Market Pulse, World Boss and Meta Event schedules, daily fractals |
| **Characters** | Equipment with item tooltips, attributes, play time and deaths |
| **Account** | Inventory, achievements, masteries and Trading Post |
| **Wizard's Vault** | Daily, weekly and special objectives |
| **Live map** | Interactive Tyria map |

## Screenshots

### Dashboard
<img src="./docs/dashboard.png" width="100%" alt="Dashboard with market pulse, world bosses, meta events and fractals" />

### Character
<img src="./docs/character.png" width="100%" alt="Character page with equipment and attributes" />

### Login
<img src="./docs/login.png" width="100%" alt="API key login screen" />

## Getting started

Requires Node.js 20.9 or newer.

```bash
git clone https://github.com/dijitalayi/gw2assistance-2.git
cd gw2assistance-2
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) and sign in with your API key.

## API key

Create a key at [account.arena.net/applications](https://account.arena.net/applications) and grant the permissions for the data you want to see.

The key is saved in your browser (local storage and a cookie). The live map also sends it to the third-party `auth-leyline.gw2.io` service for live markers. You can delete a key at any time from the same ArenaNet page.

## Credits

- Live map based on the [gw2.io](https://gw2.io) live map
- Item tooltips by [GW2 Armory](https://gw2armory.com)

This is an unofficial fan project, not affiliated with or endorsed by ArenaNet or NCSOFT. Guild Wars 2 and its assets belong to their respective owners.
