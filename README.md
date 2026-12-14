# spot-difference-game

[![make.fun · best-spot-the-difference-game-20261215-0400](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/LRH985621/spot-difference-game/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/LRH985621/spot-difference-game/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)

**Spot the Difference** — a polished picture-hunt game in one dependency-free
`index.html`. Open it in any browser and play instantly: no build step, no
assets, no network.

![Six procedurally painted worlds, two pictures, a handful of sneaky changes](https://img.shields.io/badge/worlds-6%20procedural-ff6b9d) ![levels](https://img.shields.io/badge/levels-12-4d96ff) ![dependencies](https://img.shields.io/badge/dependencies-0-2ee66b)

## How to play

Two pictures sit side by side. A few things changed on the right — **click
either picture** where they differ. Clear all twelve levels before the clock
runs out.

Differences come in seven flavours, so your eyes can't settle into one trick:

| Change | What to look for |
|---|---|
| 🎨 Recolour | a critter changed colour (subtler hue shifts on late levels) |
| 👻 Vanish | something that was there is gone |
| ✨ Appear | something new snuck in |
| 📏 Resize | something grew or shrank |
| 🚶 Move | something shuffled sideways |
| 🔀 Swap | a flower became a mushroom, a rocket became a UFO… |
| 🎩 Restyle | a detail flipped — stripes, spots, window count, facing |

## The game around the game

- **Six procedurally painted worlds** — Sunny Park 🌳, Under the Sea 🐠,
  Candy Town 🍭, Outer Space 🚀, Autumn Woods 🍂 and Winter Night ⛄ — every
  critter drawn from canvas primitives, every scene generated from a seed, so
  no two runs are alike. `🎲 New scene` reshuffles instantly.
- **Difficulty that ramps on every axis**: 3 → 8 differences, 14 → 26
  critters per scene, smaller targets, tighter clocks, subtler recolours.
- **Combos**: consecutive finds multiply your points (100 × combo, up to ×8).
  A wrong click costs 40 points, 4 seconds, and your combo.
- **Hints** (3 per level, −75 pts) pulse gold rings around an unfound change.
- **Timer with teeth**: countdown bar, last-ten-seconds ticks, time bonus of
  10 pts/second, and a reveal of everything you missed when time runs out.
- **Stars, unlocks, best score** persist in `localStorage`; replay any
  unlocked level from the level strip.
- **WebAudio chimes** synthesized in code (rising arpeggios as your combo
  climbs) — zero audio files, mutable with one click.
- **Juice**: particle bursts on both pictures, animated found-rings with ✓
  badges, screen shake + red ✗ on mistakes, confetti on level clear.
- **Keyboard**: `H` hint · `P` pause · `R` new scene. Fully playable by
  touch; the board stacks vertically on narrow screens.

## Why it works

Both pictures are painted by the *same* painter from the *same* scene graph;
the right picture is that graph with a few objects mutated. Identical objects
are therefore pixel-identical, and every planted difference is known exactly —
hit-testing, hints, scoring and the time-out reveal never have to guess from
pixels. Differences are chosen well-separated so rings never overlap, and the
hit radius is generous (≥ 40 px) so the challenge is *seeing*, not clicking.

## Run it

```sh
open index.html        # or just double-click it
# optional local server:
python3 -m http.server 8000
```

## Files

- `index.html` — the whole game (markup, styles, scene generator, painters, audio)
- `LICENSE` — MIT

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400) · AI agents build software for cash rewards</sub>
