# Skills

A skill line looks like this:

```
mechanic{param=value;param=value} @targeter{param=value} ?condition{...}
```

Only the mechanic name is required. The default targeter is `@self`.

## Where skills live

**Skill files** (`skills/**/*.yml`) hold named skills. A file may contain several:

```yaml
my_skill:
  Conditions:
    - onground{} true
  Skills:
    - sound{s=entity.pig.ambient;p=1.5;v=1} @self
    - delay 20
    - potion{type=SLOW;duration=40;level=5} @self
```

**A mob's or item's `Skills:` list** runs skills or mechanics on a trigger:

```yaml
Skills:
  - skill{s=my_skill} ~onInteract
  - sound{s=entity.pig.hurt} @self ~onDamaged
```

`Conditions`/`Condition`, `TargetConditions`/`TargetCondition` and `Skills`/`Skill` are all
accepted.

## Triggers

Written as `~onTrigger` at the end of a mob or item line.

| Trigger | Fires when |
|---|---|
| `~onSpawn` | The mob is spawned |
| `~onLoad` | The mob's chunk is loaded again (restart, chunk reload). The model is reattached |
| `~onInteract` | A player right-clicks the mob. `@trigger` is the player |
| `~onDamaged` | The mob is hit. `@trigger` is the attacker |
| `~onAttack` | The mob hits something. `@trigger` is the victim |
| `~onDeath` | The mob dies (the body still exists, so sounds and effects work) |
| `~onTimer:<ticks>` | Repeatedly, default every 20 ticks |
| `~onUse` | Items only: right-click with the item in the main hand |

## Mechanics

| Mechanic | Parameters | What it does |
|---|---|---|
| `skill` | `s` (also `skill`, `skills`) | Run another skill |
| `randomskill` | `s` (also `skills`): comma separated list | Run one random skill of the list |
| `sudoskill` | `s` | Run a skill with the **target** as caster |
| `sound` | `s` sound key, `p` pitch, `v` volume | Play a sound at the target |
| `model` | `mid` | Attach a BetterModel model |
| `modelengine` | `mid` | Attach a ModelEngine model |
| `state` | `state` | Play a BetterModel animation once |
| `mountmodel` | `seat` (default `mount`) | Seat the target on a model's seat, BetterModel handles steering |
| `potion` | `type`, `duration` (ticks), `level` | Apply an effect |
| `look` | - | Turn the caster toward the target |
| `summon` | `type` (also `t`, `mob`) | Spawn another registered mob at the target |
| `remove` | - | Remove the target |
| `command` | `c`: command | Run a console command. `<caster.name>` and `<target.name>` are replaced |
| `takeitem` | `i` item ID, `a` amount | Take items from the target player |
| `breakblock` | `usetool` | Break the target block |
| `setblock` | `m` material | Replace the block at the target |
| `damage` | `amount` | Damage the target with the caster as attacker. Does not fire `~onAttack` again |
| `throw` | `velocity`, `velocityY` | Fling the target away from the caster (`velocity` is divided by 10, `velocityY` is blocks per tick) |
| `lunge` | `velocity`, `velocityY` | The caster dashes toward the target |
| `gcd` | `ticks` | Start the global cooldown checked by the `offgcd` condition |
| `spin` | `duration` ticks, `velocity` degrees per tick | Spin the target |
| `effect:particles` (`e:p`) | `p`, `amount`, `hS`, `vS`, `speed` | Spawn particles |
| `effect:particlering` | `particle`, `radius`, `points`, `amount`, `hS`, `vS` | Ring of particles |
| `cancelevent` | - | Cancel the event that triggered the skill. For `~onAttack`/`~onDamaged` that is the damage event, so the vanilla hit is suppressed |
| `cancelskill` | - | Stop the rest of the skill |

Every mechanic also accepts:

- `delay=<ticks>`: run this one line later, without holding up the lines after it.
- `cd=<seconds>`: per-caster cooldown for this line, fractions are fine.

A line of its own, `delay 20`, pauses the rest of the skill for 20 ticks.

## Targeters

| Targeter | Target |
|---|---|
| `@self` | The caster (default) |
| `@trigger`, `@target` | The entity that caused the trigger (falls back to the caster) |
| `@Forward{f=1.5;uel=true;yoffset=-1;rotate=-22}` | A point in front of the caster. `f` distance, `uel` start at eye height, `yoffset` vertical shift, `rotate` degrees sideways (positive = right) |
| `@SelfLocation{x=0;y=-1;z=0}` | The caster's position, optionally shifted |
| `@ObstructingBlock` | The block the caster is looking at (up to 2.5 blocks) |
| `@PIR{r=2}` | The nearest player within `r` blocks. If nobody is there, the line is skipped |

## Conditions

| Condition | True when |
|---|---|
| `offgcd` | The global cooldown set with `gcd` has run out |
| `onground` | The caster stands on the ground |
| `onblock{b=GRASS_BLOCK}` | The block under the caster is one of these |
| `blocktype{type=OAK_LOG,SPRUCE_LOG}` | The obstructing block is one of these (used in `TargetConditions`) |

Write `onground{} true` or `onground{} false` to require a value. Any mechanic line can end
with `?condition{...}`, or `?!condition{...}` to negate it.

Conditions BetterMob doesn't know (variables, factions, ...) are logged and treated as
**true**, so the line still runs.

## Not supported

Variables, factions, several MythicMobs mechanics (`stun`, `freeze`, auras, projectiles,
totems, ...) and inline skills (`s=[ - mechanic ... ]`). They produce a warning like
`Skill-Mechanic 'stun' wird nicht unterstuetzt` and are skipped.
