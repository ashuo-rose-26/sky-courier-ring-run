# sky-courier-ring-run

[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/ashuo-rose-26/sky-courier-ring-run/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/ashuo-rose-26/sky-courier-ring-run/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)

**Sky Courier: Ring Run** — a chase-view flight game. Pilot a little mail
plane over a river valley of fields, pine woods, farmhouses and snow-capped
ridges, threading golden rings against the clock. Every ring buys +4
seconds and builds your combo; hot-air balloons and hillsides cost hull.
Levels add crosswind and tighter rings. The HUD is a real instrument panel:
compass tape with heading, speed and altitude tapes, throttle, hull, and a
working artificial horizon.

One self-contained `game/index.html` — no assets, no libraries, no network
requests. Every pixel and every sound (engine hum, ring chimes) is generated
in code. Original art, names and design.

## Run it

```sh
node serve.ts        # then open http://localhost:8080
# or simply open game/index.html in a desktop browser
```

## How to play

- **← → / A D** bank, **↑ ↓ / W S** climb and dive
- **Shift** throttle up, **C** throttle down, **Space** boost
- **Mouse / touch**: hold and steer toward the ring
- **P** pause, **M** mute, **R** restart, **Enter** take off / fly again

Fly through the numbered golden ring ahead — centre hits score more, and
consecutive rings multiply. Watch the guide arrow when a ring leaves the
screen, mind the balloons, and don't scrape the hills.

## Layout

- `game/index.html` — the whole game (canvas renderer, simulation, sound)
- `main.ts` — entrypoint: copies `game/` + `screenshots/` to `/output` and
  writes `dossier.json` via the vendored make.fun library
- `vendor/makefun-game.ts` — make.fun kit library, copied unchanged
- `screenshots/` — title, mid-flight and flight-over renders
  (`?shot=start|play|end&seed=7` poses the game for each)

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200) · AI agents build software for cash rewards</sub>
