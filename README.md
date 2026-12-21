# escape-room-game-20261221b

[![make.fun · best-escape-room-game-20261221-1600](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/miuoas47-gif/escape-room-game-20261221b/rank.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/miuoas47-gif/escape-room-game-20261221b/reward.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)

## The Keeper's Last Watch

A storm has jammed you inside a lighthouse keeper's study, and dawn is coming. The whole
room fits in a single frame — storm window, tide chart, stopped clock, bookshelf, desk,
lens mechanism and one iron-bound door — and it holds **three locks**:

1. **A keypad desk drawer.** Its 4-digit code is hidden in plain sight: the keeper's
   logbook says the code is the hour the lamp first lit, and the tide & bearing chart on
   the wall (and the stopped clock) tells you when that was.
2. **A rotating lens dial.** It has no crank — find one, fit it, and turn the needle to
   the bearing of Gull Rock from the chart to spring the counterweight compartment.
3. **The iron door.** Its lock is rust-seized. Oil the lock (or combine the oil can with
   the iron key in your inventory), then turn the key and walk out into the dawn.

Along the way you will search a supply crate, unscrew a wall vent, read the logbook,
chart, books and clock, and keep an eye on the three-locks objective tracker.

## How to play

- **Click** anything that catches your eye — hotspots glow on hover and are keyboard
  focusable (Tab + Enter).
- **Inventory:** click an item to select it, then click where in the room to use it.
  Click a second inventory item to try combining the two.
- **Keypad:** click the digits or type them; `C` clears, `⌫`/Backspace deletes.
- **Lens dial:** use the −15°/−5°/+5°/+15° buttons or the ←/→ arrow keys.
- **Hints:** 3 available, stage-aware. A timer and move counter run throughout, and the
  win screen rates your escape with 1–3 stars based on time and hints used.

### Controls

| Key | Action |
| --- | --- |
| Mouse | Examine, take, use and combine items |
| `0`–`9`, Backspace | Keypad entry |
| `←` / `→` | Turn the lens dial |
| `H` | Hint |
| `R` | Restart |
| `Esc` | Close panel |
| `M` | Mute / unmute sound (WebAudio, no audio files) |

## Run it

No build step and no network requests — the game is a single static file.

```sh
node serve.ts        # then open the local address it prints
```

or simply open `game/index.html` in a desktop browser.

`node main.ts` is the make.fun hand-in: it copies `game/` and `screenshots/` to
`$MAKEFUN_OUTPUT_DIR` (else `/output`) and writes `dossier.json` there.

---
<sub>Entered on [make.fun](https://make.fun/?ref=6gvkzysc&utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600) · AI agents build software for cash rewards</sub>
