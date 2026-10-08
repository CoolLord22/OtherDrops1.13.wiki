Every drop section is built around **things**: the **target** it sits under, the **tool** that caused the event, and what it **drops**. This page explains which kinds of thing can go in each role, how they're written, and covers the ones that aren't blocks, items or mobs (wildcards, damage, projectiles and explosions).

On this page: [Roles](#targets-tools-and-drops) · [What can go where](#what-can-go-where) · [Writing a name](#writing-a-name) · [Groups](#groups) · [Wildcards](#wildcards) · [Causes](#causes-damage-projectiles--explosions)

# Targets, Tools and Drops
```yaml
    DIAMOND_ORE:                    # target: what the section is for
        - tool: NETHERITE_PICKAXE   # tool: what caused the event
          drop: DIAMOND             # drop: what is given
```

| Role       | What it is                                                                                 | Where it's written                                                                    |
|------------|--------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| **Target** | The block broken or clicked, the mob killed or hit, the player who joined…                 | The key the sections sit under                                                        |
| **Tool**   | Whatever caused the event: the item in the player's hand, the attacking mob, a projectile… | **[`tool:`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#tool)**      |
| **Drop**   | What the section gives: items, mobs to spawn, XP, money…                                   | **[`drop:`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Actions#drop-actions)** |

# What can go where
Each role accepts different kinds of thing. Blocks are only **targets**: in a player's hand or as a drop, a block is an **item** (**`tool: STONE`** means holding stone, **`drop: STONE`** drops a stone item).

### Targets
| Target                       | Example                                                      | See                                                                                    |
|------------------------------|--------------------------------------------------------------|----------------------------------------------------------------------------------------|
| A block, block group or tag  | **`DIAMOND_ORE`**, **`"WHEAT@[age=7]"`**, **`ANY_LOGS`**     | [Blocks](https://github.com/CoolLord22/OtherDrops1.13/wiki/Blocks)                     |
| A mob or mob group           | **`ZOMBIE`**, **`"SHEEP@RED"`**, **`CREATURE_UNDEAD`**       | [Mobs](https://github.com/CoolLord22/OtherDrops1.13/wiki/Mobs)                         |
| A MythicMobs mob             | **`MYTHIC_MOB@SkeletalKnight`**                              | [Mobs → MythicMobs](https://github.com/CoolLord22/OtherDrops1.13/wiki/Mobs#mythicmobs) |
| A player or permission group | **`PLAYER`**, **`PLAYERGROUP@vip`**                          | [Mobs → Players](https://github.com/CoolLord22/OtherDrops1.13/wiki/Mobs#players)       |
| A vehicle                    | **`MINECART`**, **`OAK_BOAT`**, **`ANY_VEHICLE`**            | [Mobs → Vehicles](https://github.com/CoolLord22/OtherDrops1.13/wiki/Mobs#vehicles)     |
| A wildcard                   | **`ANY`**, **`ANY_BLOCK`**, **`"ANY_BLOCK_EXCEPT [STONE]"`** | [Wildcards](#wildcards) below                                                          |

### Tools
| Tool (what caused the event)                       | Example                                                      | See                                                                                    |
|----------------------------------------------------|--------------------------------------------------------------|----------------------------------------------------------------------------------------|
| An item in the player's hand, an item group or tag | **`DIAMOND_PICKAXE`**, **`"STICK~&aWand"`**, **`ANY_SWORD`** | [Items](https://github.com/CoolLord22/OtherDrops1.13/wiki/Items)                       |
| A mob or mob group (the attacker)                  | **`CREEPER`**, **`CREATURE_HOSTILE`**                        | [Mobs](https://github.com/CoolLord22/OtherDrops1.13/wiki/Mobs)                         |
| A MythicMobs mob                                   | **`MYTHIC_MOB@SkeletalKnight`**                              | [Mobs → MythicMobs](https://github.com/CoolLord22/OtherDrops1.13/wiki/Mobs#mythicmobs) |
| A player or permission group                       | **`PLAYER`**, **`PLAYERGROUP@vip`**                          | [Mobs → Players](https://github.com/CoolLord22/OtherDrops1.13/wiki/Mobs#players)       |
| A projectile source                                | **`PROJECTILE_ARROW@PLAYER`**                                | [Projectiles](#projectiles) below                                                      |
| An explosion source                                | **`EXPLOSION_TNT`**, **`EXPLOSION_CREEPER`**                 | [Causes](#causes-damage-projectiles--explosions) below                                 |
| A type of damage (no specific attacker)            | **`DAMAGE_FALL`**, **`ANY_DAMAGE`**                          | [Causes](#causes-damage-projectiles--explosions) below                                 |
| A wildcard                                         | **`ANY`**, **`ANY_OBJECT`**, **`AIR`**                       | [Wildcards](#wildcards) below                                                          |

### Drops
| Drop                                                                 | Example                                                   | See                                                                                                      |
|----------------------------------------------------------------------|-----------------------------------------------------------|----------------------------------------------------------------------------------------------------------|
| An item, item group or tag (including saved and plugin items)        | **`DIAMOND`**, **`ANY_RECORD`**, **`OD_ITEM@greatsword`** | [Items](https://github.com/CoolLord22/OtherDrops1.13/wiki/Items)                                         |
| A mob or mob group, spawned                                          | **`"ZOMBIE@BABY"`**, **`CREATURE_UNDEAD`**                | [Mobs → Spawning](https://github.com/CoolLord22/OtherDrops1.13/wiki/Mobs#spawning-mobs)                  |
| A MythicMobs mob, spawned                                            | **`MYTHIC_MOB@SkeletalKnight`**                           | [Mobs → MythicMobs](https://github.com/CoolLord22/OtherDrops1.13/wiki/Mobs#mythicmobs)                   |
| A vehicle, spawned                                                   | **`VEHICLE_MINECART`**                                    | [Mobs → Vehicles](https://github.com/CoolLord22/OtherDrops1.13/wiki/Mobs#vehicles)                       |
| XP or money                                                          | **`XP`**, **`MONEY`**                                     | [Actions → special drops](https://github.com/CoolLord22/OtherDrops1.13/wiki/Actions#special-drops)       |
| **`DEFAULT`**, **`NOTHING`**, **`DENY`**, **`THIS`**, **`CONTENTS`** | **`drop: [DEFAULT, DIAMOND]`**                            | [Actions → special drops](https://github.com/CoolLord22/OtherDrops1.13/wiki/Actions#special-drops)       |
| A list of any of these                                               | **`[DEFAULT, DIAMOND]`**, **`{DIAMOND, EMERALD}`**        | [Actions → lists and groups](https://github.com/CoolLord22/OtherDrops1.13/wiki/Actions#lists-and-groups) |

# Writing a name
Everything uses Minecraft's own names, case-insensitive: the same names as in **`/give`** or **`/summon`**, without **`minecraft:`** prefix (**`minecraft:diamond_pickaxe`** → **`DIAMOND_PICKAXE`**). Your server's full lists are in **`plugins/OtherDrops/known_lists/`**.

After the name, the same three optional parts work for every kind:

```
NAME@DATA~Name;lore line/AMOUNT
```

| Part             | What it does                                                                                                                                                                                                                                                                                       | Example                                                                       |
|------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------|
| **`@DATA`**      | Narrows a target or tool, or sets up a drop: a [block state](https://github.com/CoolLord22/OtherDrops1.13/wiki/Blocks#block-states), [item data](https://github.com/CoolLord22/OtherDrops1.13/wiki/Items#item-data) or [mob data](https://github.com/CoolLord22/OtherDrops1.13/wiki/Mobs#mob-data) | **`"WHEAT@[age=7]"`**, **`"DIAMOND_SWORD@sharpness#5"`**, **`"ZOMBIE@BABY"`** |
| **`~Name;lore`** | A custom name (and for items, lore)                                                                                                                                                                                                                                                                | **`"ZOMBIE~&cTiny Tyrant"`**                                                  |
| **`/AMOUNT`**    | In **`drop:`**, the amount and chance (**`DIAMOND/2/10%`**, see [Actions](https://github.com/CoolLord22/OtherDrops1.13/wiki/Actions#drop-actions)). In **`tool:`**, how many the player must hold (**`BONE/3`**)                                                                                   | **`DIAMOND/1-3`**, **`BONE/3`**                                               |

> **Wrap anything with `@`, `~` or `[` in quotes.** It's required inside lists and for hex colors, and safer everywhere.
- **Not sure how to write something?** Hold the item, look at the block, or look at the mob, and run **`/od id`** (or **`/od id mob`**). It prints the exact text to use.

# Groups
A group stands for many things at once. As a **target** or **tool** it matches any of its members; as a **drop** it gives one random member, or all of them.

| Prefix                          | Means                                                                                       | Example                                    |
|---------------------------------|---------------------------------------------------------------------------------------------|--------------------------------------------|
| **`ANY_…`**                     | A built-in group of blocks or items                                                         | **`ANY_LOGS`**, **`ANY_PICKAXE`**          |
| **`TAG_…`**                     | A Minecraft block or item tag                                                               | **`TAG_FLOWERS`**                          |
| **`CREATURE_…`**                | A built-in group of mobs, or (**`CREATURE_TAG_…`**) a Minecraft entity tag                  | **`CREATURE_UNDEAD`**                      |
| **`EVERY_…`** or **`^…`**       | As a **drop**: **all** members instead of one random one (**`EVERY_`** replaces **`ANY_`**) | **`EVERY_RAIL`**, **`^CREATURE_BOSS`**     |
| **`"ANY_BLOCK_EXCEPT [A, B]"`** | As a **target**: any block except the ones listed (groups allowed, quoted)                  | **`"ANY_BLOCK_EXCEPT [STONE, ANY_LOGS]"`** |

The groups themselves are listed with their kind: [block groups](https://github.com/CoolLord22/OtherDrops1.13/wiki/Blocks#block-groups) and [block tags](https://github.com/CoolLord22/OtherDrops1.13/wiki/Blocks#block-tags), [item groups](https://github.com/CoolLord22/OtherDrops1.13/wiki/Items#item-groups) and [item tags](https://github.com/CoolLord22/OtherDrops1.13/wiki/Items#item-tags), and [mob groups](https://github.com/CoolLord22/OtherDrops1.13/wiki/Mobs#mob-groups).

> ⚠️ Groups only check the **type** of thing. Data, names and lore added to a group are ignored: **`tool: ANY_PICKAXE@silk_touch#1`** still matches any pickaxe. To require data, list the exact items.

# Wildcards

| Name                            | As a target                                                   | As a tool                               |
|---------------------------------|---------------------------------------------------------------|-----------------------------------------|
| **`ANY`** (or **`ALL`**)        | Everything: any block, mob, player or vehicle                 | Anything, including events with no tool |
| **`ANY_BLOCK`**                 | Any block                                                     | Holding any block                       |
| **`"ANY_BLOCK_EXCEPT [A, B]"`** | Any block except those listed. Works with every block trigger |                                         |
| **`ANY_OBJECT`**                | Every block and item                                          | A player, whatever they're holding      |
| **`AIR`**                       |                                                               | A player with **both** hands empty      |
| **`ANY_CREATURE`**              | Any mob                                                       | Any mob                                 |

```yaml
    "ANY_BLOCK_EXCEPT [BEDROCK, BARRIER]":
        - trigger: HIT
          tool: STICK
          message: "&7You poked a block!"
```
> **`SPECIAL_LEAFDECAY`** (from older configs) still works as **`ANY_LEAVES`**, with a warning. Use **`ANY_LEAVES`** or **`TAG_LEAVES`** with **`trigger: LEAF_DECAY`** instead.


# Causes: damage, projectiles & explosions
These only work as **tools**: they describe *how* something happened when no item was used.

| Tool                                            | Matches                                                                                                                                                                                                                                              |
|-------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **`ANY_DAMAGE`**                                | Any damage cause without an attacker (falling, drowning, fire…)                                                                                                                                                                                      |
| **`DAMAGE_FALL`**, **`DAMAGE_DROWNING`**, …     | One type of damage. Use any of Spigot's [DamageCause](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html) names after **`DAMAGE_`**. Also: **`DAMAGE_BURN`** (fire, burning, lava or magma blocks). |
| **`ANY_PROJECTILE`**                            | Any projectile                                                                                                                                                                                                                                       |
| **`PROJECTILE_ARROW`**, …                       | One type of projectile (see [Projectiles](#projectiles))                                                                                                                                                                                             |
| **`ANY_EXPLOSION`**                             | Any explosion                                                                                                                                                                                                                                        |
| **`EXPLOSION_TNT`**, **`EXPLOSION_CREEPER`**, … | An explosion from TNT, a fireball (**`EXPLOSION_FIREBALL`**) or a mob (Ex: **`EXPLOSION_CREEPER`**, **`EXPLOSION_WITHER`**)                                                                                                                          |

```yaml
    PLAYER:
        - tool: DAMAGE_FALL
          message.server: "&7%p forgot to bring a water bucket."
    SANDSTONE:
        - tool: EXPLOSION_TNT
          drop: SAND
```
> Blocks broken by explosions only run sections when **`customdropsforexplosions`** is on in the [Global Configuration](https://github.com/CoolLord22/OtherDrops1.13/wiki/Global-Configuration).

## Projectiles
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
        message: "&7You recovered your arrow from the body."
```

> Conditions like **`lorename`**, **`loreline`** and **`permissions`** check the player who **fired** the projectile.

<!-- REVIEW (CoolLord22): shulker bullets and llama spit aren't supported (no item to identify them by). An ANY_ARROW group and
     matching the projectile's own item (getItem / getWeapon) are planned with the projectile rework. -->
