# Gameplay

The entire game is one screen: toilets spawn at the **bottom** of the arena and crawl upward toward your **breach line** (the floor/defense edge). Click or tap them to pop them. If one crosses the line, it breaches, costs a life, and spawns bonus Sigma heat.

## Core loop

1. Click/tap toilets to pop them as they march up.
2. Score points. Pops build **combo** and charge the **Sigma meter**.
3. Clear every toilet in a wave → **wave clear** → earn Skill Points.
4. Between waves spend Skill Points in the skill tree, weapon shop, and Alliance Barracks.
5. Every 5th wave a mini-boss appears. Wave 100 is the G-Man finale.
6. 3 lives. Breaches drain them. 0 lives = game over.

## Clicking & popping

- Pops deal damage based on your **PRIMARY FIRE** weapon (PLUNGER by default).
- **Crits** add a damage multiplier (see CRITICAL POP / OVERKILL skills).
- **Chain pops** spread to nearby toilets once CHAIN POP is unlocked.
- **Turret** (RIG branch) auto-targets the front line and fires on its own.
- Popping a toilet: score gain, combo up, Sigma charge, pop particles, sometimes a toast.

## Sigma meter

- Every pop charges the meter. Heavier enemies charge more:
  - Tank: **+12**, Phantom: **+8**, everything else: **+5**
  - Turret kills: **+2**, Sigma Blast pops: **+4**
- At **100**, hit **Space** (or the SIGMA BLAST button) to clear every on-screen toilet and damage the boss.
- Weakened by **COOLANT VENTS** (reduces drain pressure) and boosted by the **LEAKING PIPE** wave modifier.

## Combo

- Pops inside the combo window add to your combo count.
- Multiplier: `comboMult = min(4.0, 1 + floor(combo / 4) * 0.12)`.
- Score toasts at combo milestones: 5 (`TRIPLE SPREE`), 10 (`SIGMA RAMPAGE`), 20 (`OHIO OVERLORD`), 35 (`TITAN APOCALYPSE`), 50 (`OMEGA GIGA CHAD`), then every +15 (`UNSTOPPABLE`).
- Combo decays over time — **CLEAN RUN** modifier slows that decay.

## Lives & breaches

- Start with **3 lives**. Max lives can be raised +1 per rank of **EXTRA LIFE**.
- Every toilet that crosses your ground line = **1 breach = 1 life** (increased by breach damage from some enemies/modifiers).
- **SECOND WIND** grants shields that absorb breaches.
- **REPAIR CYCLE** restores 1 life every 5 cleared waves.

## Skill Points economy

- **Starter budget:** 2 Skill Points.
- **Wave clear:** +1. **Boss wave clear:** +2.
- Spent on:
  - [[Skill-Tree]] talents (3 branches)
  - [[Weapons]] upgrades and sub-weapon unlocks
  - [[Alliance-Units]] recruits (each hire rank = one deployed defender)

## Wave modifiers

Modifiers cycle on a 6-wave schedule (`wave % 6`):

| Index | Modifier | Effect |
|------:|----------|--------|
| 0 | **BLOOD RUSH** | Enemies accelerate as the wave progresses. |
| 1 | **LOW GRAV** | Tank and splitter enemies are tougher (+18% HP). |
| 2 | **LEAKING PIPE** | Breaches generate more Sigma heat. |
| 3 | **BLACKOUT** | Phantom enemies appear more often. |
| 4 | **OVERCLOCKED** | Spawn windows are shorter. |
| 5 | **CLEAN RUN** | Combo decay is reduced this wave. |

## Persistence

The game remembers your last difficulty, game speed (1x/2x), sound/volume toggles, and screen-shake preference via `localStorage`. Reload and pick right back up where you left the settings.

## Notes

- Enemies spawn based on difficulty tables. See [[Difficulties]] for the tuning math.
- Hired [[Alliance-Units]] and [[Titans]] hold the line so you only click what slips past.