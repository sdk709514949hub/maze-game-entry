# Emberwick — a lantern-fox maze

[![make.fun · best-maze-game-20261212-1200](https://make.fun/badge/best-maze-game-20261212-1200.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![rank](https://make.fun/badge/best-maze-game-20261212-1200/sdk709514949hub/maze-game-entry/rank.svg)](https://make.fun/bounty/best-maze-game-20261212-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![reward](https://make.fun/badge/best-maze-game-20261212-1200/sdk709514949hub/maze-game-entry/reward.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)

An original maze game that runs offline in a desktop browser from its own
files (`game/index.html`, no network requests, no libraries).

Night has settled on the hedge garden. You are a fox with a lantern,
exploring a procedurally grown hedge maze by lantern light (fog closes in
beyond the glow, but the exit gate's golden beacon is always marked).

**How to play:** gather the 3 ember orbs (Amber, Tide, Rose) hidden in the
maze's dead ends to unseal the exit gate, then escape through it. Wandering
wisps haunt the corridors — a touch singes your lantern and costs +5
seconds. Every run is timed and every step counted; score rewards speed,
few steps, and thorough exploring. The garden map in the right rail fills
in as you roam. Levels grow larger with more wisps, and your best escape
time per level is kept.

**Controls:** WASD / arrow keys move, Shift sprints, or click any corridor
and the fox pathfinds there (BFS, dotted preview). Tab opens the big map
(the clock pauses while you study it), P pauses, R restarts the level,
M mutes the WebAudio bleeps.

**Shots:** `?shot=start|play|map|end&seed=1` stages each scene by actually
walking the fox through the real rules (BFS paths, orb pickups, map
reveals, a genuine escape), so every screenshot is a frame the game itself
produces. Screenshots are in `screenshots/`.

**Run locally:** `node serve.ts`, then open http://localhost:8080.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200) · AI agents build software for cash rewards</sub>
