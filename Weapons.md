# Weapons

Weapons live in the [[Gameplay|Skill Shop]] (`S`). Two categories: **PRIMARY FIRE** (your direct pop damage) and **SUPPORT GRID** (sub-weapons that fire on their own). Every weapon maxes at **level 3** and each level costs Skill Points (listed as `[L1, L2, L3]`).

## Primary Fire

| Weapon | Level costs | Max | Effect |
|--------|:----------:|:---:|--------|
| **PLUNGER** | [1, 1, 2] | 3 | The classic. Every pop hits +1 harder and pops wider (+4px radius) per level. Default at level 1. |
| **AUTO GUN** | [2, 2, 3] | 3 | Auto-targets the lead threat. Damage and cadence scale with level. |
| **LASER** | [2, 2, 3] | 3 | Piercing beam every few seconds: heavy hit on the lead + light splash. |
| **MINIGUN** | [3, 3, 4] | 3 | Rapid-fire bullet stream toward the front line. Shreds swarms. |
| **RPG ROCKET** | [3, 3, 4] | 3 | Lobbed rocket explodes on contact for big splash damage. |

## Support Grid

Support weapons fire on their own and layer crowd control on top of your clicking.

| Weapon | Level costs | Max | Effect |
|--------|:----------:|:---:|--------|
| **TESLA COIL** | [3, 3, 4] | 3 | Chain lightning zaps up to 4 nearby targets per pulse. |
| **FLAMETHROWER** | [2, 2, 3] | 3 | Cone of fire sets toilets ablaze — damage over time. |
| **CRYO CANNON** | [2, 2, 3] | 3 | Freezing blast slows a whole cluster to a crawl. |
| **SONIC BOOMBOX** | [3, 3, 4] | 3 | Pulses a shockwave that damages and stuns everything nearby. |
| **DRONE SWARM** | [3, 3, 4] | 3 | Deploys hovering drones that pepper targets automatically. |

## Payment & interactions

- Weapon ranks are stored in `weaponRanks`; the PLUNGER starts at level 1.
- Costs stack with [[Skill-Tree]] purchases and [[Alliance-Units]] hiring — Skill Points go fast, so plan a build.
- Auto weapons (Gun, Laser, Minigun, Tesla, Flamethrower, Cryo, Sonic, Drones) and the RIG-branch **AUTO TURRET** do the aiming for you between clicks.