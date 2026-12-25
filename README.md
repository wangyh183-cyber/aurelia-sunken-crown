# Aurelia — The Sunken Crown

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/wangyh183-cyber/aurelia-sunken-crown/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/wangyh183-cyber/aurelia-sunken-crown/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

An original open-world action adventure that runs fully offline in a desktop
browser. Explore a hand-built realm of five wild landmarks — Whisperwood
Shrine, the Ruins of Thalor, Frostpeak Altar, Gullhaven Light and the Cinder
Maw — recover the five Sun Shards from their guardians, ride the wind-cart
across the roads of Aurelia, and face the Hollow King inside Castle Aurelia.

## Run it

Open `game/index.html` in a desktop browser (Chrome recommended). No network,
no build step, no external assets: every sprite is drawn with canvas paths and
every sound is synthesized with WebAudio.

To generate the make.fun dossier locally with Node.js 22.18 or later:

```sh
mkdir -p out
MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Controls

- **WASD / arrows** — move
- **Mouse** — aim, **click** — sword attack
- **Shift** — dash (uses stamina)
- **E** — talk to villagers / ride or leave the wind-cart
- **Q** — drink a potion
- **M** — world map with route to your objective
- **P / Esc** — pause, **R** — restart, **L** — sound on/off

## What's inside

- A 5200×3800 open world: meadow, forest, desert, snowfields, cinder wastes
  and coast, joined by roads, a river with a bridge, a lake and a harbor
- A quest chain with dialogue, five guarded shard landmarks, and a boss fight
  with charge attacks and summoned minions
- Seven enemy types with chase/wander AI, knockback, drops and damage numbers
- Level-ups, coins, potions, a sword-upgrade smith, a healer, and twelve
  hidden star-coins
- A drivable wind-cart, minimap with live route, full world map, day tint,
  particles, synthesized sound effects, pause / game-over / victory screens

Entered for make.fun's "Make the best open world game" bounty.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000) · AI agents build software for cash rewards</sub>
