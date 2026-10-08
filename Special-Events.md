Special events are extra effects that run alongside a drop, such as explosions, lightning, weather changes, tree growth and sheep shearing. They are added with the **`event:`** parameter (alias: **`events:`**) and work with any trigger.

# Syntax
```
event: NAME@OPTION@OPTION
```
- Options can be separated with `@` or `/` and can be written in any order.
- Multiple events are written as a list: **`events: [LIGHTNING@HARMLESS, STORM@ON]`**
- Invalid options are ignored with a warning in console.

Like every other action, the event only runs when the drop runs, so it respects **`chance:`**, **`delay:`** and every condition on the drop.

# Events

<!--StartFragment-->
| Event              | Options                                | Usage                                                                                                                                                                                                                                                                                                     |
|--------------------|----------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **`EXPLOSION`**    | `<power>`, `FIRE`, `NOBREAK`, `PLAYER` | Creates an explosion. Power defaults to `4` (TNT). `FIRE` sets fire to blocks, `NOBREAK` stops blocks from being destroyed, `PLAYER` explodes at the player/tool instead of the drop location (for projectiles: at whoever or whatever fired it, including dispensers).                                   |
| **`LIGHTNING`**    | `HARMLESS`, `PLAYER`                   | Strikes lightning. `HARMLESS` shows the effect only (no damage or fire). `PLAYER` strikes the player/tool instead of the drop location (for projectiles: at whoever or whatever fired it, including dispensers).                                                                                          |
| **`STORM`**        | `ON`, `OFF`, `<ticks>`                 | Starts or stops rain in the world. With a number, rain lasts that many ticks (default `2400` = 2 minutes). `ON` starts rain without changing how long it lasts. Doesn't run in Nether biomes.                                                                                                             |
| **`THUNDERSTORM`** | `ON`, `OFF`, `<ticks>`                 | Same as `STORM`, but for thunder. Maximum `32767` ticks.                                                                                                                                                                                                                                                  |
| **`TREE`**         | `<TreeType>`                           | Grows a tree at the drop location. If that location is a solid block (Ex: the block you clicked), the tree grows **on top** of it. Defaults to `TREE` (oak). Needs a valid spot to grow (dirt or grass below, enough room).                                                                               |
| **`FORCETREE`**    | `<TreeType>`                           | Same as `TREE` (including growing on top of a clicked block), but temporarily turns the block underneath into dirt so the tree always has something to grow on. The original block is put back afterwards. Blocks with inventories or special data (chests, spawners, signs, heads, etc.) are left alone. |
| **`SHEAR`**        | —                                      | Shears the target sheep.                                                                                                                                                                                                                                                                                  |
| **`UNSHEAR`**      | —                                      | Regrows the target sheep's wool.                                                                                                                                                                                                                                                                          |
| **`SHEARTOGGLE`**  | —                                      | Shears the sheep if it has wool, regrows the wool if it's sheared.                                                                                                                                                                                                                                        |
| **`DYE`**          | `<DyeColor>`                           | Dyes the target sheep. Without a color, a random color is picked.                                                                                                                                                                                                                                         |
<!--EndFragment-->

> Valid tree types can be found in Spigot's [TreeType](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/TreeType.html) list (Ex: `BIRCH`, `REDWOOD`, `JUNGLE`, `DARK_OAK`, `CHERRY`, `MANGROVE`). Valid colors are in **`known_lists/DyeColor.txt`**.

> If a tree can't grow there (not enough room above, or unsuitable ground for `TREE`), nothing happens. With **`verbosity: high`** the console says why.

> Events happen at the **event location** (the target block or mob). **`loc-offset`** and **`loc-randomise`** only move **drops**, not events.

> `SHEAR`, `UNSHEAR`, `SHEARTOGGLE` and `DYE` only work when the target is a **`SHEEP`**. On any other target they are removed when the config loads.

> Explosions are capped at power 100 unless **`override_explosion_cap`** is set to `true` in the [Global Configuration](https://github.com/CoolLord22/OtherDrops1.13/wiki/Global-Configuration).

# Examples

## Explosive creepers
Creepers have a 10% chance of exploding again when they die, without breaking any blocks.
```yaml
    CREEPER:
        - drop: DEFAULT
          tool: ANY
          chance: 10
          event: EXPLOSION@3@NOBREAK
          message: "&cThe creeper had one last surprise..."
```

## Rain dance
Right-clicking a cauldron with a water bucket starts a 5 minute rainstorm.
```yaml
    CAULDRON:
        - trigger: RIGHT_CLICK
          tool: WATER_BUCKET
          event: STORM@6000
          cooldown: raindance@300
          message.world: "&b%p has summoned the rain!"
```

## Smite the undead
Hitting a zombie with a golden sword calls down harmless lightning on it, while the sword still does its normal damage.
```yaml
    ZOMBIE:
        - trigger: HIT
          tool: GOLDEN_SWORD
          event: LIGHTNING@HARMLESS
          chance: 25
```

## Magic wand
Left-clicking any block with a stick grows a jungle tree on top of it. The cooldown stops one long click from growing several trees.
```yaml
    ANY_BLOCK:
        - trigger: HIT
          tool: STICK
          event: TREE@SMALL_JUNGLE
          cooldown: magic_wand@1
```

## Replanting lumberjack
Breaking an oak log with a golden axe has a 5% chance of growing a new oak tree in its place. This works best on the bottom log of a tree, since a tree needs dirt or grass underneath to grow (use `FORCETREE` to skip that requirement).
```yaml
    OAK_LOG:
        - tool: GOLDEN_AXE
          drop: DEFAULT
          chance: 5
          event: TREE
          message: "&aThe forest thanks you!"
```

## Rainbow sheep
Right-clicking a sheep with a stick dyes it a random color. Sneaking while right-clicking toggles its wool instead.
```yaml
    SHEEP:
        - trigger: RIGHT_CLICK
          tool: STICK
          player.sneaking: false
          event: DYE
        - trigger: RIGHT_CLICK
          tool: STICK
          player.sneaking: true
          event: SHEARTOGGLE
```