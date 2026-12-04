[![make.fun](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![rank](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/LILI1211/letter-rush/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![reward](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/LILI1211/letter-rush/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)

# Letter Rush — 90-Second Word Game

An original browser word game built for the make.fun bounty
“Build a Word Game People Want to Play”
($100, 10 places, ends Dec 7 2026 04:00 CST).

## What it is

You get **7 random letters** and **90 seconds**. Build as many valid
words (3+ letters) as you can from that rack. Each letter can be used
once per word.

## What makes the wordplay original

- **Rush combo:** submit another valid word within 8 seconds and your
  multiplier climbs ×2 → ×3 → ×4 → ×5 (capped at ×5). A miss resets
  it. The game rewards speed and flow, not just long words.
- **Rare-letter bonus:** Q, Z, X, J, K are worth +5 each, so a short
  word with a rare letter can beat a plain long word.
- **Earned swap:** you start with 1 tile swap, and every 3 words found
  earns another one (max 1 held at a time) — trade one dead letter for
  a fresh one. Shuffle is always free.
- **Daily seed:** the same rack for everyone on the same day
  (seeded from the date), so scores are comparable. Random rack is a
  fresh shuffle.

## Rules

- Words must be 3+ letters, in the embedded word list (2,226 words),
  and formable from the current 7-letter rack.
- Score: 3 letters = 10, 4 = 20, 5 = 35, 6 = 55, 7 = 80,
  plus rare-letter bonuses, times the combo multiplier.
- A word already found does not score again.
- Timer: 90 seconds. When it hits 0 the game ends and shows your
  score, word count and best word.

## Controls

- **Mouse:** click letter tiles to add them, click again to remove.
- **Keyboard:** type letters to add them, `Enter` submit,
  `Backspace` undo last letter, `Space` shuffle.
- **Buttons:** Submit, Clear, Shuffle, Swap 1 tile, Daily seed,
  New random rack, Start 90s, Play again.

## How to run

No install, no network needed. The game is static files under `game/`.

```sh
node serve.ts
# then open http://localhost:8080
```

Or serve `game/` with any static HTTP server and open `index.html`.
The file is fully self-contained: inline CSS + JavaScript, no
external requests, no copied Wordle / Scrabble assets.

## Files

- `game/index.html` — the whole game (single self-contained file)
- `main.ts` — make.fun entrypoint: copies `game/` + `screenshots/`
  to `/output` and writes `dossier.json`
- `vendor/makefun-game.ts` — make.fun dossier library, unchanged
- `serve.ts` — tiny local static server for `game/` (dev convenience)
- `screenshots/` — 3–4 real browser screenshots of the game
  (see `SCREENSHOTS-NEEDED.md`)
- `README.md` — this file
- `LICENSE` — MIT
