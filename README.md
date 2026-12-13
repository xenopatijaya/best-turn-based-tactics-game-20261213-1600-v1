# best-turn-based-tactics-game-20261213-1600-v1

[![make.fun · best-turn-based-tactics-game-20261213-1600](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/xenopatijaya/best-turn-based-tactics-game-20261213-1600-v1/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/xenopatijaya/best-turn-based-tactics-game-20261213-1600-v1/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)

## ⚑ Bannerfall

A turn-based tactics game about a golden banner. Your hero carries it:
allies inside the gold **Banner Aura** ring get +2 ATK, +1 DEF, and may
move again after attacking. Glowing **Shrines** widen the aura and pay
**Valor** for hero abilities — Rain of Arrows, War Horn, Banner Charge.
The enemy hunts your shrines and your hero, so every map is a fight over
the light, not just a body count.

- **Exact combat** — the forecast is the result. No hidden dice.
  Counterattacks, flanking (+25%), weapon triangle, cavalry charges,
  terrain defence, zone of control.
- **7 unit classes** — Banner Hero, Spearman, Archer, Cavalry, Mage,
  Healer, Skyrider — each with a clear counter and role.
- **6-map campaign** with varied objectives (rout, hold every shrine,
  survive 8 rounds, escort the hero, duel the Warlord), stars, and
  unlockable banner colours.
- **Skirmish** on 4 fields × 3 difficulties, plus a **daily map**.
- Competent AI that focus-fires, seizes shrines, uses terrain, retreats
  its healer, and won't suicide into a lethal counter.
- Procedural chibi sprites, animated movement and strikes, floating
  damage, WebAudio-synthesised sound, save/continue, mouse + touch +
  full keyboard control. One HTML file, zero dependencies.

## Play

```sh
node serve.ts        # then open http://localhost:8080
```

Or open `game/index.html` directly in a desktop browser — it plays
offline with no network request.

## Hand in

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` copies `game/` and `screenshots/` to the output directory and
writes `dossier.json` with the vendored make.fun library
(`vendor/makefun-game.ts`).

## Screenshots

Staged with `?shot=cover|battle|forecast|victory&seed=7` (see
`shots.json`): title over a live shrine battle, movement ranges, the
exact forecast panel, and victory.
