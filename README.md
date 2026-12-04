[![make.fun · build-a-word-game](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01) [![rank](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/lixin1997-art/wordstorm/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01) [![reward](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/lixin1997-art/wordstorm/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)

# WORDSTORM — Anagram Arcade

A storm scattered the Great Lexicon. You are the Wordkeeper: tap letter tiles to build words,
hunt down the hidden **Master Word** (the one word that uses every tile) before the clock runs
out, and restore the lexicon round by round.

One self-contained HTML file — no dependencies, no network, works offline. Open `index.html`
in any browser and play.

## How to play

- **Tap tiles** (or type on the keyboard) to spell a word of 3+ letters, then hit **Enter**
  (the button glows when your current selection is a real word)
- **Find the Master Word** — the single word using ALL tiles — to clear the round
- Every other valid word scores points and buys a little time; longer words buy more
- **Combo**: chain words quickly to raise your multiplier up to ×5
- **Hint** (−100 pts) reveals an unfound word; as a last resort it can reveal the Master Word
- **Shuffle** rearranges the tiles; **Clear** (or Backspace) undoes your selection
- If the timer hits zero the run ends — your best score is saved

## Scoring

- Scrabble letter values × a length multiplier (3 letters ×1 … 8 letters ×8)
- Combo multiplier ×1 / ×2 / ×3 / ×5 for fast chains
- Master Word bonus +500; each round's master comes with a real definition card
- Difficulty: **Casual** 120s · **Classic** 90s · **Blitz** 60s per round
- Rounds grow: 6-letter masters, then 7, then 8; the clock shrinks as you climb

## Under the hood

- **17,702-word dictionary** generated from word-frequency data, plus runtime stemming so
  regular inflections (plurals, -ed, -ing, comparatives, adverbs) are accepted
- 81 hand-picked Master Words, each verified to hide 25+ findable sub-words and paired with
  a hand-written definition shown on the round-clear card
- Procedural WebAudio sound (tile clicks, chimes, fanfares) — no audio files
- Mouse, touch and full keyboard play; responsive layout from phone to desktop

## Run it

```
node serve.ts        # then open http://localhost:8080
```

Or just open `game/index.html` directly in a browser.
