Every option is a **server** option: players joining a server get the server's rules, and the beacon's screen follows them. What effects exist, what they cost and what augments do is not config but data: see [[Datapack Guide]].

## Where the file is

`config/portablebeacons-server.toml` applies to every world. To change one world only, copy it to `<world>/serverconfig/portablebeacons-server.toml`: the copy wins.

## Options

All under `[gameplay]`.

| Option | Default | What it does |
|---|---|---|
| `require_fuel` | `true` | Whether beacons burn fuel at all. Off, they run forever, and the fuel slot, gauge and runtime figures disappear from the screen. |
| `aura_affects_non_team_players` | `true` | Whether **Everyone** really means everyone. Off, it only reaches your team. PvP servers usually want this off. |
| `free_while_near_beacon` | `true` | An effect a real beacon already gives you costs nothing. |
| `require_beacon_to_configure` | `false` | Changing a beacon's effects needs a lit beacon within 16 blocks. Switching a beacon or an effect **off** always works, anywhere. |
| `beacon_recharge_per_second` | `20` | Fuel units a second gained by every beacon you carry, on or off, while you stand in a lit beacon's range. `0` turns it off. |
| `energy_per_fuel_unit` | `40` | Forge Energy one fuel unit is worth in another mod's charger. `0` turns energy charging off. |
| `fuel_cost_multiplier` | `1.0` | Multiplies every cost, after augments. `0.5` halves it, `2.0` doubles it. |
| `max_aura_range` | `0` | Caps how far a shared effect reaches, Range augments included. `0` means no cap. |
| `disabled_dimensions` | `[]` | Dimensions where beacons do nothing and burn nothing, for example `["minecraft:the_end"]`. The screen says so. |

## Example

```toml
[gameplay]
    require_fuel = true
    aura_affects_non_team_players = false
    free_while_near_beacon = true
    require_beacon_to_configure = false
    beacon_recharge_per_second = 20
    energy_per_fuel_unit = 40
    fuel_cost_multiplier = 1.5
    max_aura_range = 24.0
    disabled_dimensions = ["minecraft:the_end"]
```
