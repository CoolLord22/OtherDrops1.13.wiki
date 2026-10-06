This page covers mobs: how to name them, mob groups, and mob data (baby or adult, colors, variants, equipment, health and names). Mobs can be **targets** (killed, hit, clicked…), **tools** (the mob that caused something) and **drops** (spawned).

On this page: [Mob names](#mob-names) · [Mob groups](#mob-groups) · [Mob data](#mob-data) · [Equipment, health & names](#equipment-health--names) · [Spawning mobs](#spawning-mobs)

# Mob names
Use Minecraft's entity names, in any case. Spaces, **`-`** and **`_`** are ignored, so **`ZOMBIE_VILLAGER`**, **`zombie villager`** and **`ZombieVillager`** are all the same. The full list for your server is in **`known_lists/EntityType.txt`**, or in Spigot's [EntityType list](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html).

```yaml
    ZOMBIE:
        - drop: [DEFAULT, EMERALD]
          chance: 2%
```

> **Mobs that share a name with an item** (**`CHICKEN`**, **`COD`**, **`SALMON`**, **`PUFFERFISH`**, **`TROPICAL_FISH`**): on their own these names mean the **item**. Add **`CREATURE_`** to mean the mob: **`CREATURE_CHICKEN`**. Any mob can be written with **`CREATURE_`** in front.

```yaml
    CREATURE_CHICKEN:            # the mob
        - drop: [DEFAULT, FEATHER]
    PLAYER:
        - trigger: CONSUME_ITEM
          tool: COOKED_CHICKEN   # the item
          message: "&7Tasty."
```

# Mob groups
Groups match several mobs at once. As a **target** or **tool**, a group matches any of its mobs. As a **drop**, a group spawns **one** random mob from it; put **`^`** in front (Ex: **`^CREATURE_BOSS`**) to spawn **all** of them.

| Group                                      | Mobs                                                                                                                   |
|--------------------------------------------|------------------------------------------------------------------------------------------------------------------------|
| **`CREATURE_HOSTILE`**                     | Hostile mobs: zombies, skeletons, creepers, illagers, the Warden, bosses, etc. (spiders are in **`CREATURE_NEUTRAL`**) |
| **`CREATURE_NEUTRAL`**                     | Mobs that only attack when provoked: wolves, bees, endermen, iron golems, piglins, spiders, polar bears, etc.          |
| **`CREATURE_FRIENDLY`**                    | Passive mobs: farm animals, horses, villagers, fish, etc.                                                              |
| **`CREATURE_ANIMAL`**                      | Animals (including neutral animals like wolves, bees and pandas)                                                       |
| **`CREATURE_UNDEAD`**                      | Zombies, skeletons and their variants, drowned, phantoms, zoglins, zombified piglins                                   |
| **`CREATURE_BUG`**                         | Bees, spiders, cave spiders, silverfish, endermites                                                                    |
| **`CREATURE_WATER`**                       | Fish, squid, dolphins, axolotls, turtles, guardians, etc.                                                              |
| **`CREATURE_BOSS`**                        | Ender Dragon, Wither, Elder Guardian, Ravager                                                                          |
| **`CREATURE_NETHER`**                      | Mobs found in the Nether                                                                                               |
| **`CREATURE_END`**                         | Ender Dragon, endermen, endermites, shulkers                                                                           |
| **`CREATURE_ANY`** (or **`ANY_CREATURE`**) | Every mob                                                                                                              |

Every Minecraft entity tag is also a group, named **`CREATURE_TAG_`** + the tag name (Ex: **`CREATURE_TAG_SKELETONS`**, **`CREATURE_TAG_RAIDERS`**). They're listed in **`known_lists/Tags.txt`**.

<details>
<summary>Exact members of each group</summary>

| Group               | Mobs                                                                                                                                                                                                                                                                                                                                              |
|---------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `CREATURE_HOSTILE`  | BLAZE, BOGGED, BREEZE, CREAKING, CREEPER, ELDER_GUARDIAN, ENDER_DRAGON, ENDERMITE, EVOKER, GHAST, GIANT, GUARDIAN, HOGLIN, HUSK, ILLUSIONER, MAGMA_CUBE, PARCHED, PHANTOM, PIGLIN_BRUTE, PILLAGER, RAVAGER, SHULKER, SILVERFISH, SKELETON, SLIME, STRAY, VEX, VINDICATOR, WARDEN, WITCH, WITHER, WITHER_SKELETON, ZOGLIN, ZOMBIE, ZOMBIE_VILLAGER |
| `CREATURE_NEUTRAL`  | BEE, CAVE_SPIDER, DOLPHIN, DROWNED, ENDERMAN, FOX, GOAT, IRON_GOLEM, LLAMA, NAUTILUS, PANDA, PIGLIN, POLAR_BEAR, PUFFERFISH, SPIDER, TRADER_LLAMA, WOLF, ZOMBIFIED_PIGLIN                                                                                                                                                                         |
| `CREATURE_FRIENDLY` | ALLAY, ARMADILLO, AXOLOTL, BAT, CAMEL, CAT, CHICKEN, COD, COPPER_GOLEM, COW, DONKEY, FROG, GLOW_SQUID, HAPPY_GHAST, HORSE, MOOSHROOM, MULE, OCELOT, PARROT, PIG, RABBIT, SALMON, SHEEP, SKELETON_HORSE, SNIFFER, SNOW_GOLEM, SQUID, STRIDER, TADPOLE, TROPICAL_FISH, TURTLE, VILLAGER, WANDERING_TRADER, ZOMBIE_HORSE                             |
| `CREATURE_ANIMAL`   | ARMADILLO, AXOLOTL, BAT, BEE, CAMEL, CAT, CHICKEN, COD, COW, DOLPHIN, DONKEY, FOX, FROG, GOAT, GLOW_SQUID, HORSE, LLAMA, MULE, MOOSHROOM, OCELOT, PANDA, PARROT, PIG, POLAR_BEAR, PUFFERFISH, RABBIT, SALMON, SHEEP, SNIFFER, SQUID, TADPOLE, TROPICAL_FISH, TURTLE, WOLF                                                                         |
| `CREATURE_UNDEAD`   | BOGGED, DROWNED, GIANT, HUSK, PARCHED, PHANTOM, SKELETON, STRAY, WITHER_SKELETON, ZOGLIN, ZOMBIE, ZOMBIE_VILLAGER, ZOMBIFIED_PIGLIN                                                                                                                                                                                                               |
| `CREATURE_BUG`      | BEE, CAVE_SPIDER, ENDERMITE, SILVERFISH, SPIDER                                                                                                                                                                                                                                                                                                   |
| `CREATURE_WATER`    | AXOLOTL, COD, DOLPHIN, ELDER_GUARDIAN, GLOW_SQUID, GUARDIAN, NAUTILUS, PUFFERFISH, SALMON, SQUID, TADPOLE, TROPICAL_FISH, TURTLE                                                                                                                                                                                                                  |
| `CREATURE_BOSS`     | ELDER_GUARDIAN, ENDER_DRAGON, RAVAGER, WITHER                                                                                                                                                                                                                                                                                                     |
| `CREATURE_NETHER`   | BLAZE, CHICKEN, ENDERMAN, GHAST, HOGLIN, MAGMA_CUBE, PIGLIN, PIGLIN_BRUTE, SKELETON, STRIDER, WITHER_SKELETON, ZOMBIFIED_PIGLIN                                                                                                                                                                                                                   |
| `CREATURE_END`      | ENDER_DRAGON, ENDERMAN, ENDERMITE, SHULKER                                                                                                                                                                                                                                                                                                        |

Mobs that don't exist on your server version are skipped automatically.
</details>

# Mob data
Add keywords after **`@`**, separated by **`!`**, in any order:
```
MOB@KEYWORD!KEYWORD!KEYWORD
```
```yaml
    "ZOMBIE@BABY":                          # baby zombies
    "WOLF@TAMED!BABY":                      # tamed wolf puppies
    "SHEEP@RED!SHEARED":                    # sheared red sheep
    "HORSE@COLOR_WHITE!STYLE_BLACK_DOTS":   # white horses with black dots
```
- Keywords ignore case, spaces, **`-`** and **`_`** (**`LIGHT_BLUE`**, **`light blue`** and **`LightBlue`** all work).
- As a **target or tool**, keywords narrow down which mobs match. Anything you don't list matches any value: **`SHEEP@RED`** matches red sheep, sheared or not.
- As a **drop**, keywords set up the spawned mob.
- Wrap the whole thing in quotes, like the examples. It's required inside lists, and safer everywhere.
- **`/od id mob`** shows the data of the mob you're looking at.

### Keywords for many mobs
| Keywords                                                   | For                                                    | Meaning                  |
|------------------------------------------------------------|--------------------------------------------------------|--------------------------|
| **`BABY`**, **`ADULT`**                                    | Any mob that has a baby form                           | Age                      |
| **`TAMED`** (or **`TAME`**), **`UNTAMED`** (or **`WILD`**) | Wolves, cats, parrots, horses, donkeys, mules, llamas… | Tamed by a player or not |
| **`SADDLED`**, **`UNSADDLED`**                             | Pigs and striders                                      | Wearing a saddle or not  |

### Keywords for specific mobs
| Mob                           | Keywords                                                                                                                                                                                                                                                                                                                                                              |
|-------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **`AXOLOTL`**                 | Variant: **`LUCY`**, **`WILD`**, **`GOLD`**, **`CYAN`**, **`BLUE`** (see [Axolotl.Variant](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/Axolotl.Variant.html))                                                                                                                                                                                          |
| **`CAT`**                     | Type: **`TABBY`**, **`BLACK`**, **`RED`**, **`SIAMESE`**, **`BRITISH_SHORTHAIR`**, **`CALICO`**, **`PERSIAN`**, **`RAGDOLL`**, **`WHITE`**, **`JELLIE`**, **`ALL_BLACK`**. Collar: any dye color (see note below)                                                                                                                                                     |
| **`CREEPER`**                 | **`POWERED`** (charged), **`UNPOWERED`**                                                                                                                                                                                                                                                                                                                              |
| **`ENDERMAN`**                | **`CARRY`**, **`NOCARRY`**, or a block name for the block it's holding (Ex: **`ENDERMAN@GRASS_BLOCK`**)                                                                                                                                                                                                                                                               |
| **`FOX`**                     | **`RED`**, **`SNOW`**                                                                                                                                                                                                                                                                                                                                                 |
| **`FROG`**                    | **`TEMPERATE`**, **`WARM`**, **`COLD`**                                                                                                                                                                                                                                                                                                                               |
| **`HORSE`**                   | Color: **`COLOR_WHITE`**, **`COLOR_CREAMY`**, **`COLOR_CHESTNUT`**, **`COLOR_BROWN`**, **`COLOR_BLACK`**, **`COLOR_GRAY`**, **`COLOR_DARK_BROWN`**. Markings: **`STYLE_NONE`**, **`STYLE_WHITE`**, **`STYLE_WHITEFIELD`**, **`STYLE_WHITE_DOTS`**, **`STYLE_BLACK_DOTS`**                                                                                             |
| **`LLAMA`**                   | **`CREAMY`**, **`WHITE`**, **`BROWN`**, **`GRAY`**                                                                                                                                                                                                                                                                                                                    |
| **`PARROT`**                  | **`RED`**, **`BLUE`**, **`GREEN`**, **`CYAN`**, **`GRAY`**                                                                                                                                                                                                                                                                                                            |
| **`RABBIT`**                  | **`BROWN`**, **`WHITE`**, **`BLACK`**, **`BLACK_AND_WHITE`**, **`GOLD`**, **`SALT_AND_PEPPER`**, **`THE_KILLER_BUNNY`**                                                                                                                                                                                                                                               |
| **`SHEEP`**                   | Wool: any dye color. **`SHEARED`**, **`UNSHEARED`**                                                                                                                                                                                                                                                                                                                   |
| **`SLIME`**, **`MAGMA_CUBE`** | Size: **`TINY`** (1), **`SMALL`** (2), **`BIG`** (3), **`HUGE`** (4), or any number                                                                                                                                                                                                                                                                                   |
| **`VILLAGER`**                | Profession: **`FARMER`**, **`LIBRARIAN`**, **`CLERIC`**, **`ARMORER`**, **`BUTCHER`**, **`CARTOGRAPHER`**, **`FISHERMAN`**, **`FLETCHER`**, **`LEATHERWORKER`**, **`MASON`**, **`SHEPHERD`**, **`TOOLSMITH`**, **`WEAPONSMITH`**, **`NITWIT`**, **`NONE`**. Biome type: **`PLAINS`**, **`DESERT`**, **`JUNGLE`**, **`SAVANNA`**, **`SNOW`**, **`SWAMP`**, **`TAIGA`** |
| **`WOLF`**                    | **`ANGRY`**, **`NEUTRAL`**. Collar: any dye color                                                                                                                                                                                                                                                                                                                     |
| **`ZOMBIFIED_PIGLIN`**        | A number: how long it stays angry                                                                                                                                                                                                                                                                                                                                     |

Dye colors: **`WHITE`**, **`ORANGE`**, **`MAGENTA`**, **`LIGHT_BLUE`**, **`YELLOW`**, **`LIME`**, **`PINK`**, **`GRAY`**, **`LIGHT_GRAY`**, **`CYAN`**, **`PURPLE`**, **`BLUE`**, **`BROWN`**, **`GREEN`**, **`RED`**, **`BLACK`**.

> **Cats:** **`BLACK`**, **`RED`** and **`WHITE`** are both cat types and dye colors, so **`CAT@BLACK`** means a black cat **with a black collar**. Use **`ALL_BLACK`** or another type name to avoid this.

<!-- REVIEW (CoolLord22): the cat type/collar overlap (BLACK, RED, WHITE) could be fixed by requiring a prefix for the collar
     (e.g. COLLAR_RED), the same way horses use COLOR_/STYLE_. Same idea would also make WOLF collars explicit. -->

```yaml
    "CREEPER@POWERED":
        - drop: [DEFAULT, CREEPER_HEAD]
    "SHEEP@PINK":
        - drop: [DEFAULT, PINK_DYE]
    "VILLAGER@LIBRARIAN":
        - trigger: RIGHT_CLICK
          tool: BOOK
          consumetool: 1
          drop: ENCHANTED_BOOK
```

# Equipment, health & names
Mob data can also set equipment, maximum health and a custom name. These are most useful on **drops**, to spawn custom mobs.

| Part                           | Format                                                                                                            | Example                                                                           |
|--------------------------------|-------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------|
| Equipment                      | **`eq:SLOT:ITEM`**                                                                                                | **`eq:head:DIAMOND_HELMET`**                                                      |
| Equipment drop chance          | **`eq:SLOT:ITEM%CHANCE`**                                                                                         | **`eq:mainhand:IRON_SWORD%10`** (10% chance to drop it when killed; default 100%) |
| Equipment with item data       | The item's own **`@`**, as in any [item](https://github.com/CoolLord22/OtherDrops1.13/wiki/Data-Values#item-data) | **`eq:head:LEATHER_HELMET@RED!protection#4`**                                     |
| Enchanted equipment (shortcut) | Enchantments right after the item                                                                                 | **`eq:head:DIAMOND_HELMET!protection#4!thorns#3`**                                |
| Health                         | A number followed by **`hp`**                                                                                     | **`40hp`** (20 hearts)                                                            |
| Name                           | **`~`** and the name, at the **end**                                                                              | **`~&cZombie King`**                                                              |

Slots: **`head`**, **`chest`**, **`legs`**, **`feet`**, **`mainhand`**, **`offhand`** (**`helmet`**, **`chestplate`**, **`leggings`** and **`boots`** also work). The item can be any item, including [saved items](https://github.com/CoolLord22/OtherDrops1.13/wiki/Custom-Items) (Ex: **`eq:mainhand:OD_ITEM@greatsword`**).

Everything combines with **`!`**:
```yaml
    ZOMBIE:
        - drop: "ZOMBIE@BABY!eq:head:GOLDEN_HELMET!eq:mainhand:GOLDEN_SWORD!sharpness#2!30hp~&6Tiny Tyrant"
          chance: 1%
          message.radius: "&6A Tiny Tyrant has appeared!"
```

As a **target**, a name matches mobs with exactly that custom name (Ex: from a name tag):
```yaml
    "ZOMBIE~&6Tiny Tyrant":
        - drop: [DEFAULT, GOLD_BLOCK]
          message.server: "&6%p defeated the Tiny Tyrant!"
```

# Spawning mobs
As a **drop**, a mob is spawned at the drop location. This works with all the mob data above, and with [loc-offset](https://github.com/CoolLord22/OtherDrops1.13/wiki/Actions#loc-offset) to spawn it somewhere else.

| Drop                   | Spawns                                                                                                            |
|------------------------|-------------------------------------------------------------------------------------------------------------------|
| **`ZOMBIE`**           | A zombie                                                                                                          |
| **`"ZOMBIE@BABY"`**    | A baby zombie                                                                                                     |
| **`CREATURE_UNDEAD`**  | One random undead mob                                                                                             |
| **`^CREATURE_UNDEAD`** | One of every undead mob                                                                                           |
| **`SKELETON^SPIDER`**  | A spider with a skeleton riding it (Ex: a spider jockey)                                                          |
| **`MYTHIC_MOB@name`**  | A MythicMobs mob (see [Custom Items](https://github.com/CoolLord22/OtherDrops1.13/wiki/Custom-Items#mythic-mobs)) |

> **`ANY_CREATURE`** as a drop spawns a completely random mob, which can include bosses like the Wither or the Ender Dragon. Use a specific group instead.

> Mobs spawned by OtherDrops don't trigger **`MOB_SPAWN`** drops again (see **`spawntrigger_ignores_otherdrops_spawn`** in the [Global Configuration](https://github.com/CoolLord22/OtherDrops1.13/wiki/Global-Configuration#mobs--spawning)), and spawning stops when a world reaches **`custom_spawn_limit`** mobs.