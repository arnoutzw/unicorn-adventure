# 🦄 Unicorn Ice Cream Dash 🍦

A cute browser game! Help the unicorn collect every ice cream and gallop
through the bunny forest to reach the candy castle — while dodging thorn
bushes and grumpy bees.

## Play

Just open [`index.html`](index.html) in any modern browser — no build step,
no dependencies, everything is in one file.

Or serve it locally:

```sh
npx serve .        # or: python3 -m http.server
```

## How to play

| Action | Keys |
| ------ | ---- |
| Move   | ← → or A / D |
| Jump   | Space, ↑ or W |
| Double jump | press jump again in mid-air (rainbow sparkles!) |
| Start / retry | Space, Enter or tap |

On phones and tablets, on-screen touch buttons appear automatically.

## Goal

- 🍦 Collect as many of the 30 ice creams as you can — 3 stars for all of them!
- 🏰 Reach the pink castle at the end of the forest.
- 💔 You have 3 hearts. Thorn bushes and bees each cost one — after a hit
  you're briefly invincible.
- 🐰 The bunnies are friendly. Say hi!

## Tech

Plain HTML5 canvas + vanilla JavaScript in a single file. All art is drawn
procedurally on the canvas (no image assets) and sound effects are synthesized
with the Web Audio API. The level layout is generated from a seeded RNG so
every playthrough is the same fair course.
