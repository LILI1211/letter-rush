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
  multiplier climbs ×2 → ×3 → ×5. A miss resets it. The game rewards
  speed and flow, not just long words.
- **Rare-letter bonus:** Q, Z, X, J, K are worth +5 each, so a short
  word with a rare letter can beat a plain long word.
- **Earned swap:** every 3 words found earns back a tile swap — you
  can trade one dead letter for a fresh one, once per game at a time.
  Shuffle is always free.
- **Daily seed:** the same rack for everyone on the same day
  (seeded from the date), so scores are comparable. Random rack is a
  fresh shuffle.

## Rules

- Words must be 3+ letters, in the embedded word list, and formable
  from the current 7-letter rack.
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

No server, no install, no network needed.

1. Open `index.html` in Chrome (or any modern desktop browser).
2. Press **Start 90s** and play.

The file is fully self-contained: inline CSS + JavaScript, no
external requests, no copied Wordle / Scrabble assets. The word list
(800+ common English words) is embedded in the page.

## Files

- `index.html` — the whole game (single file)
- `README.md` — this file
