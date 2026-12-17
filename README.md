<div align="center">

# ComfyGames-3D

**English** · [日本語](README.ja.md)

**Two 3D games, one HTML file each.**

Turbo Kart 8 arcade racing and the ComfyCraft voxel sandbox,
packed together. No account, no install. Both games run fully
offline from a single file.

[![Version](https://img.shields.io/badge/version-v1.0-blue)](https://github.com/TheComfyProject/ComfyGames-3D/releases/tag/v1.0)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Live Demo](https://img.shields.io/badge/demo-GitHub%20Pages-orange)](https://thecomfyproject.github.io/ComfyGames-3D/)

### [TRY IT ONLINE](https://thecomfyproject.github.io/ComfyGames-3D/) &nbsp;·&nbsp; [DOWNLOAD THE RELEASE](https://github.com/TheComfyProject/ComfyGames-3D/releases/latest)

</div>

## The games

### Turbo Kart 8: Overdrive Deluxe

![Turbo Kart 8](docs/screenshots/turbokart.png)

A 3D arcade kart racer. Race 8 karts across 3 circuits
(Sunshine Circuit, Starlight Rainbow Road, Magma Fortress),
drift for mini-turbos, throw items, and unlock drivers and parts
in the garage. Modes: Grand Prix, VS Race, Battle Mode,
Time Trials with ghost attack, and a peer-to-peer online lobby.

### ComfyCraft

![ComfyCraft](docs/screenshots/comfycraft.png)

A voxel sandbox in the browser. Generate a world from a seed,
mine blocks, craft tools and armor, eat to keep your hunger up,
and build whatever you like. Survival and creative modes
(double-tap Space to fly in creative). Worlds are saved in your
browser's IndexedDB on your own device.

## What is new in v1.0

First release of the ComfyGames-3D pack: Turbo Kart 8: Overdrive
Deluxe and ComfyCraft in one repository with a launcher page.
Both games are single self-contained HTML files with no external
requests on load; the only network use is the optional Turbo Kart 8
online lobby.

## Getting Started

### Option 1: Play online

Open the [live demo](https://thecomfyproject.github.io/ComfyGames-3D/)
and pick a game.

### Option 2: Download and run locally

Download `TurboKart8.html` and/or `ComfyCraft.html` from the
[latest release](https://github.com/TheComfyProject/ComfyGames-3D/releases/latest)
and open the file in a modern browser. Everything each game
needs is embedded in its file (Three.js, the CSS, and the
fonts where used), so there are no CDN requests and no build
step. Solo play works completely offline, including from a
local file; only the Turbo Kart 8 online lobby needs a network
connection.

## Controls

### Turbo Kart 8

| Action | Keys |
| --- | --- |
| Accelerate / Brake | W / S or Up / Down |
| Steer left / right | A / D or Left / Right |
| Hop, trick and drift | Space or Shift |
| Use / hold shield item | E / Enter / Z / Left click |
| Throw forward / back | W + E / S + E |
| Look behind / Rescue | C / R |

Touch controls are available on touch devices.

### ComfyCraft

| Action | Keys |
| --- | --- |
| Move | W A S D |
| Look | Mouse (click the screen to lock the pointer) |
| Mine block | Hold Left click |
| Place block / eat / use crafting table | Right click |
| Jump | Space |
| Sprint | Shift or double-tap W |
| Fly (creative) | Double-tap Space, Space / Shift for up / down |
| Inventory and crafting | E |
| Select hotbar slot | 1-9 or mouse wheel |
| Pause | Esc |

Touch controls (D-pad, MINE, USE, JUMP) appear on touch devices.

## How online play works

Online play uses a PeerJS / WebRTC peer-to-peer lobby: one player
hosts a room and shares the Room ID, and friends join with that ID.
There is no game server; the connection is set up through the
public PeerJS signaling service, so online play needs a network
connection. Everything else in this pack works offline.

## Privacy

No accounts, no analytics, no tracking. ComfyCraft worlds and
Turbo Kart 8 progress are stored locally in your browser.
The only network traffic is the optional Turbo Kart 8 online
lobby described above; as with any direct peer-to-peer
connection, your IP address is visible to the other players
in your room, so share Room IDs only with people you trust.

## Known Limitations

- The Turbo Kart 8 title screen still shows v1.0-beta
- Two-device online play has not been verified on real hardware yet
- Saved data lives in the browser. Clearing site data deletes ComfyCraft worlds and Turbo Kart 8 progress

## License

MIT. See [LICENSE](LICENSE). Embedded libraries keep their own
licenses: Three.js and PeerJS are MIT-licensed.
