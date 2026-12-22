# The Astronomer's Last Hour

[![make.fun](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600) [![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/ziberwew/best-escape-room-game-20261221-1600/rank.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600/leaderboard) [![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/ziberwew/best-escape-room-game-20261221-1600/reward.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600)

An original one-room escape game. The old astronomer has locked you in his
observatory library at midnight. One room in a single frame — bookshelf,
stopped grandfather clock, moonlit window, painting, desk, telescope and a
heavy door — and three locks between you and dawn. Every clue is hidden in
plain sight.

## How to play

Open `game/index.html` in a desktop browser (works offline, no build step),
or run `node main.ts` to produce the submission bundle in `/output`
(`MAKEFUN_OUTPUT_DIR=out node main.ts` locally).

- **Click** objects to inspect them; hovering names what you can touch.
- **Inventory bar** at the bottom: click an item to hold it, then click where
  it belongs. Keys `1`–`6` select items.
- **Lock 1 — coded drawer:** three brass wheels want a time. What time did
  the room stop?
- **Lock 2 — keypad safe:** hidden behind the painting. Its four digits are
  written in invisible ink — find the UV torch (`U` toggles it) and look at
  the glass.
- **Lock 3 — symbol dial:** the door turns only with a star crank, set to the
  order the red book of sky-lore names.
- `J` journal · `H` hint (3 available, −150 each) · `Esc` close/pause.

## Features

- Complete point-and-click escape loop: inspect panels, keypad, dial wheels,
  inventory, objectives ribbon, timer, score and a dawn win screen with
  star rating.
- **UV light mode** reveals invisible-ink clues and makes hidden moon shards
  glow; **candlelight mode** dims the room to lamplight.
- **Auto-journal** records every clue you find so codes are never lost.
- **3 hidden moon shards** (+100 each), **no-hint bonus** (+300), speed bonus.
- Fully hand-drawn canvas art (no assets) and a WebAudio synth for clicks,
  locks, chimes and the dawn fanfare. Pause, restart, help overlay, hover
  labels and keyboard play included.
- `?shot=1..4` renders deterministic screenshot poses (room, keypad safe,
  UV reveal, escape).

MIT licensed. Original idea, art, names and sounds.
