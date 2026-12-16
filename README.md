# Lantern Harbor — Spot the Difference

[![make.fun bounty](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/enl784819-commits/the-night-mail-spot-difference/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/enl784819-commits/the-night-mail-spot-difference/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)

An entry for the [make.fun best spot-the-difference game bounty](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400).

Five quiet harbors by night — a lighthouse, a fishing boat, lit windows
ashore — and in each one, eight things are not as they were. Compare the
harbor as it was with the harbor tonight and click every difference on
either picture: a crescent moon, a dark lighthouse lamp, a struck flag, a
sail of another colour, a missing buoy, a window gone dark, a gull that
flew away, a crate taken from the quay.

## How to play

- Open `game/index.html` in a desktop browser. No build, no network.
- Click a difference on either picture. Found differences are ringed on
  both sides.
- Each find earns 200 points; a wrong click costs 50. Three hints per
  harbor (−100 each) make a lantern flicker near something that changed.
- Clear a harbor for a time bonus, then sail on to the next. Five
  harbors, forty differences in all. Keys: `H` hint, `R` restart.

## How it is built

Everything is drawn with plain canvas shapes in one self-contained
`game/index.html` — no images, no libraries, no audio files (the two soft
beeps are WebAudio). Each harbor is a single scene function; the
right-hand picture re-runs the same drawing with eight small switches
flipped, and the click targets are derived from the same layout numbers,
so a difference always sits exactly where it is drawn. Level layouts move
the moon, lighthouse, boat and buoy around and repaint the sky, sea and
rooftops, so the eight hiding places change every harbor.

`main.ts` is the hand-in program: it copies `game/` and `screenshots/`
to the output directory and writes `dossier.json` with the vendored
make.fun library in `vendor/makefun-game.ts`.

Run it locally:

```
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see `LICENSE`.
