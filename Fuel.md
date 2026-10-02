A beacon burns from its own **buffer**, which it fills from its **fuel slot**. One unit is about one second of one basic effect.

## What burns

| Item | Units | One basic effect for |
|---|---|---|
| Copper Ingot | 150 | 2 min 30 s |
| Iron Ingot | 300 | 5 min |
| Gold Ingot | 900 | 15 min |
| Emerald | 1,800 | 30 min |
| Diamond | 3,600 | 1 h |
| Netherite Ingot | 28,800 | 8 h |

Copper is read from the `c:ingots/copper` tag, so other mods' copper works too. A datapack can add any item or tag. See [[Datapack Guide]].

The screen shows **time**, not units: hover the gauge or the fuel slot to see how long it lasts at the current drain.

## Buffers

| Beacon | Buffer | One basic effect for |
|---|---|---|
| I | 1,200 | 20 min |
| II | 3,600 | 1 h |
| III and themed | 10,800 | 3 h |
| IV | 36,000 | 10 h |

Capacity multiplies the buffer by 2, 3 or 4, and Recluse by 3.

## How it refuels

- The beacon takes **one item at a time**, only when it needs it.
- It **refuses an item its buffer cannot hold whole.** A tier I beacon (1,200) never burns a netherite ingot (28,800) for a fraction of its worth: the ingot stays in the slot. This is what Capacity and the higher tiers are for.

## Running low, running dry

- **A minute before it runs dry**, the beacon warns you above the hotbar and its light turns orange. The fuel slot counts too.
- **When it runs dry**, it says so, its light turns red, and it **stays switched on**. Put fuel in its slot and it starts again by itself.

## Other ways to charge

**A real beacon recharges it.** Standing in a lit beacon's range tops up every portable beacon you carry, switched on or not: 20 units a second by default. A base with a beacon is a charging station.

**Forge Energy.** Any mod's charger can fill a beacon: 40 FE per unit by default, so an iron ingot's worth is 12,000 FE. It only takes whole units, and never gives energy back.

Both rates are in the [[Configuration]], and either can be turned off.

## No fuel at all

A server can set [`require_fuel = false`](Configuration). Beacons then run forever, and the fuel slot, the gauge and every runtime figure disappear from the screen.
