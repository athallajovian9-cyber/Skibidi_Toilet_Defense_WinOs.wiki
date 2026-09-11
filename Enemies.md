# Enemies

Every enemy is a Skibidi Toilet variant. They spawn at the bottom of the arena and rise toward your breach line. New variants unlock as waves progress, and each has its own speed, HP, and gimmick.

## Tiny toilet (base)

- **Unlocked:** wave 1
- Standard brown crust toilet. The bread-and-butter opponent.

## Variant roster

| Variant | Unlock wave | Speed | HP | Gimmick |
|---------|------------:|------:|----:|---------|
| **RUNNER** | 5 | High (1.05 base) | 1 | Very fast, +0.052 speed/wave scaling; low radius. |
| **TANK** | 7 | Very slow (0.31) | 4 + wave/10 (cap 16) | Massive health, always armored, +0.040 speed/wave. |
| **GLITCH** | 10 | Fast (0.95) | 1 | Technicolor hue (cyan family), warps/crackles; 9% chance at launch. |
| **COPTER** | 14 | (0.82) | 1 | Helicopter rotor; purple hue family; +rotor animation. |
| **SPLITTER** | 14 | Slow (0.58) | 2 + wave/26 | Splits into more toilets on death. |
| **NITRO** | 18 | (0.78) | 1 | Velocity-boosted (nitroActive), red hue family. |
| **HEALER** | 22 | (0.43) | 3 + wave/24 | Green hue family; heals nearby units over time. |
| **PHANTOM** | 30 | (0.92) | 2 + wave/20 | Purple hue family; phasing animation, stronger Sigma charge (+8). |

## Shared traits

- **Armored:** tanks always; other types from wave 8+ with up to 44% chance (phantoms never). Armored toilets take reduced/armored treatment.
- **Elite:** from wave 18+ with up to 16% chance (runners excluded). **+55% HP** and **+75% score** on death. Rendered with a nastier look.
- **HP scaling:** `round(hpBase × difficulty.hpMult × (1 + wave × 0.02))`. LOW GRAV adds +18% for tanks/splitters.
- **Speed scaling:** `(base + waveScale × perType + random variance) × diff.speedMult × (1 − speedReduction) × 3`. Player SLUG FIELD slows them globally.

## Difficulty interaction

Enemies get tougher via the [[Difficulties]] tables — harder modes multiply speed and HP and raise max concurrent count. Rush builds appear in the [[Gameplay]] wave-modifier cycle (BLOOD RUSH accelerates as the wave goes on; LOW GRAV bulks up tanks & splitters).