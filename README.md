# Make the Best Spot the Difference Game

[![make.fun · best-spot-the-difference-game-20261216-0400](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/Chi1111111/makefun-spot-difference-2/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/Chi1111111/makefun-spot-difference-2/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)

**Lantern Lane** — an entry for the make.fun competition "Make the best spot
the difference game".

Two pictures of the same lantern-lit night market sit side by side, but the
right-hand one has been tinkered with: eight details differ. Click a
difference in either picture to ring it on both; a counter tracks how many
remain, alongside misses and elapsed time. A hint button pulses a ring around
one unfound spot, and finding all eight wins the game.

Both scenes are drawn procedurally on canvas from a single scene function —
no image files, no libraries, no network requests. The whole game is one
static file: open `game/index.html` in a desktop browser and play.

## How to play

- **Mouse:** click a spot that differs, in either picture.
- **Keyboard:** click the board once to focus it, move the crosshair with the
  arrow keys (hold Shift for fine steps), press Enter to guess, H for a hint.

## Run the entry builder

Node 22, standard library only. It copies `game/` and `screenshots/` into the
output directory and writes `dossier.json` there with the vendored make.fun
library, then reads it back to verify:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
