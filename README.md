<p align="center"><img src="docs/awp-lego-match.jpg" alt="KEYLON SQUAD CS:GO scoreboard on AWP LEGO" width="900"></p>

<h1 align="center">KEYLON SQUAD · CS:GO Server</h1>
<p align="center"><strong>Legacy CS:GO · AWP LEGO · SourceMod</strong></p>

The server-side companion to the KEYLON SQUAD community portals. This archive preserves the configuration of the original AWP server, from its 24-slot casual ruleset and AWP LEGO map rotation to its ranks, custom rounds, shop, and VIP perks.

## Inside the build

| Area | Configuration |
| --- | --- |
| Match settings | [Server profile](cfg/server.cfg) and [casual rules](cfg/gamemode_casual_server.cfg) with a 20-second warmup, up to 60 rounds, and GOTV settings. |
| Map rotation | [Game modes](gamemodes_server.txt), [map cycle](mapcycle_server.txt), and [map list](maplist_server.txt) centered on `awp_lego_2_keysq`. |
| Custom rounds | [ConVars](cfg/sourcemod/custom_rounds/) and [round definitions](addons/sourcemod/configs/custom_rounds/) for weapons, votes, intervals, and menus. |
| Ranks and team balance | [Levels Ranks](addons/sourcemod/configs/levels_ranks/) and the [team balancer settings](cfg/sourcemod/StatsTeamBalancer.cfg). |
| VIP and shop | [VIP settings](cfg/vip/) and [shop configuration](addons/sourcemod/configs/shop/), including StatTrak settings. |

## Use with a legacy server

This is a configuration overlay for an existing legacy CS:GO dedicated server. Install compatible builds of Metamod:Source, SourceMod, and the plugins you want to use. The plugin configuration files retain their original paths under `cfg/` and `addons/sourcemod/configs/`. See the [AlliedModders installation guide](https://wiki.alliedmods.net/index.php/Installing_SourceMod).

Copy the files into the server's `csgo/` directory, supply your own map files, and review the map rotation and plugin settings for your installation. Keep host-specific credentials in your local server configuration. The archive includes the original in-game banner and configuration files. Game binaries, compiled plugins, and map packages are separate dependencies.

## Related projects

- [KEYLON SQUAD · Frontend Demo](https://github.com/lykhomanruslan/keylon-squad-frontend)
- [KEYLON SQUAD · LRWeb](https://github.com/lykhomanruslan/keylon-squad-lrweb)
