## The twelve effects

| Effect | Fuel / second at level I | Highest level | Needs | Offered by |
|---|---|---|---|---|
| Speed | 1.0 | V | tier I | all four tiers, Void |
| Haste | 1.0 | V | tier I | all four tiers, Cinder |
| Jump Boost | 0.8 | V | tier I | all four tiers, Void |
| Resistance | 1.5 | IV | tier II | tiers II–IV, Cinder |
| Strength | 2.0 | V | tier III | tiers III–IV, Cinder |
| Regeneration | 3.0 | IV | tier III | tiers III–IV |
| Fire Resistance | 2.0 | I | tier III | Cinder |
| Night Vision | 1.2 | I | tier III | Void, Tidal |
| Slow Falling | 1.8 | I | tier III | Void |
| Water Breathing | 1.5 | I | tier III | Tidal |
| Conduit Power | 3.0 | I | tier III | Tidal |
| Dolphin's Grace | 2.0 | I | tier III | Tidal |

The **highest level** is the effect's own limit. The beacon has a limit too (level I, or II on a tier IV), and Amplification and Prism raise it. You get the lower of the two: Speed V needs a beacon that reaches V. The Creative Beacon is the exception: it ignores the effect's limit, so every effect goes to X.

The list is limited to the vanilla beacon's kind of effects on purpose. A datapack can add any other effect, from the game or from another mod. See [[Datapack Guide]].

## Who it reaches

Each effect has its own audience, set by the figure in its row.

| Audience | Reaches | Costs | Sharing rank |
|---|---|---|---|
| **You** | only you | ×1 | 0 |
| **Team** | players on your scoreboard team | ×1.7 | 1 |
| **Everyone** | every player in range | ×2.0 | 2 |
| **Everyone and pets** | every player, and your tamed animals | ×2.4 | 3 |

A beacon offers every audience up to its sharing rank. Tiers I and II start at 0, so they keep everything to you; III, IV and the themed beacons start at 1, your team. **Attunement** (+1 or +2) and **Vanguard** (+1) raise the rank, **Recluse** lowers it by 2. A tier IV with Attunement II reaches everyone and their pets.

A server can make **Everyone** mean only your team with [`aura_affects_non_team_players`](Configuration).

## What it costs

A beacon burns fuel units every second, for each effect that is switched on:

> **cost of the effect** × **2 per level above I** × **audience** × **range** × **augments**

- **Range** only counts when the effect is shared: ×(1 + range ÷ 64). At 16 blocks, ×1.25.
- **Augments** are listed on [[Augments]]: Efficiency lowers every cost, Communion lowers only the sharing part, and so on.
- The server can scale everything with [`fuel_cost_multiplier`](Configuration).

**Example:** Speed II, shared with your team, on a tier IV beacon (16 blocks):
1.0 × 2 × 1.7 × 1.25 = **4.25 units per second**. A diamond (3,600 units) lasts 14 minutes.

The beacon's screen does this sum for you: hover an effect for its exact cost, and the bar under its name shows its share of the total.

## Standing near a real beacon

An effect that a real beacon is already giving you costs nothing: the portable beacon skips it while you stand in range. (The server can turn this off with [`free_while_near_beacon`](Configuration).)

## How effects are applied

The beacon refreshes its effects every 2 seconds, with a 13-second duration. The icons never reach the blinking stage, and Night Vision never flickers. When the beacon stops, its effects run out within 13 seconds.
