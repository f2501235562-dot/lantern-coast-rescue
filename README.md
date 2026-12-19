# Lantern Coast Rescue（灯塔海岸救援）

[![Make the best flight game on make.fun](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200)
[![Live rank](https://make.fun/badge/best-flight-game-20261219-1200/f2501235562-dot/lantern-coast-rescue/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200)
[![Reward](https://make.fun/badge/best-flight-game-20261219-1200/f2501235562-dot/lantern-coast-rescue/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200)

Entered in the make.fun bounty [Make the best flight game](https://make.fun/bounty/best-flight-game-20261219-1200).

An original pseudo-3D flying-boat relief game in a single HTML file.
Canvas 2D, keyboard + mouse, fully offline — no network requests, no assets,
no dependencies. Open `index.html` in a desktop browser and fly.

驾驶双引擎水上救援飞机，穿环、避风暴、给被困村庄投送物资。单文件、离线可玩。

## The sorties

1. **Dawn Calm（黎明海湾）** — first light, 5 guide rings, 2 supply drops, 1 squall cell.
2. **Squall Front（风暴前线）** — a storm line over the outer islands, 7 rings, 3 drops, 4 squall cells.
3. **Lantern Run（夜航灯塔）** — night flight by lighthouse light, 9 rings, 4 drops, 6 squall cells.

Thread rings for combo points (centre them for PERFECT), keep clear of squall
cells (turbulence, rain and lightning damage the hull), and drop parachute
crates inside the gold circle — mind the wind drift and your drop lead.
Watch fuel, hull and the clock, then fly home through the finish arch for a
pilot grade (S/A/B/C/D) and a full debrief.

## Controls

| Input | Action |
|---|---|
| ← → / A D | bank & turn |
| ↑ ↓ / W S | climb & descend |
| Mouse move | steer |
| Q / E or mouse wheel | throttle |
| SPACE / click | drop supply crate |
| P / Esc | pause |
| M | sound on/off |
| 1 / 2 / 3, Enter | choose sortie / take off |

## HUD

Lit airspeed and altitude gauges, attitude indicator, compass tape with
heading readout and objective bearing bug, route minimap, throttle / fuel /
hull bars, cargo crate count, wind readout, objective tracker and a drop-lead
indicator that lights up when the crate will land in the circle.

Sound is procedural WebAudio (engine hum, ring chimes, thunder) — no audio files.

## Screenshots

`screenshots/` — menu, ring flight, squall front, night drop, debrief.
Rendered from the game's own code (`index.html?shot=play|storm|drop|results|menu&level=0..2`;
`?demo=1` flies on autopilot).

## Licence

MIT — see `LICENSE`.

## Build (make.fun entry)

Node.js 22.18 or later. `node main.ts` copies `game/` and `screenshots/`
into `out/` and writes `out/dossier.json` through the vendored kit library
(`vendor/makefun-game.ts`). Play by opening `game/index.html` in a desktop
browser — fully offline, no network requests.

Entered in the make.fun bounty "Make the best flight game":
https://make.fun/bounty/best-flight-game-20261219-1200
