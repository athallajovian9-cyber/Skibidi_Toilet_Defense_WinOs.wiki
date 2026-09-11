# Alliance Units

The **Alliance Barracks** (press `H`) is where you spend Skill Points to hire defenders. Each hire rank = **one active copy** patrolling the arena, capped by that unit's max. Hired units run on shared AI roles, so every character behaves by role (rusher, rapid, sniper, pulse, beam, heavy, artillery...).

**Total roster: 24 hireable defenders.** Your hired force auto-syncs to the field — hire more, they walk out; sell ranks and they walk away.

## Field Infantry — core

| Unit | Cost | Max | Role |
|------|:----:|:---:|------|
| **SIMP CAMERAMAN** | 1 | 4 | Runs across the floor with dual plungers; rapid melee whacks. |
| **LASER CAMERAMAN** | 2 | 4 | Positions along the battlefield for high-velocity sniper shots. |
| **LARGE CAMERAMAN** | 2 | 3 | Frontline bruiser; bone-shattering punches fling toilets back. |
| **SPEAKERMAN** | 3 | 3 | Dances to the beat; sonic shockwaves stun and knock back swarms. |
| **TV MAN** | 3 | 2 | Glides through purple smoke; CRT hypno rays freeze toilets. |

## Titan Heavies — core

| Unit | Cost | Max | Notes |
|------|:----:|:---:|-------|
| **TITAN CAMERAMAN** | 5 | 1 | The colossus — blue thrusters, plasma artillery, Rocket Hammer Slams. |
| **TITAN SPEAKERMAN** | 5 | 1 | Twin red plasma bolt volleys, hover-stride. |
| **TITAN TV MAN** | 6 | 1 | Cinema Man — quad shoulder monitors, disintegrating purple death rays. |

Full profiles: [[Titans]].

## Field Infantry — expanded roster

| Unit | Cost | Max | Role | Behavior |
|------|:----:|:---:|------|----------|
| **PLUNGERMAN** | 1 | 4 | rusher | Dual-plunger melee gremlin that chases and whacks. |
| **HALFPIPE CAMERAMAN** | 2 | 3 | rusher | Half-pipe skating; rams toilets for chip damage + shove. |
| **ELITE CAMERAMAN** | 2 | 3 | rapid | Twin-pistol sustained mid-line DPS. |
| **BLACK CAMERAMAN** | 3 | 3 | sniper | Stealth marksman — slow, deliberate, hits way above its price. |
| **FANSPEAKERMAN** | 3 | 3 | heavy | Massive bruiser that batters toilets straight across the arena. |

## Support Ops — expanded roster

| Unit | Cost | Max | Role | Behavior |
|------|:----:|:---:|------|----------|
| **STRIDER SPEAKERMAN** | 3 | 3 | pulse | Skates at full speed blasting sonic knockback waves. |
| **TV GIRL** | 3 | 3 | hypnoPulse | Hypnotic static locks toilets in place and saps their health. |
| **GHOST PLUMBER** | 3 | 3 | teleRusher | Vapor-wraps behind toilets and clobbers them cold. |
| **DJ SPEAKERMAN** | 4 | 2 | pulse | Full-on bass earthquakes — huge AoE damage, heavy stun. |
| **SCIENTIST CAMERAMAN** | 4 | 2 | zap | Lab zappers arc through whole clusters at once. |
| **ANGLESMAN** | 4 | 2 | beam | Piercing resonance beam scanning the whole front line. |

## Legendary Elite

| Unit | Cost | Max | Role | Behavior |
|------|:----:|:---:|------|----------|
| **ASTRONAUT CAMERAMAN** | 5 | 1 | artillery | Orbital support — lobs explosive rocket pods into the densest part of the swarm. |
| **OVERSEER MONITOR** | 5 | 1 | beam | Quad-screen surveillance beam sweeps the **entire** front line. |
| **TITAN PLUNGERMAN** | 6 | 1 | heavy | THE ODOR SLAYER — colossal sweeping slam demolishes whole lines. |
| **CLOCKMAN TITAN** | 6 | 1 | timefield | Colossal clockwork — every tick slows and drains every toilet on the map. |
| **G-TOILET PROTOTYPE** | 6 | 1 | artillery | Captured siege toilet lobbing molten plasma at everything that moves. |

Full profiles: [[Titans]] (Legendary Elite section).

## Deployment model

- Units are data-driven (`ALLY_STATS`) — every entry carries cost, max, role, speed, cooldown, damage, and knockback/stun/radius values.
- Titans patrol near the top of the screen (closer to the threat); infantry walk the floor.
- Hiring is **global** — each rank adds a copy; you can stack up to `max` copies of a unit.