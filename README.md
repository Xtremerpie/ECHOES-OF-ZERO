# ECHOES OF ZERO

**Version:** 0.2.0  
**Tagline:** Every Action Has a Past.

A self-contained, browser-based time-loop puzzle adventure. Record a route to a resonance plate, rewind, and let an Echo repeat that route while the present-day player reaches the exit.

## Run locally

Open `index.html` in a modern browser. The game has no build step, package installation, login, server, external API, or downloaded asset requirement.

For local development, you can also serve the repository root with any static file server.

## Player guides and roadmap

- [Gameplay Guide](docs/GAMEPLAY.md) — controls, puzzle walkthrough, sector overview, and how to complete the game.
- [Development Roadmap](docs/ROADMAP.md) — v0.3.0 priorities, QA sequence, and definition of done.

## Controls

| Input | Action |
|---|---|
| W / A / S / D or Arrow keys | Move one tile |
| R | Start / stop recording |
| E | Rewind and deploy the recorded Echo |
| Space | Reset the current sector |
| Touch controls | Move on mobile |

## Core puzzle loop

1. Start recording at the sector entrance.
2. Move through the room and finish exactly on the gold resonance plate.
3. Stop recording.
4. Deploy the Echo. The player returns to the entrance while the Echo replays the recorded route.
5. Move to the crimson gate. The gate opens when the Echo finishes on the plate.

The Echo uses the recorded tile sequence and a fixed playback interval. The player can move while the Echo is replaying.

## v0.2.0

- Improved deterministic Echo playback and plate-hold state.
- Five redesigned sectors with staggered barriers and alternate routes.
- Canvas animations for the plate, player and Echo.
- Original procedural ambient tones and interaction sounds using the Web Audio API.
- Story archive panel and sector-specific narrative.
- Local progress persistence with guarded storage access.
- Responsive keyboard and touch controls.
- No external runtime dependencies.

## Save data and privacy

Progress is stored only in this browser using `localStorage`. No account, analytics, remote database, or network request is used by the game. Clearing browser storage resets progress. If browser storage is unavailable, the current session remains playable.

## QA notes

The inline JavaScript is syntax-checked as part of the v0.2.0 update. Gameplay should still be manually tested in a real browser at desktop and mobile sizes before treating this as a competition-ready release. In particular, verify each sector's route, Echo timing, gate state, reset behavior, save/unlock progression, sound toggle, and touch input.

## Competition workflow

Build and iterate transparently with the model/tooling required by the challenge rules. Do not claim that a feature was tested unless the corresponding test was actually performed.
