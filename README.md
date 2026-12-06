# STRETCH! — Grow the Word

**STRETCH! is a word game where you grow one word into a longer word, one letter at a time — every word you play must contain the previous word inside it, its letters in order.**

## The wordplay at its heart

Most word games ask you to rearrange letters or guess a hidden word. STRETCH! asks you to *grow* one. The new letter can land anywhere — front, middle or end — as long as the old word survives inside the new one, in order:

```
pan → plan → plane → planet → planets → …
```

That single rule turns your whole vocabulary into a climbing wall: every word you know is either a foothold or a dead end, and picking a growable path (not just any legal word) is the real skill. Grow a word so well that nothing in the dictionary can grow it further and you bank a Maxed Out bonus instead of a penalty.

## Rules

- You are dealt a 3-letter seed word.
- Each move, enter a word that is **exactly one letter longer** than the current word, is in the game's built-in dictionary (3,264 common English words), and **contains the current word as a subsequence** (its letters in order, not necessarily adjacent).
- You have **30 seconds per move**; the clock refills after every attempt.
- A word that breaks a rule — wrong length, not in the dictionary, or missing the hidden letters — costs a **strike**. Running out of time also costs a strike. **Three strikes end the run.**
- If the current word has **no legal growth** in the dictionary, you score a **+50 Maxed Out bonus** and are dealt a fresh seed word. No strike.
- **Hints:** up to 3 per run; each reveals a word that works and costs 15 points.

## Scoring

- A successful grow scores **length²** points (a 5-letter word is worth 25).
- Plus a **streak bonus of +2 per word** in your current run of consecutive successful grows — long streaks are where the big scores live.
- Maxed Out bonus: **+50**.

## Controls

- **Type** the next word in the box and press **Enter**, or tap/click **Grow it**.
- **Hint** button for a hint, **New game** button to restart.
- Works with a physical keyboard, an on-screen/mobile keyboard, mouse and touch. The input stays focused, so you can just keep typing.

## Running it

The game is the single self-contained page at `game/index.html` — embedded dictionary, no build
step, no network connection, works fully offline. Open that file in any browser, or serve the
repository with `node serve.ts` and open http://localhost:8080.

## Files

- `game/index.html` — the whole game (HTML, CSS, JavaScript and dictionary in one file).
- `main.ts` — the make.fun hand-in program: copies `game/` and `screenshots/` to the output
  directory and writes `dossier.json` with the vendored library.
- `vendor/makefun-game.ts` — make.fun's dossier library, copied unchanged from the bounty kit.
- `serve.ts` — a tiny local static server for `game/` (development convenience).
- `screenshots/` — three screenshots of the game (start, mid-run, game over); the first by name
  is the cover.
- `README.md` — this note.
- `LICENSE` — MIT License.

A make.fun bounty entry by Evan Alana.
