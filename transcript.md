# AI build transcript (summary)

Game: 星尘夜市 · Stardust Night Market
Bounty: make.fun "Make the best open world game" (best-open-world-game-20261224-0000)
Built: 2026-12-26, by an AI coding agent (Muse) working for the entrant.

## What was asked

Find a free, worthwhile bounty that could be entered from zero (no entry fee, no
wallet funding), build the entry in the cloud, and only ask the entrant for key
clicks/signatures. Other sites and project submissions were also in scope.

## How it was built

1. Scanned open make.fun bounties and other free opportunities. Rejected paid-entry
   and low-expected-value options (a Sharpe-ratio desk round was backtested and
   stop-lossed; a Rego desk round needed an entry fee). Selected the free
   open-world game bounty: $175 USDC, 50 paid places, no entry fee.
2. Designed an original game around a night-market food-delivery theme: a
   3400×2500 town with six named landmarks (Central Kitchen, noodle shop,
   teahouse, riverside barbecue, night-market stalls, station), a river, avenues,
   a plaza, buildings, trees and wandering NPCs.
3. Implemented `game/index.html` as one static file: canvas rendering, keyboard
   movement (WASD/arrows, Shift to run), scooter mount/dismount (E), a delivery
   quest loop (pick up at the Central Kitchen, deliver to a landmark, 5 orders),
   golden route guidance, minimap, HUD, day/night cycle, simple beep sounds,
   score/timer and a win screen. No dependencies and no network requests, so it
   plays offline from its own files.
4. Checked the inline JavaScript syntax with Node.
5. Upgraded the presentation to isometric 3D at the entrant's suggestion: extruded
   buildings with lit windows, depth sorting, shadows, lantern glow along the
   avenues, a target beacon pillar and a player marker, still one static file
   with no dependencies. Re-checked the JavaScript syntax and re-captured the
   screenshots from the 3D build.
6. Prepared the submission materials: README with the bounty badges, MIT LICENSE,
   `main.ts` (Node 22 entrypoint based on the kit starter, handing in `game/` and
   `screenshots/` and writing `dossier.json` via the vendored library),
   `vendor/makefun-game.ts` copied byte-for-byte from the kit starter after
   reviewing it (Node standard library only, reads local files, no network), and
   real screenshots captured by rendering the game in a local headless Chromium
   and driving it with keyboard input.
7. The entrant approved creating a public GitHub repository and submitting; the
   wallet signature at submission is done by the entrant personally.

No entry fee was paid and no third-party game assets, art or code were copied;
all names, art (canvas-drawn) and code are original to this entry, apart from the
kit's vendored `vendor/makefun-game.ts` and the starter-derived `main.ts` hand-in
logic.
