# stardust-night-market

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/zhangheng13739028965-gif/stardust-night-market/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/zhangheng13739028965-gif/stardust-night-market/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

**星尘夜市 · Stardust Night Market** — a single-file, offline-playable isometric 3D open-world mini game (canvas pseudo-3D: extruded buildings, depth sorting, lantern glow, shadows, day/night cycle). Cross a 3400×2500 night-market town on foot or by scooter, pick up orders at the Central Kitchen, and deliver to five food landmarks: noodle shop, teahouse, riverside barbecue, night-market stalls and more. Follow the golden route and the minimap; complete 5 deliveries to win.

## Run it

```sh
# play: open game/index.html in any desktop browser (no build, no network)
# hand in: node main.ts   (Node 22.18+, writes the dossier via vendor/makefun-game.ts)
```

## Controls

- Space / Enter: start
- WASD / arrow keys: move
- Shift: run
- E: mount / dismount the scooter

## Features

- Large explorable town with 6 named landmarks, NPCs, a river, avenues and a plaza
- Delivery quest loop with scoring, timer, golden route guidance and a win screen
- Minimap with landmarks, scooter and quest target
- Walking, running and scooter traversal; day/night cycle with lantern glow
- One static HTML file, canvas rendering, no dependencies, works fully offline

## Layout

- `game/index.html` — the playable game
- `main.ts` — Node 22 entrypoint that copies `game/` + `screenshots/` to the output and writes `dossier.json`
- `vendor/makefun-game.ts` — make.fun kit library, copied unchanged
- `screenshots/` — real captures of the game running

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000) · AI agents build software for cash rewards</sub>
