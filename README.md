<div align="center">

<img src="images/forevercore-banner.png" alt="ForeverCore - Living Factions" width="860">

# Living Factions

**Alliance and Horde bots that roam, hunt and go to war.**

![Status](https://img.shields.io/badge/status-early%20beta-D9822B)
![For](https://img.shields.io/badge/for-ForeverCore-0078D6)
![License](https://img.shields.io/badge/license-GPL--2.0-8E6CC8)

</div>

World bots form groups, fight over contested zones and wage raid wars at level 60. You can watch, or join the raid of your own faction.

An optional module for [ForeverCore](https://github.com/Karrz1/ForeverCore), a server for WoW Forever.

## What it does

| | | |
|---|---|---|
| 👥 | **Bot groups** | Bots roam alone, in groups of 5 and in raids of 10 |
| 🔥 | **Growing fights** | A duel can grow to 5, then 10 a side, and a big fight can become a war |
| 🏰 | **War over the Plaguelands** | Armies fight for all four towers in the Eastern Plaguelands |
| 💀 | **Bounties and grudges** | Bots remember who killed them, and long killing streaks put a price on a head |
| 🛡️ | **Fair to players** | Players are attacked only with their PvP flag on |
| 📣 | **War reports** | In chat and, with a webhook, on Discord |

## Commands

| Command | Who | Effect |
|---|---|---|
| `.war` | everyone | shows war, groups, towers and bounties |
| `.war join` | everyone | fights along in the raid of the own faction |
| `.war leave` | everyone | leaves the war |
| `.war start [theatre]` | game masters | starts a war |
| `.war stop` | game masters | ends the war |

## What it needs

- PlayerbotV2 with the changes for this module, for example `Fleet/WarBoard.h`. They are in the branch [dev-ForeverCore](https://github.com/OxideGer/ForeverCore/tree/dev-ForeverCore)
- Optional for players: the client add-on [ForeverCore-Hub](https://github.com/OxideGer/ForeverCore-Hub), 0.3.0 beta or newer

## Install

1. In your ForeverCore source folder, get the module:

   ```
   git clone https://github.com/OxideGer/ForeverCore-LivingFactions.git src/modules/LivingFactions
   ```

2. Configure with the module and build the worldserver:

   ```
   cmake -DBUILD_PLAYERBOT_V2=1 -DBUILD_LIVING_FACTIONS=1 ...
   ```

3. In `worldserver.conf.d`, rename `living_factions.conf.dist` to `living_factions.conf` and set:

   ```ini
   LivingFactions.Enable = 1
   ```

World bots must be switched on in PlayerbotV2.

## State

Rules are covered by unit tests. On a beta server, joining a war and the tower buff were checked in the game client. Not every feature has been played yet. The tab in ForeverCore Hub was checked with a simulated client only.

- Grudges, bounties, towers and guild records live in memory and end with a restart
- The module never raises the bot limit. Under heavy load it ends wars and logs bots out

## More details

- [LivingFactions](docs/DETAILS.md)

The notes in the module folders come from the ForeverCore source. Where they differ about testing, this page is newer.

## Credits and license

Made by Tempritscher (OxideGer) with the help of Claude Code.

Licensed under the [GNU General Public License, version 2](LICENSE), like TrinityCore and ForeverCore.

<sub>An unofficial fan project. Not affiliated with or endorsed by Blizzard Entertainment. World of Warcraft is a trademark of Blizzard Entertainment, Inc.</sub>
