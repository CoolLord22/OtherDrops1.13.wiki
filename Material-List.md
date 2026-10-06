This page lists everything you can use as a **target** (what the drop section sits under), a **[tool](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#tool)** (what caused the event) or a **[drop](https://github.com/CoolLord22/OtherDrops1.13/wiki/Actions#drop-actions)**, apart from mobs (see [Creatures](https://github.com/CoolLord22/OtherDrops1.13/wiki/Creatures)) and saved/custom items (see [Custom Items](https://github.com/CoolLord22/OtherDrops1.13/wiki/Custom-Items)).

On this page: [Blocks & items](#blocks--items) · [Material groups](#material-groups) · [Tag groups](#tag-groups) · [Special targets](#special-targets) · [Special tools](#special-tools)

# Blocks & items
Use Minecraft's own block and item IDs, in any case. They're the same names as in **`/give`**, without the **`minecraft:`** prefix: **`minecraft:diamond_pickaxe`** → **`DIAMOND_PICKAXE`**.

- The full list for your server version is in **`known_lists/Material.txt`**, or in Spigot's [Material list](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html).
- Blocks can be targets, tools and drops. Items can be tools and drops.
- To match a block in a certain state (Ex: **`"WHEAT@[age=7]"`**, fully grown wheat), or to add enchantments, a name or lore to an item, see [Data Values](https://github.com/CoolLord22/OtherDrops1.13/wiki/Data-Values).

```yaml
    DIAMOND_ORE:                    # target: a block
        - tool: NETHERITE_PICKAXE   # tool: an item
          drop: DIAMOND             # drop: an item
```
> Some pre-1.13 names (Ex: **`GOLD_SPADE`**) still work for backwards compatibility, but always use the modern name.

# Material groups
Groups match many blocks or items at once. As a **target** or **tool**, a group matches any of its members. As a **drop**, **`ANY_…`** drops **one** random member, and **`EVERY_…`** (or **`^ANY_…`**) drops **all** of them.

| Group                                                                              | Contains                                                                                | Target? | Tool? | Drop? |
|------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------|---------|-------|-------|
| **`ANY_PICKAXE`**, **`ANY_AXE`**, **`ANY_SHOVEL`**, **`ANY_HOE`**, **`ANY_SWORD`** | Every tool of that type (wood to netherite)                                             |         | ✔    | ✔    |
| **`ANY_HELMET`**, **`ANY_CHESTPLATE`**, **`ANY_LEGGINGS`**, **`ANY_BOOTS`**        | Every armor piece of that type (including the turtle shell)                             |         | ✔    | ✔    |
| **`ANY_ARMOR`**                                                                    | All four armor groups above                                                             |         | ✔    | ✔    |
| **`ANY_BUCKET`**                                                                   | Filled buckets: water, lava, milk, powder snow, fish… (**not** the empty **`BUCKET`**)  |         | ✔    | ✔    |
| **`ANY_TOOL`**                                                                     | All tools, swords and filled buckets, plus flint and steel, bow, fishing rod and saddle |         | ✔    | ✔    |
| **`ANY_WEAPON`**                                                                   | Swords, bow and arrow                                                                   |         | ✔    | ✔    |
| **`ANY_RECORD`**                                                                   | All music discs                                                                         |         | ✔    | ✔    |
| **`ANY_PROJECTILE`**                                                               | Fire charge, snowball, egg, arrow, fishing rod, ender pearl (as items)                  |         |       | ✔    |
| **`ANY_LOGS`**                                                                     | Every log, including stripped logs                                                      | ✔      | ✔    | ✔    |
| **`ANY_LEAVES`**                                                                   | Every type of leaves                                                                    | ✔      | ✔    | ✔    |
| **`ANY_SIGN`**                                                                     | Every sign, wall sign and hanging sign                                                  | ✔      | ✔    | ✔    |
| **`ANY_RAIL`**                                                                     | Rail, powered rail, detector rail, activator rail                                       | ✔      | ✔    | ✔    |
| **`ANY_PISTON`**                                                                   | Piston, sticky piston and piston parts                                                  | ✔      | ✔    | ✔    |
| **`ANY_REDSTONE_TORCH`**                                                           | Redstone torch and redstone wall torch                                                  | ✔      | ✔    | ✔    |
| **`ANY_BLOCK`**                                                                    | Every block                                                                             | ✔      | ✔    | ✔    |
| **`ANY_ITEM`**                                                                     | Every item that isn't a block                                                           |         | ✔    | ✔    |
| **`ANY_OBJECT`**                                                                   | Every block and item                                                                    | ✔      |       | ✔    |

> ⚠️ Groups only check the **type** of item. Enchantments, names and lore added to a group are ignored: **`tool: ANY_PICKAXE@!silk_touch#1`** will still match any pickaxe. See [tool](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#tool).

> Groups are built from the materials your server knows about, so new tools, logs, signs and so on are included automatically on newer versions.

```yaml
    ANY_LOGS:
        - tool: ANY_AXE
          drop: STICK
          chance: 10%
    GRAVEL:
        - drop: ANY_RECORD          # one random music disc
          chance: 0.1%
```

# Tag groups
Every Minecraft block tag and item tag is also available as a group, named **`TAG_`** followed by the tag's name in upper case. They work as targets (block tags), tools and drops, just like the material groups above. As a drop, **`TAG_…`** drops one random member and **`EVERY_TAG_…`** (or **`^TAG_…`**) drops all of them.

| Minecraft tag                | OtherDrops group           | Contains                             |
|------------------------------|----------------------------|--------------------------------------|
| `minecraft:logs`             | **`TAG_LOGS`**             | All logs and wood                    |
| `minecraft:wool`             | **`TAG_WOOL`**             | All wool colors                      |
| `minecraft:flowers`          | **`TAG_FLOWERS`**          | All flowers                          |
| `minecraft:crops`            | **`TAG_CROPS`**            | Wheat, carrots, potatoes, beetroots… |
| `minecraft:mineable/pickaxe` | **`TAG_MINEABLE/PICKAXE`** | Everything best mined with a pickaxe |

All tag groups for your server are listed in **`known_lists/Tags.txt`**. The [Minecraft Wiki](https://minecraft.wiki/w/Tag) describes what each tag contains.

> Tags with a **`/`** in their name (like **`TAG_MINEABLE/PICKAXE`**) work as targets and tools, but not in **`drop:`**, where **`/`** separates the quantity and chance.

```yaml
    TAG_CROPS:
        - tool: ANY_HOE
          drop: [DEFAULT, BONE_MEAL]
          chance: 5%
```

# Special targets
| Target                                                 | Matches                                                                                                                                                                          |
|--------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **`ANY`** (or **`ALL`**)                               | Everything: any block, mob, player or vehicle                                                                                                                                    |
| **`ANY_BLOCK`**                                        | Any block                                                                                                                                                                        |
| **`ANY_BLOCK_EXCEPT_STONE`**                           | Any block except one. Use a list for several (Ex: **`"ANY_BLOCK_EXCEPT [STONE, DIRT, ANY_LOGS]"`**, quoted, and groups are allowed in the list). Works with every block trigger. |
| **`ANY_CREATURE`**                                     | Any mob (see [Creatures](https://github.com/CoolLord22/OtherDrops1.13/wiki/Creatures) for mob names and groups)                                                                  |
| **`ANY_VEHICLE`**                                      | Any boat or minecart                                                                                                                                                             |
| **`PLAYER`**                                           | Any player. Used with player triggers (**`PLAYER_JOIN`**, **`HIT`** on players, **`FISH_CAUGHT`**…; see [Triggers](https://github.com/CoolLord22/OtherDrops1.13/wiki/Triggers))  |
| **`PLAYER@name`**                                      | One specific player                                                                                                                                                              |
| **`PLAYERGROUP@group`**                                | Players in a permission group                                                                                                                                                    |
| **`MINECART`**, **`OAK_BOAT`**, … (or **`VEHICLE_…`**) | That type of boat or minecart, when it's broken                                                                                                                                  |
| **`MYTHIC_MOB@name`**                                  | A MythicMobs mob (see [Custom Items](https://github.com/CoolLord22/OtherDrops1.13/wiki/Custom-Items#mythic-mobs))                                                                |

```yaml
    "ANY_BLOCK_EXCEPT [BEDROCK, BARRIER]":
        - trigger: HIT
          tool: STICK
          message: "&7You poked a block!"
```
> **`SPECIAL_LEAFDECAY`** (from older configs) still works as **`ANY_LEAVES`**, with a warning. Use **`ANY_LEAVES`** or **`TAG_LEAVES`** with **`trigger: LEAF_DECAY`** instead.

<!-- REVIEW (CoolLord22): the boat list in BlockTarget.parse only has the six original boats (no mangrove/cherry/bamboo/
     pale oak), so newer boats can't be vehicle targets. -->

# Special tools
| Tool                                            | Matches                                                                                                                                                                                                                                              |
|-------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **`ANY`** (or **`ALL`**)                        | Anything, including events with no tool                                                                                                                                                                                                              |
| **`ANY_OBJECT`**                                | A player, whatever they're holding                                                                                                                                                                                                                   |
| **`AIR`**                                       | A player with an empty hand                                                                                                                                                                                                                          |
| **`PLAYER`**                                    | Any player (Ex: for **`HIT`** on another player)                                                                                                                                                                                                     |
| **`ANY_CREATURE`** / mob name / creature group  | A mob (Ex: **`tool: CREEPER`** for things killed or broken by a creeper). See [Creatures](https://github.com/CoolLord22/OtherDrops1.13/wiki/Creatures).                                                                                              |
| **`ANY_DAMAGE`**                                | Any damage without an attacker (falling, drowning, fire…)                                                                                                                                                                                            |
| **`DAMAGE_FALL`**, **`DAMAGE_DROWNING`**, …     | One type of damage. Use any of Spigot's [DamageCause](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html) names after **`DAMAGE_`**. Also: **`DAMAGE_BURN`** (fire, burning, lava or magma blocks). |
| **`ANY_PROJECTILE`**                            | Any projectile                                                                                                                                                                                                                                       |
| **`PROJECTILE_ARROW`**, …                       | One type of projectile (see below)                                                                                                                                                                                                                   |
| **`ANY_EXPLOSION`**                             | Any explosion                                                                                                                                                                                                                                        |
| **`EXPLOSION_TNT`**, **`EXPLOSION_CREEPER`**, … | An explosion from TNT, a fireball (**`EXPLOSION_FIREBALL`**) or a mob (Ex: **`EXPLOSION_CREEPER`**, **`EXPLOSION_WITHER`**)                                                                                                                          |
| **`MYTHIC_MOB@name`**                           | A MythicMobs mob (see [Custom Items](https://github.com/CoolLord22/OtherDrops1.13/wiki/Custom-Items#mythic-mobs))                                                                                                                                    |

### Projectiles
After **`PROJECTILE_`**, use one of: **`ARROW`**, **`SPECTRAL_ARROW`**, **`TIPPED_ARROW`**, **`TRIDENT`**, **`SNOWBALL`**, **`EGG`**, **`ENDER_PEARL`**, **`POTION`** (splash and lingering), **`EXPERIENCE_BOTTLE`**, **`FIREBALL`** (any fireball), **`WITHER_SKULL`**, **`FIREWORK_ROCKET`** (from a crossbow), **`FISHING_ROD`** (the bobber), **`WIND_CHARGE`** (1.21+), or **`ANY`**. Underscores are optional (**`ENDERPEARL`** works too).

> **`TIPPED_ARROW`** and **`SPECTRAL_ARROW`** are separate from **`ARROW`**: **`PROJECTILE_ARROW`** only matches plain arrows. To match any arrow, list them all: **`tool: [PROJECTILE_ARROW, PROJECTILE_TIPPED_ARROW, PROJECTILE_SPECTRAL_ARROW]`**.

Add **`@`** and a shooter to only match projectiles fired by them:

| Tool                             | Matches                                           |
|----------------------------------|---------------------------------------------------|
| **`PROJECTILE_ARROW`**           | An arrow from anyone                              |
| **`PROJECTILE_ARROW@PLAYER`**    | An arrow fired by a player                        |
| **`PROJECTILE_ARROW@SKELETON`**  | An arrow fired by a skeleton (any mob type works) |
| **`PROJECTILE_ARROW@DISPENSER`** | An arrow fired by a dispenser                     |

```yaml
    ZOMBIE:
      - tool: PROJECTILE_ARROW@PLAYER
        drop: ARROW
        chance: 50%
        message: "&7You recovered your arrow."
```

> Conditions like **`lorename`**, **`loreline`** and **`permissions`** check the player who **fired** the projectile.

<!-- REVIEW (CoolLord22): shulker bullets and llama spit aren't supported (no item to identify them by). An ANY_ARROW group and
     matching the projectile's own item (getItem / getWeapon) are planned with the projectile rework. -->