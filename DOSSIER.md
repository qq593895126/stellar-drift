# STELLAR DRIFT — Entry Dossier

**Bounty:** Make the best space exploration game ($175, 50 places paid)
**Deadline:** Mon 7 December 2026, 20:00 Beijing (12:00 UTC)
**Entry type:** Complete original browser game, static files, offline-capable

## What it is

STELLAR DRIFT is a top-down 2D space exploration game set in the fictional
Helios Reach star system. The player pilots a survey ship across a 4200×4200
unit system containing:

- 6 distinct planets (desert, frozen ocean, jungle, ringed gas giant, volcanic, crystal)
- a blazing central sun with gravity and a damaging corona
- 2 asteroid belts + scattered rocks (~140 asteroids)
- 3 hidden ancient relics (revealed only by scanning)
- 3 hostile raider drones
- Helios Station (dock to refuel, repair, and complete the mission)
- 28 collectible pickups (minerals, fuel cells)

## Win / lose

- **Win:** scan the system, recover all 3 relics, dock at the station.
- **Lose:** hull reaches 0% (asteroids / raiders / sun) or fuel runs out while adrift.

## Why it plays well

- Newtonian flight with thrust, steering, braking, and boost — skill-based movement.
- Resource tension: fuel and hull are both finite and both recoverable only by docking.
- Discovery loop: scanning is the core verb — it charts planets, reveals relics, and doubles as defense against raiders.
- Full HUD: fuel/hull bars, score, relic count, mission timer, objectives checklist, event log, live sector minimap.

## Visuals

- Baked nebula + 900-star parallax background, glowing sun with corona, gradient planets with atmosphere glow and rings, particle thrusters, explosions, scan-pulse rings, floating score text, scan-flash effect, and a glassmorphism HUD.
- All art is procedural (Canvas 2D) — zero external assets, so it loads instantly offline.

## Files

- `index.html` — the entire game (HTML + CSS + JS, no dependencies)
- `screenshots/01-title.png` — title screen
- `screenshots/02-exploration.png` — exploring near Veyra with HUD and sector map
- `screenshots/03-action.png` — raider attack, scan pulse, asteroid field
- `screenshots/04-victory.png` — mission-complete screen at the station
- `README.md`, `DOSSIER.md`, `LICENSE` (MIT)

## How to run

Open `index.html` in any desktop browser. No server needed (also works from `file://`).

## Verification

- Play-tested in headless Chromium: no console errors; thrust/steering, scanning, relic pickup, scoring, docking, win and lose paths all exercised.
- Screenshots are real rendered frames of the game (staged via `?scene=` states for framing).
