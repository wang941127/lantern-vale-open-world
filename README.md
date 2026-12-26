# lantern-vale-open-world

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/wang941127/lantern-vale-open-world/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/wang941127/lantern-vale-open-world/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

**Lantern Vale** — a complete original open-world game in one HTML file.
Cross a whole island on foot or by vale cart: follow the golden route on
the map and carry festival lanterns between Harbor Town, Lighthouse
Point, Windmill Hill, Market Village, Ember Castle, the Star
Observatory and the Shrine of Tides. Eight quests, a drivable cart with
steering and dust, sprint stamina, wandering villagers, a minimap plus
a full-screen map with your route, quest beacons, coins, particles and
a festival finale with confetti. The world is pre-rendered once
(island, river, lake, bridges, roads, forests, towns, harbor boats)
and everything plays offline with no network requests.

Controls: WASD / arrows move · Shift sprint · E get in/out of the cart
· M full map · Enter/click to start · R replay after the festival.

## Run it

Open `game/index.html` in a desktop browser — no server or build step.
To hand the entry in the way the grader does (Node 22.18+):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

That copies `game/` and `screenshots/` to `out/` and writes
`out/dossier.json` with the vendored make.fun library
(`vendor/makefun-game.ts`, copied unchanged from the kit).

Screenshots in `screenshots/` are real renders of the game's own code
(headless Chromium, `?shot=drive|play|map|castle` scenes).

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000) · AI agents build software for cash rewards</sub>
