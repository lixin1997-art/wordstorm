# AI Session Record — WORDSTORM

This game was built end-to-end by an AI agent (Muse) in a single working session on
2026-12-04, for the make.fun bounty "Build a Word Game People Want to Play"
(https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-1f4a2f01).
The agent wrote the game, generated its dictionary from frequency data, tested it in a
headless browser, reviewed it from a judge's perspective, fixed everything it found, and
prepared this repository. The human owner reviews the result and signs the submission.

## What was built

- **WORDSTORM — Anagram Arcade**: a TextTwist-style word game in one self-contained
  `game/index.html` (no dependencies, no network requests, works offline).
- Core loop: tap letter tiles (or type) to build words of 3+ letters; find the Master Word
  (uses every tile) to clear the round before the timer ends. Words score by Scrabble
  letter values × length multiplier, chain into combo multipliers up to ×5, and buy time.
- Story frame: a letter-storm scattered the Great Lexicon; the player is the Wordkeeper
  restoring it. Eight rotating story beats; every Master Word shows a hand-written
  definition on the round-clear card.
- 81 Master Words (26 six-letter, 28 seven-letter, 27 eight-letter), each verified by the
  game's own logic to contain at least 25 findable sub-words.
- Dictionary: 17,702 words generated from the `wordfreq` frequency lists (top-25,000
  filtered to 3–8 letters, plus 534 curated supplements). Two tiers: a 9,367-word core
  drives possible-word counts and hints; the full list plus runtime stemming (regular
  plurals, past tense, -ing, comparatives, adverbs) decides acceptance.
- Procedural WebAudio sound effects; mouse, touch and keyboard input; responsive layout.

## Testing

Headless-browser test suite (Playwright, Chromium), all passing:

- 56/56 functional checks: menu flow, scoring, combo window, duplicate / too-short /
  non-word rejection, hint (including last-resort Master Word reveal), shuffle, keyboard
  input, mouse input, round clear + definition card, timeout → game over, restart,
  Enter-button glow on valid selection, mobile 390×844 layout with no overflow and all
  8 tiles on one row, stemming positives/negatives, master-word sub-word counts.
- Autoplay check: a scripted 3-round playthrough (MASTER → TRAINS → NETWORK) completed
  with zero JS errors; all three difficulties verified.
- Screenshots captured at 1100×760 (menu, mid-game, round clear, game over) and 390×844.

## Judge-perspective self-review — issues found and fixed before delivery

1. Bottom ~40% of the desktop screen was empty → word tray now flex-grows to fill.
2. 8 tiles overflowed on 360px-wide phones → JS `fitTiles()` sizes tiles to the viewport.
3. New players might not know to press Enter → the Enter button pulses when the current
   selection is a valid word.
4. Hint could never reveal the Master Word (a dead end late in a round) → hint reveals the
   Master Word as a last resort, and a hinted master can still be submitted.
5. Round score could exceed total score after using a hint → hint cost now also reduces
   the round score.
6. Game-over word count excluded hinted words → cumulative hinted count now included.
7. Dictionary rejected common words (STALE, PETAL, PLEAT, LEAPT, BALMY, BAMBOO, CACTUS…)
   → two-tier 17,702-word dictionary + runtime stemming.
8. Combo window was a fixed 5s for every difficulty → now per-difficulty (7s/5s/4s).
9. PLANETS / PIRATES / TRIANGLE were playable words but not masters with definitions →
   added as Master Words with hand-written definitions.

## Repository layout

Follows the make.fun game-kit format: `main.ts` hands in `game/` + `screenshots/` and
writes `dossier.json` via the vendored `vendor/makefun-game.ts` (kit copy, unchanged).
`serve.ts` serves the game locally for a quick look.
