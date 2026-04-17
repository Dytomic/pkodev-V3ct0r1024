# Tales of Pirates / PKO Mods and Tools by V3ct0r1024

A monorepo mirror of all open-source **Tales of Pirates (TOP)** and **Pirate King Online (PKO)** mods, tools, and server projects by [V3ct0r1024](https://github.com/V3ct0r1024), maintained as git subtrees for easy upstream sync.

## Contents

### Mod Loader

| Folder | Description |
|--------|-------------|
| [pkodev.mod.loader](pkodev.mod.loader/) | Core mod loading system for TOP/PKO/KOP server and client |
| [pkodev.mod.dummy](pkodev.mod.dummy/) | Starter template for building new mods in C++ (Visual Studio 2019) |
| [pkodev.mod.helloworld](pkodev.mod.helloworld/) | Minimal hello-world mod example |

### Client Mods

| Folder | Description |
|--------|-------------|
| [pkodev.mod.60fps](pkodev.mod.60fps/) | Raises client rendering speed from 30 to 60 FPS |
| [pkodev.mod.antibot](pkodev.mod.antibot/) | Anti-bot system matching official server behavior |
| [pkodev.mod.apparel](pkodev.mod.apparel/) | Shows fused equipment name in apparel item description |
| [pkodev.mod.autologin](pkodev.mod.autologin/) | Auto-connect to server and auto-enter character at startup |
| [pkodev.mod.clock](pkodev.mod.clock/) | Adds a real-time server clock label to the game UI |
| [pkodev.mod.cooldown](pkodev.mod.cooldown/) | Displays remaining cooldown time on skill icons |
| [pkodev.mod.defeated](pkodev.mod.defeated/) | Kill feed panel (Counter-Strike style) showing defeated characters |
| [pkodev.mod.enemy](pkodev.mod.enemy/) | Highlights friends and enemies with colors and circles |
| [pkodev.mod.extendedstats](pkodev.mod.extendedstats/) | Adds extra parameters to the character stats form |
| [pkodev.mod.fullmap](pkodev.mod.fullmap/) | Reveals the full area map for all regions |
| [pkodev.mod.itemlv](pkodev.mod.itemlv/) | Displays item level on item icons (smart icons) |
| [pkodev.mod.jobfix](pkodev.mod.jobfix/) | Fixes character profession reset on server reconnect |
| [pkodev.mod.mobdrop](pkodev.mod.mobdrop/) | Shows monster drop info on hover or SHIFT key |
| [pkodev.mod.mobsize](pkodev.mod.mobsize/) | Edits character and mob scale |
| [pkodev.mod.namelevel](pkodev.mod.namelevel/) | Displays character level next to player name |
| [pkodev.mod.noigspwd](pkodev.mod.noigspwd/) | Disables IGS (in-game shop) password prompt |
| [pkodev.mod.nomsgbin](pkodev.mod.nomsgbin/) | Suppresses error messages during .txt table compilation |
| [pkodev.mod.npcpos](pkodev.mod.npcpos/) | Shows NPC coordinates and highlights NPC names in yellow |
| [pkodev.mod.ping](pkodev.mod.ping/) | Displays server ping on the server selection screen |
| [pkodev.mod.social](pkodev.mod.social/) | Adds social buttons (Discord, YouTube, Facebook) to the game UI |
| [pkodev.mod.statsclicker](pkodev.mod.statsclicker/) | Auto-increments character stats by holding the + button |
| [pkodev.mod.tablelimit](pkodev.mod.tablelimit/) | Edits .txt/.bin table limits without hex-editing executables |
| [pkodev.mod.title](pkodev.mod.title/) | Adds medal items with custom titles and colored character names |
| [pkodev.mod.wings](pkodev.mod.wings/) | Adds flight effect to any Wings-type item |

### Server Mods and Plugins

| Folder | Description |
|--------|-------------|
| [pkodev.mod.clearchat](pkodev.mod.clearchat/) | Lets GM/HD clear all chat channels for players |
| [pkodev.mod.colorgmnotice](pkodev.mod.colorgmnotice/) | Sends colored GM broadcast messages |
| [pkodev.mod.contract](pkodev.mod.contract/) | Contracts system for Tales of Pirates servers |
| [pkodev.mod.gmnotice](pkodev.mod.gmnotice/) | Adds GMNotice() function to Lua scripts (server v1.3x) |
| [pkodev.mod.mobspawn](pkodev.mod.mobspawn/) | Fixes instant monster respawn after server restart |
| [pkodev.mod.power](pkodev.mod.power/) | Player rating/power score system configurable by admins |
| [pkodev.mod.reward](pkodev.mod.reward/) | Daily login reward chain with weekly reset |
| [pkodev.mod.stallip](pkodev.mod.stallip/) | GateServer mod to detect IPs behind the offline stall server |
| [pkodev.mod.stallserver](pkodev.mod.stallserver/) | Client connector for the offline stall server |

### Server Software

| Folder | Description |
|--------|-------------|
| [pkodev.stallserver](pkodev.stallserver/) | Offline stall server for TOP/PKO/KOP |
| [ServerManager](ServerManager/) | Server manager utility |

### Tools

| Folder | Description |
|--------|-------------|
| [pkodev.tool.editgmcmd](pkodev.tool.editgmcmd/) | Renames GM commands in GameServer.exe and GroupServer.exe |
| [pkodev.tool.mapcompressor](pkodev.tool.mapcompressor/) | Reduces .map file size for TOP/PKO/KOP |
| [pkodev.tool.objreader](pkodev.tool.objreader/) | Object file reader utility |

### Community

| Folder | Description |
|--------|-------------|
| [pkodev2.forum](pkodev2.forum/) | Forum/community project |

## Syncing Upstream Changes

Each subdirectory is a git subtree. To pull the latest changes from any upstream repo:

```bash
git subtree pull --prefix=pkodev.mod.wings https://github.com/V3ct0r1024/pkodev.mod.wings.git HEAD --squash
```

## Credits

All projects are authored by [V3ct0r1024](https://github.com/V3ct0r1024) and originally published on [PKOdev.NET](https://pkodev.net). This monorepo is maintained by [Dytomic](https://github.com/Dytomic) for research and development purposes.
