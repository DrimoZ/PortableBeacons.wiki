# Packs and Tiers

Seven pack items. Four numbered ones form the upgrade ladder; three themed ones branch off it.

## The numbered ladder

| Pack | Effects at once | Max level | Aura range | Augment slots | Fuel buffer |
|---|---|---|---|---|---|
| Portable Beacon I | 1 | I | self only | 0 | 1 200 |
| Portable Beacon II | 1 | I | 8 blocks | 1 | 3 600 |
| Portable Beacon III | 2 | I | 12 blocks | 2 | 10 800 |
| Portable Beacon IV | 2 | **II** on one effect | 16 blocks | 3 | 36 000 |

Fuel buffers are in units; one unit is about one second of one basic effect, so tier I holds twenty
minutes and tier IV holds ten hours.

Each recipe consumes the previous pack, so upgrading never wastes what you already built.

**Why the ranges are small.** The vanilla beacon reaches 20 to 50 blocks. A beacon that follows you
everywhere is worth far more than a fixed one at the same reach, so the packs top out at 16 — and
the block stays the better choice for a base.

## The themed packs

All three branch off **Portable Beacon II**, and all three sit at tier III's power level with two effect
slots, two augment slots and a 10 800 buffer. What differs is the pool they draw from, and each pool
is made of effects the vanilla beacon never offered.

| Pack | Pool | Its edge |
|---|---|---|
| **Cinder Beacon** | Fire Resistance, Strength, Haste, Resistance | The only pack below tier IV that reaches **level II** |
| **Void Beacon** | Slow Falling, Speed, Jump Boost, Night Vision | Longest reach of any tier III, **14 blocks** |
| **Tidal Beacon** | Water Breathing, Conduit Power, Dolphin's Grace, Night Vision | The only aquatic pool |

Cinder trades a little range (10 blocks) for that level II. Carrying a themed pack instead of a tier
IV is a trade, not a downgrade: you give up a slot's worth of general power for effects no other
pack can project at all.

They needed no new mechanics. A tier entry declares which effects it accepts, so a specialist pack
is a data file plus an item — and [a datapack can add more the same way](Datapack-Guide).

## Only one pack works at a time

Carrying several packs does not stack them. The first active pack in your inventory is the one that
runs, hotbar first; the rest sit inert.

Letting them stack would make the whole ladder pointless — four tier I packs would beat one tier IV.

If [Curios](Compatibility) is installed, a pack worn in the charm slot counts too, but a pack in
your inventory still wins.
