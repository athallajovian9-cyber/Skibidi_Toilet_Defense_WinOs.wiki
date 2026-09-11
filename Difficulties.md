# Difficulties

Pick a difficulty on the start screen. Your last choice is remembered. Harder difficulties spawn faster, spawn more, hit harder, and move quicker — but scores scale with the risk.

## Tuning tables

| Stat | Easy | Normal | Hard |
|------|-----:|-------:|-----:|
| Spawn start interval | 82 | 48 | 34 |
| Spawn min interval | 24 | 9 | 5 |
| Spawn decay / wave | 4.0 | 4.0 | 4.5 |
| Toilet speed multiplier | 0.92 | 1.00 | 1.20 |
| Toilet HP multiplier | 0.90 | 1.00 | 1.22 |
| Base toilets to spawn | 9 | 12 | 15 |
| Toilet growth / wave | 1.15 | 1.72 | 2.15 |
| Max concurrent toilets | 34 | 55 | 68 |
| Sigma gain per pop | 7 | 9 | 12 |
| Breach damage | 1 | 1 | 1 |

Lower interval = faster waves. Normal is the intended experience; Hard leans into swarm + speed pressure; Easy is a chill arena for learning the [[Alliance-Units]] roster.

## Game speed

A separate **1x / 2x** toggle applies on top of difficulty (both are remembered for next time).

## The Sigma speed constant

`TOILET_SPEED_MULT = 3` multiplies every toilet's approach speed. This is a global constant in the source — it's the single knob to crank if you ever want things slower (or even more unhinged). At its current value, toilets cross the screen in roughly four seconds at wave 1 on Normal.

## Boss multiplier note

Boss health scales with `diff.hpMult`, and the LOW GRAV modifier adds another 12% boss HP on top.