# Dawn Pitch

[![make.fun bounty](https://make.fun/badge/best-soccer-game-20261207-1600.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600)
[![make.fun rank](https://make.fun/badge/best-soccer-game-20261207-1600/ardikusuma25/mf-dawn-pitch/rank.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600)
[![make.fun reward](https://make.fun/badge/best-soccer-game-20261207-1600/ardikusuma25/mf-dawn-pitch/reward.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600)

**Dawn Pitch** is a complete top-down 5v5 soccer game that plays offline in a
desktop browser from static files. Dawn (orange) takes on Dusk (blue) in two
halves of two minutes of game clock, under a rising sun.

## How to play

Open `game/index.html` in desktop Chrome (or serve `game/` with any static
server, for example `node serve.ts` and open http://localhost:8080).

- **Move** — WASD or arrow keys
- **Pass** — X (passes to the teammate in your facing direction)
- **Shoot** — hold Space to charge, release to shoot (harder shots curve)
- **Tackle** — C (light tackle, costs stamina)
- **Sprint** — hold Shift (drains stamina, recovers when you ease off)
- **Pause** — P or Esc, **Start / restart** — Space or click

## What is in the game

- A full marked pitch: centre circle, penalty boxes, goal areas, corner arcs
- Two 5-player teams with distinct kits, goalkeepers, and a ball with rolling
  physics and curve on hard shots
- Teammates who move into open space, opponents who press the ball carrier,
  and goalkeepers who track the ball and dive
- Passing, charged shooting, light tackling, and stamina that rewards shaping
  a move instead of chasing the ball
- Kickoff, goal banner with crowd reaction, half-time, and a full-time result
  screen — a match that can end
- Synthesised WebAudio sounds (whistle, goal cheer, kick, pass) — no sound
  files, no network requests, no external assets

## Layout

- `game/index.html` — the page; `game/src/` holds one job per file:
  `config.js` (tuning), `random.js` (seeded RNG), `input.js` (keyboard and
  pointer), `physics.js` (ball movement and collisions), `ai.js` (teammate
  and opponent brains), `world.js` (match rules and state), `render.js`
  (canvas drawing), `audio.js` (synthesised sounds), `shots.js`
  (deterministic screenshot scenes), `main.js` (boot and game loop)
- `screenshots/` — four real renders of the game in a browser
- `main.ts` — the hand-in program: copies `game/` and `screenshots/` to
  `/output` and writes `/output/dossier.json`
- `vendor/makefun-game.ts` — the make.fun dossier library, unchanged

## Screenshot scenes

Each scene plays the real rules forward from a fresh world with a fixed seed
and a simple autopilot, so the frame is what real play looks like:

- `?shot=kickoff` — kickoff formation, 0-0, clock at 02:00
- `?shot=action` — Dawn dribbling near the Dusk penalty box
- `?shot=goal` — the GOAL banner, score 1-0
- `?shot=fulltime` — the full-time screen with the final score

Built for the [make.fun best soccer game bounty](https://make.fun/bounty/best-soccer-game-20261207-1600).
