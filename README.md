# MERIDIAN OF SALT — an open-world crossing

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/akbar9696/best-open-world-game-20261224-0000/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/akbar9696/best-open-world-game-20261224-0000/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

A complete, original open-world game that plays offline in a desktop browser
from its own static files. Built for the make.fun bounty
`best-open-world-game-20261224-0000` ("Make the best open world game").

![The vale, the village and the first stone](screenshots/1-world.jpg)

## The game

The tide took the roads. Seven meridian stones sleep across one wide vale —
4800×3600 units of saltmeadow, pinewood, glass dunes, snowcap, reedmarsh and
lakeshore, split by a river and a lake. You are the cartographer: walk it,
wind-cart it, boat it, and relight every stone before the long night.

- **World** — six biomes, a river with a toll bridge, a lake with a harbor
  lighthouse, eight named landmarks (Brinewatch Village, Saltwind Mill, the
  Harbor of Low Bells, the Observatory of Hours, the Sunken Arcade,
  Glassmarket, Pinechapel, the Old Toll Bridge), roads joining them.
- **Quest** — a seven-stone chain crossing the whole map, with a quest card,
  distance readout, a gold route thread and compass arrow in the world.
- **Travel** — on foot (sprint with stamina), by wind-cart on land, and by
  Maren's boat on the lake and river. Board and step off with `E`.
- **Atlas & minimap** — `M` opens the Atlas of the Vale: the full map with the
  drawn gold route, every landmark and stone, and click-to-set waypoints.
  A circular minimap with compass rides in the corner.
- **Living vale** — five NPCs with dialogue, shade-wisps that hunt after dark
  (swing with Space/mouse), collectible salt shards, a day/night cycle with
  dusk, stars and lit windows, and rain/mist weather.
- **Sound** — synthesised WebAudio chimes and effects; zero external assets,
  zero network requests.

## Controls

| Input | Action |
|---|---|
| WASD / arrows | move / drive / sail |
| Shift | sprint (stamina) |
| E | talk · ride cart · board boat · light a stone |
| Space / mouse click | swing |
| M / Esc | atlas |
| Touch | joystick + ACT / SWING / MAP buttons |

## Run it

Open `game/index.html` in a desktop browser — no server, no network.
Or serve the folder: `python3 -m http.server --directory game`.

`node main.ts` (Node 22.18+) copies `game/` and `screenshots/` to `out/`
(or `$MAKEFUN_OUTPUT_DIR`) and writes `out/dossier.json`.

## Screenshots

Real renders of the game's own code (`?shot=world|map|cart|boat` scenes):

- `screenshots/1-world.jpg` — village, bridge, first stone, HUD, minimap
- `screenshots/2-map.jpg` — the Atlas of the Vale with the gold route
- `screenshots/3-cart.jpg` — crossing the toll road by wind-cart at dusk
- `screenshots/4-boat.jpg` — sailing the lake at nightfall

## Layout

```
main.ts            entrypoint (Node 22): copies game + screenshots, writes dossier.json
game/index.html    the whole game (HTML/CSS/JS, no dependencies)
screenshots/       4 real renders
vendor/            makefun-game.ts, copied unchanged from the kit
LICENSE            MIT
```

## Status

Submitted to the make.fun bounty `best-open-world-game-20261224-0000`
(pot $175, deadline 2026-12-27T00:00:00Z). `vendor/makefun-game.ts` is
copied unchanged from the official kit; `main.ts` hands the dossier in
through `buildDossier`.

## License

MIT — see `LICENSE`.
