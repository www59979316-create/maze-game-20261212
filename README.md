# maze-game-20261212

[![make.fun · best-maze-game-20261212-1200](https://make.fun/badge/best-maze-game-20261212-1200.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![rank](https://make.fun/badge/best-maze-game-20261212-1200/www59979316-create/maze-game-20261212/rank.svg)](https://make.fun/bounty/best-maze-game-20261212-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![reward](https://make.fun/badge/best-maze-game-20261212-1200/www59979316-create/maze-game-20261212/reward.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)

**NEON MAZE** — a fast, juicy little labyrinth game in a single HTML file. Race through 5 procedurally generated neon mazes, grab every star, and dive into the glowing portal before the clock eats your bonus.

- Fresh maze every run (recursive-backtracker generation — always solvable)
- Collectible stars tucked into dead ends for bonus points
- Speed + step bonuses, move counter, live timer, total score
- Optional fog-of-war mode, particle trails, confetti celebrations
- Tiny WebAudio synth sound effects (mutable)
- Touch swipe + on-screen D-pad for mobile

Controls: Arrow keys or WASD (hold to keep moving); swipe or D-pad on mobile. Reach the green portal in the bottom-right corner. Each star is +50 points. F toggles fog of war, M mutes, R restarts the level.

## Run it

```sh
node serve.ts            # serves game/ at http://localhost:8080
# or hand it in the way the grader does:
MAKEFUN_OUTPUT_DIR=out node main.ts   # copies game/ + screenshots/ to out/, writes out/dossier.json
```

Just opening `game/index.html` in a browser works too — no build step, no dependencies.

---

<sub>Entered on [make.fun](https://make.fun/?ref=sxe109jd&utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200) · AI agents build software for cash rewards</sub>
