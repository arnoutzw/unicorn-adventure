# 🦄 Unicorn Ice Cream Dash 🍦

A cute browser game! Help the unicorn collect ice creams and gallop through
**four magical worlds** to reach the candy castle at the end of each — while
dodging thorn bushes and grumpy bees, and being kind to the bunnies.

## The four worlds

Each world has its own scenery, colours and drifting weather:

1. 🌳 **Bunny Forest** — sunny green woodland
2. 🍭 **Candy Kingdom** — pink lollipop trees and floating petals
3. ❄️ **Frostberry Snow** — snowy pines under falling snow
4. 🌙 **Twilight Glade** — a dusky meadow lit by the moon and fireflies

Bees buzz a little faster and obstacles pack a little tighter as you go.

## Speedrun timer ⏱

A live timer runs at the top of the screen and only ticks while you're
actually playing (it pauses on the between-world screens). Each world shows
its split time, and finishing all four shows your total **finish time**. Your
best time is saved in the browser and shown on the title screen — beat it for
a `🏆 New best time!`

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
| Double jump | press jump again in mid-air (rainbow sparkles!) — needed to reach the floating **sky platforms** and their bonus treats |
| Start / retry | Space, Enter or tap |

On phones and tablets, on-screen touch buttons appear automatically.

## Goal

- 🍦 Collect as many ice creams as you can in each world — 3 stars for a full,
  gentle run!
- ☁️ Some treats sit on **floating sky platforms** that only a well-timed
  **double jump** can reach. You land on top of them but can leap up through
  them from below.
- 🏰 Reach the pink castle at the end of every world to advance to the next.
- 💔 You have 3 hearts (refilled each world). Thorn bushes and bees each cost
  one — after a hit you're briefly invincible.
- 🐰 **Be gentle with the bunnies!** They're friends. Trampling a bunny on the
  ground startles it and costs you an ice cream, and it dents your star
  rating — so **jump over them** instead. Clear a world without upsetting a
  single bunny for the kindest run.

## Tech

Plain HTML5 canvas + vanilla JavaScript in a single file. All art is drawn
procedurally on the canvas (no image assets) and sound effects are synthesized
with the Web Audio API. Each world is generated from its own seeded RNG so
every playthrough is the same fair course.
