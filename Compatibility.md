## Curios

Optional. With [Curios](https://www.curseforge.com/minecraft/mc-mods/curios) installed, a beacon in the **charm** slot works exactly like one in your inventory, and wins over the ones in your bag. Nothing to configure. A modpack can move beacons to another slot with a datapack tag.

## JEI

Optional. The JEI plugin:

- lists every augment and every tier separately, with its own recipe;
- adds a **fuel** category, with what each item is worth in running time. A datapack's fuels appear in it too.

## EMI

On **1.21.1**, the same as JEI: every augment, and the fuel category. On 26.1 and 26.2 there is no EMI plugin yet, because there is no EMI to build it against.

Every recipe is also in the **vanilla recipe book**.

## Other mods' effects

Any effect can be offered, from the game or from another mod, with one [datapack](Datapack-Guide) file. Its icon comes from the game, so nothing needs a texture. The shipped list sticks to the vanilla beacon's kind of effects on purpose: an unlimited list turns a utility mod into a cheat item.

## Energy mods

Any charger that gives Forge Energy fills a beacon. See [[Fuel]].

## Versions

| Minecraft | Loader | Status |
|---|---|---|
| 1.21.1 | NeoForge | supported |
| 26.1 | NeoForge | supported |
| 26.2 | NeoForge | supported |
| 1.20.1 | | not yet |
| Fabric | | no |

All supported versions have the same content.

## Servers

The mod is needed on **both** the client and the server. Every action from the screen is checked on the server against the beacon's tier, effects, levels and sharing, so a modified client cannot give itself what its beacon does not allow.
