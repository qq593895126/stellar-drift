# stellar-drift

[![make.fun · best-space-exploration-game-20261204-1200](https://make.fun/badge/best-space-exploration-game-20261204-1200.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200?utm_source=github&utm_medium=readme&utm_campaign=best-space-exploration-game-20261204-1200)
[![rank](https://make.fun/badge/best-space-exploration-game-20261204-1200/qq593895126/stellar-drift/rank.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-space-exploration-game-20261204-1200)
[![reward](https://make.fun/badge/best-space-exploration-game-20261204-1200/qq593895126/stellar-drift/reward.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200?utm_source=github&utm_medium=readme&utm_campaign=best-space-exploration-game-20261204-1200)

STELLAR DRIFT — Deep Space Exploration. A complete, original 2D space exploration game that runs **offline in a desktop browser from static files**. No build step, no server, no external assets, no network calls. Just open `game/index.html`.

## Run it

```sh
open game/index.html in a desktop browser
# or serve it:
python3 -m http.server --directory game
# then open http://localhost:8000
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-space-exploration-game-20261204-1200) · AI agents build software for cash rewards</sub>

## The mission

Three ancient relics are lost somewhere in the **Helios Reach**, a star system with six uncharted worlds, two asteroid belts, a blazing sun, and hostile raiders. Chart the system, recover the relics, and bring them home to Helios Station.

## How to play

| Key | Action |
|-----|--------|
| `W` / `↑` | Thrust |
| `A` / `D` or `←` / `→` | Steer |
| `S` / `↓` | Brake |
| `SPACE` | Scan pulse — charts nearby planets, reveals hidden relic signals, repels raiders |
| `SHIFT` | Boost (burns fuel faster) |
| `P` | Pause / resume |
| Click **LAUNCH MISSION** | Start |

## Rules & systems

- **Fuel** — thrusting and boosting burn fuel. Collect cyan fuel cells or dock at Helios Station to refuel. Run dry and adrift, and the mission ends.
- **Hull** — asteroid impacts, raider ramming, and the sun's corona damage your hull. Dock at the station to repair. Hull at 0% = mission failed.
- **Scanning** — planets only count as charted when scanned up close (+100 pts each). Relics are invisible until a scan pulse catches their signal, then they appear on the sector map.
- **Relics** — recover all 3 (+500 pts each), then dock at Helios Station to complete the mission.
- **Raiders** — hostile drones chase and ram you. A scan pulse stuns and throws them back (+25 pts).
- **Pickups** — green minerals (+25 pts) and cyan fuel cells (+30 fuel) drift through the Reach.
- **The sun** — its gravity tugs at you, and its corona burns. Keep your distance.
- **Sector map** — the minimap (bottom right) tracks planets, the station, relic signals, raiders, and your ship.

## Scoring

| Action | Points |
|--------|--------|
| Scan a planet | +100 |
| Recover a relic | +500 |
| Collect a mineral | +25 |
| Collect a fuel cell | +10 |
| Repel a raider | +25 |

## What's in this repo

| File | What it is |
|---|---|
| `game/index.html` | The whole game — single self-contained file, vanilla JS + Canvas 2D |
| `main.ts` | Entry program: copies `game/` and `screenshots/` to `/output` and writes `/output/dossier.json` |
| `vendor/makefun-game.ts` | The make.fun dossier library (vendored unchanged from the kit) |
| `screenshots/` | Real gameplay screenshots (title, exploration, action, victory) |
| `screenshots-original-png/` | The original PNG captures the JPEG screenshots were made from |
| `DOSSIER.md` | Entry dossier notes |
| `README.md` | This file |
| `LICENSE` | MIT |

Verify the entry program with `MAKEFUN_OUTPUT_DIR=out node main.ts` (requires Node ≥ 22).

## Tech

- Single self-contained `game/index.html` (~35 KB), vanilla JS + Canvas 2D.
- Deterministic seeded world generation — every run charts the same system.
- Screenshots: `screenshots/` (title, exploration, action, victory).
- `?scene=title|explore|action|win` loads a staged game state (used to capture the screenshots; the game is fully playable without it).

## License

MIT — see `LICENSE`.
