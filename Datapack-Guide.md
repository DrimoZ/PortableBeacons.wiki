Everything a beacon offers is data: four registries, read from any datapack.

```
data/<your_namespace>/portablebeacons/
  effect/    which effects exist, their cost and limits
  augment/   augment types and what they do
  tier/      the beacons' base stats
  fuel/      what burns, and how much it is worth
```

A file with the same path as a shipped one replaces it: `data/portablebeacons/portablebeacons/effect/speed.json` changes Speed. A new name adds a new entry.

A mistake in a file is reported in the game log when the world loads, and can stop it loading: check the log first if something does not appear.

## Effects

```json
// data/mypack/portablebeacons/effect/luck.json
{
  "effect": "minecraft:luck",
  "cost": 1.5,
  "max_amplifier": 1,
  "min_tier": 2,
  "pools": [ "standard" ]
}
```

| Field | Default | |
|---|---|---|
| `effect` | *required* | Any effect id: vanilla or another mod's. |
| `cost` | `1.0` | Fuel units per second at level I, kept to yourself. |
| `max_amplifier` | `0` | The effect's highest level, minus one: `0` is level I, `9` is level X. |
| `min_tier` | `1` | The lowest beacon tier (1 to 4) that may use it. Below, it shows with a padlock. |
| `amplifier_cost_multiplier` | `2.0` | How much each level above I multiplies the cost. |
| `pools` | `[]` | Named groups the effect belongs to. Tiers can accept a whole pool at once. |

The four standard tiers accept the `standard` pool, so the example above appears on all four with no tier file touched. The name comes from the game; the icon too.

## Tiers

Each beacon item points to one tier file: `tier_1` to `tier_4`, `nether` (Cinder), `end` (Void), `tidal`, `creative`. A datapack can retune all of them. A new beacon *item* needs an addon mod; a new tier file alone has nothing to point at it.

```json
// data/portablebeacons/portablebeacons/tier/tier_2.json
{
  "level": 2,
  "effect_slots": 1,
  "augment_slots": 1,
  "base_range": 8.0,
  "fuel_capacity": 3600,
  "max_amplifier": 0,
  "aura_rank": 0,
  "effect_pool": [ "#standard" ]
}
```

| Field | Default | |
|---|---|---|
| `level` | *required* | 1 to 4. Compared with an effect's `min_tier`. |
| `effect_slots` | *required* | 0 to 8. |
| `augment_slots` | *required* | 0 to 8. Past four, the Augments tab grows a second row. |
| `base_range` | *required* | Blocks, before Range augments. |
| `fuel_capacity` | *required* | Buffer size in fuel units. |
| `max_amplifier` | `0` | The beacon's highest level, minus one (0 to 9). |
| `aura_rank` | `0` | Sharing rank: `0` you, `1` team, `2` everyone, `3` everyone and pets. |
| `effect_pool` | `[]` | Effect ids, and pools as `"#pool"`. Empty means every effect. |
| `fuel_multiplier` | `1.0` | Scales every cost on this beacon. `0` burns nothing (the Creative Beacon). |
| `ignore_effect_caps` | `false` | `true` lets `max_amplifier` override each effect's own `max_amplifier` (the Creative Beacon). Since 2.2.0. |

## Augments

```json
// data/mypack/portablebeacons/augment/sprinter.json
{
  "max_tier": 1,
  "color": 5636095,
  "glyph": "bolt",
  "operations": [
    { "type": "add_effect_amplifier", "effect": "portablebeacons:speed", "values": [1] },
    { "type": "mul_effect_cost", "effect": "portablebeacons:speed", "values": [0.6] }
  ]
}
```

| Field | Default | |
|---|---|---|
| `max_tier` | `3` | 1 to 3. |
| `color` | white | The colour of the augment's screen, as a decimal RGB number. |
| `glyph` | none | The icon on the screen. One of the built-in augments' names (`range`, `focus`, `prism`…) or `star`, `bolt`, `heart`, `gem`, `shield`, `leaf`. Without it, the screen is blank. |
| `operations` | *required* | What it does. Each has a `type`, and `values`: one per tier, the last one repeated if there are fewer. |

| Operation | Value |
|---|---|
| `add_range` | blocks added |
| `add_effect_slot` | slots added |
| `add_amplifier` | levels added to the beacon's highest level |
| `mul_fuel` | multiplies every cost |
| `mul_capacity` | multiplies the buffer |
| `unlock_aura` | sharing ranks added (negative takes them away) |
| `hide_effects` | `1` hides particles, `2` the icons too |
| `mul_aura_cost` | multiplies the extra cost of sharing only |
| `free_effect_slot` | how many of the most expensive effects run free |
| `mul_cost_moving` | multiplies costs while the carrier moves |
| `mul_cost_still` | multiplies costs while the carrier stands still |
| `add_effect_amplifier` | levels added for one effect, named by `"effect"` |
| `mul_effect_cost` | multiplies one effect's cost, named by `"effect"` |

Every augment is in the creative tab, one per tier. Give one with a recipe of your own, or with:

```
/give @s portablebeacons:augment[portablebeacons:augment={type:"mypack:sprinter",tier:1}]
```

Its name comes from the translation key `augment.mypack.sprinter` (with `%s` for the tier), in a resource pack.

## Fuels

```json
// data/mypack/portablebeacons/fuel/coal_block.json
{ "item": "minecraft:coal_block", "units": 600 }
```

| Field | |
|---|---|
| `item` or `tag` | Exactly one of the two: an item id, or an item tag such as `c:ingots/copper`. |
| `units` | What one item is worth. A named item wins over a tag that also contains it. |

## Limits

Effect levels up to X, 8 effect slots and 8 augment slots per beacon, three tiers per augment.
