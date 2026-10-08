Every drop in OtherDrops is a **drop section**: a list entry under a target (a block, mob, player, etc.) made of **parameters**. This page explains how a drop section is put together and processed, and lists every parameter with a link to its full documentation.

On this page: [Anatomy](#anatomy-of-a-drop-section) · [How drops are processed](#how-a-drop-is-processed) · [Shared syntax](#shared-syntax) · [Defaults](#defaults) · [Parameter index](#parameter-index)

| Page                                                                                   | What it covers                                                                      |
|----------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------|
| **[Triggers](https://github.com/CoolLord22/OtherDrops1.13/wiki/Triggers)**             | *When* a drop section is checked (breaking, clicking, fishing, joining, etc.)       |
| **[Conditions](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions)**         | *Whether* it runs (tool, world, time, permissions, cooldowns, etc.)                 |
| **[Drop Selection](https://github.com/CoolLord22/OtherDrops1.13/wiki/Drop-Selection)** | *Which* sections run when several match (chance, weight, unique drops, drop groups) |
| **[Actions](https://github.com/CoolLord22/OtherDrops1.13/wiki/Actions)**               | *What* happens when it runs (items, messages, commands, potion effects, etc.)       |

# Anatomy of a drop section
```yaml
otherdrops:
    STONE:                              # target
        - trigger: BREAK                # trigger     (when)
          tool: ANY_PICKAXE             # conditions  (whether)
          world: [world, -world_nether]
          chance: 25%                   # selection   (which)
          drop: RAW_IRON/1-2            # actions     (what)
          message: "&7You found some iron!"
```
- The **target** is the key the list sits under. See [Targets & Tools](https://github.com/CoolLord22/OtherDrops1.13/wiki/Targets-and-Tools), [Blocks](https://github.com/CoolLord22/OtherDrops1.13/wiki/Blocks), [Items](https://github.com/CoolLord22/OtherDrops1.13/wiki/Items) and [Mobs](https://github.com/CoolLord22/OtherDrops1.13/wiki/Mobs) for valid targets.
- Each **`-`** starts a new, independent drop section. A target can have as many as you like.
- Parameters can be written in any order. Parameter names are **case-sensitive** and must be spelled exactly as documented. A misspelled parameter is silently ignored.

# How a drop is processed
When something happens in-game (a block breaks, a mob is hit, a player joins), OtherDrops:

1. Looks up the drop sections filed under that event's **target** and **[trigger](https://github.com/CoolLord22/OtherDrops1.13/wiki/Triggers)**.
2. Goes through those sections **from top to bottom** and checks each one:
   1. rolls its **`chance`** (a failed roll skips the section immediately),
   2. re-checks the target and trigger,
   3. checks its **`tool`** and **[flags](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#flags)** (including MobArena),
   4. checks every other **[condition](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions)**, in a [fixed order](https://github.com/CoolLord22/OtherDrops1.13/wiki/Drop-Selection#order-conditions-are-checked-in) (not the order you write them). The first failure stops the checks.
3. Of the sections that passed, applies **[weight](https://github.com/CoolLord22/OtherDrops1.13/wiki/Drop-Selection#weight)** and **[UNIQUE](https://github.com/CoolLord22/OtherDrops1.13/wiki/Drop-Selection#unique)** to decide which ones actually run.
4. For the chosen sections only, takes any **`itemrequirement`** items and starts any **`cooldown`** (see [Conditions that change things](https://github.com/CoolLord22/OtherDrops1.13/wiki/Drop-Selection#conditions-that-change-things)).
5. Runs the chosen sections: waits for any **`delay`**, then performs the drop and its **[actions](https://github.com/CoolLord22/OtherDrops1.13/wiki/Actions)**.
6. Removes the vanilla drop, unless one of the chosen sections drops **`DEFAULT`** (see [Override defaults](https://github.com/CoolLord22/OtherDrops1.13/wiki/Global-Configuration#override-defaults)).

> **Every section is checked (step 2) before anything is changed (step 4).** A section that doesn't end up running never takes **`itemrequirement`** items or starts a **`cooldown`**.

# Shared syntax
These rules apply to most parameters. Anything that behaves differently is called out on its own page.

## Lists
Most parameters accept either a single value or a list:
```yaml
          world: world
          world: [world, world_nether]
```
A list means **any** of these values. For example, **`biome: [DESERT, BADLANDS]`** means "in a desert **or** a badlands".

Different parameters on the same section must **all** pass. For example, **`biome: DESERT`** with **`time: NIGHT`** means "in a desert **and** at night".

## Negation
Put a **`-`** in front of a value to exclude it:
```yaml
          biome: [-DESERT, -BADLANDS]     # anywhere except deserts and badlands
          world: [ANY, -world_the_end]    # any world except the End
```
A list with **only** excluded values means "anything except these". Some conditions also have a separate **`...except`** key that does the same as a **`-`** entry (Ex: **`worldexcept`**, **`permissionsexcept`**); these are listed on each condition.

> **`tool`** is the one exception: it needs at least one allowed value. **`tool: -DIAMOND_PICKAXE`** on its own never matches, so write **`tool: [ANY, -DIAMOND_PICKAXE]`**.

> Mixing allowed and excluded values in one list is only useful when the values can overlap, like time ranges (**`time: [DARKNESS, -DUSK]`**), tool groups (**`tool: [ANY_SWORD, -STONE_SWORD]`**), regions, or permissions. For things with exactly one value, like world or biome, list either the allowed values or the excluded ones.

## Comparisons
Number-based conditions (**`height`**, **`lightlevel`**, **`attackrange`**) accept:

| Format          | Meaning                      |
|-----------------|------------------------------|
| `"=10"` or `10` | exactly 10                   |
| `"<10"`         | less than 10                 |
| `">10"`         | greater than 10              |
| `"<=10"`        | 10 or less                   |
| `">=10"`        | 10 or more                   |
| `"5-10"`        | between 5 and 10 (inclusive) |

Negative numbers work everywhere, which matters for **`height`** below Y=0: **`">-1"`** (above -1), **`"<=-32"`**, **`"-64--1"`** (between -64 and -1), **`"-10-10"`** (between -10 and 10).

> Always put comparisons in **quotes**. Without quotes, YAML reads **`>`** as a special character and the line breaks.

## Ranges
Anything that takes an amount (quantities, delays, levels) accepts a single number or a range written as **`MIN-MAX`** (Ex: **`1-5`**). A random value in the range is picked each time.

## Colors and variables
Text values (messages, names, lore) support **`&`** color codes. Wrap them in quotes: **`"&aHello"`**. Many also support variables like **`%p`** (player name); see [Actions variables](https://github.com/CoolLord22/OtherDrops1.13/wiki/Actions#variables).

# Defaults
Each drops file can have a **`defaults:`** section. Its values apply to **every** drop section in that file (not to included files), unless a section sets its own value.
```yaml
defaults:
    world: [world, world_nether]
    trigger: BREAK
    fortune_enhance: true

otherdrops:
    STONE:
        - drop: COBBLESTONE           # only in world / world_nether
        - drop: GRAVEL
          world: world_the_end        # overrides to drop gravel in the end only
```
Supported keys in **`defaults:`**:

| Key                                                                         | See                                                                                                              |
|-----------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|
| `trigger`                                                                   | [Triggers](https://github.com/CoolLord22/OtherDrops1.13/wiki/Triggers#default-trigger)                           |
| `world`, `region`, `biome`, `moonphase`, `time`, `weather`                  | [Conditions](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions)                                       |
| `permissions`, `permissiongroups`                                           | [Conditions](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#permissions)                           |
| `height`, `lightlevel`, `attackrange`                                       | [Conditions](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#height)                                |
| `fortune_enhance`                                                           | [Actions](https://github.com/CoolLord22/OtherDrops1.13/wiki/Actions)                                             |
| `loot_overrides_default`, `money_overrides_default`, `xp_overrides_default` | [Global Configuration](https://github.com/CoolLord22/OtherDrops1.13/wiki/Global-Configuration#override-defaults) |

<!-- REVIEW (CoolLord22): "structure(s)" is also read in defaults (OtherDropsStructureCondition). Left out until revisited. -->

# Parameter index

## Triggers
| Parameter                                                               | Aliases            | Summary                                                        |
|-------------------------------------------------------------------------|--------------------|----------------------------------------------------------------|
| [`trigger`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Triggers) | `triggers`, `trig` | The event(s) that check this section. Defaults to **`BREAK`**. |

## Conditions
| Parameter                                                                                             | Aliases                          | Summary                                                    |
|-------------------------------------------------------------------------------------------------------|----------------------------------|------------------------------------------------------------|
| [`tool`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#tool)                           | `tools`, `agent`, `agents`       | What caused the event (item, mob, projectile, damage type) |
| [`lorename`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#lorename)                   | `displayname`                    | Tool's display name                                        |
| [`loreline`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#loreline)                   | —                                | One line of the tool's lore                                |
| [`itemrequirement`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#itemrequirement)     | —                                | Item(s) the player must carry (and optionally lose)        |
| [`world`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#world)                         | `worlds`                         | World name                                                 |
| [`region`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#region)                       | `regions`                        | WorldGuard region                                          |
| [`biome`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#biome)                         | `biomes`                         | Biome at the drop location                                 |
| [`hookbiome`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#hookbiome)                 | `hookbiomes`, `fishhookbiome(s)` | Biome of the fishing hook                                  |
| [`height`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#height)                       | —                                | Y coordinate                                               |
| [`lightlevel`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#lightlevel)               | —                                | Light level                                                |
| [`distance`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#distance)                   | —                                | Distance from a point                                      |
| [`faces`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#faces)                         | `face`                           | Side of the block that was clicked                         |
| [`msir`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#msir)                           | `mobspawnerinradius`             | Mob spawner nearby (or not)                                |
| [`time`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#time)                           | `times`                          | Time of day                                                |
| [`weather`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#weather)                     | —                                | Weather at the drop location                               |
| [`moonphase`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#moonphase)                 | `moon`, `moons`, `moonphases`    | Phase of the moon                                          |
| [`permissions`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#permissions)             | `permission`                     | Custom permission                                          |
| [`permissiongroups`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#permissiongroups)   | `permissiongroup`                | Permission group                                           |
| [`player.sneaking`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#playersneaking)      | —                                | Player is (not) sneaking                                   |
| [`potionrequirement`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#potionrequirement) | —                                | Active potion effects                                      |
| [`jobs`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#jobs)                           | —                                | Jobs Reborn job and level                                  |
| [`placedby`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#placedby)                   | —                                | Block was placed by a player or is natural                 |
| [`spawnedby`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#spawnedby)                 | —                                | How the mob was spawned                                    |
| [`attackrange`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#attackrange)             | —                                | Distance between attacker and victim                       |
| [`cooldown`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#cooldown)                   | —                                | Per-player cooldown                                        |
| [`globalcooldown`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#cooldown)             | —                                | Server-wide cooldown                                       |
| [`flags`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#flags)                         | `flag`                           | Build permissions, MobArena, and other flags               |

## Drop selection
| Parameter                                                                                                                                                                                           | Aliases | Summary                                 |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------|-----------------------------------------|
| [`chance`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Drop-Selection#chance)                                                                                                                 | —       | Percent chance this section runs        |
| [`weight`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Drop-Selection#weight)                                                                                                                 | —       | Pick one section from several, weighted |
| [`flags: UNIQUE`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Drop-Selection#unique)                                                                                                          | —       | Only one section runs                   |
| [`dropgroup`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Drop-Selection#drop-groups)                                                                                                         | —       | Group sections under shared conditions  |
| [`drops.keep`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Drop-Selection#content-filter) / [`drops.remove`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Drop-Selection#content-filter) | —       | Filter which items get dropped          |

## Actions
| Parameter                                                                                                       | Aliases                   | Summary                                                                             |
|-----------------------------------------------------------------------------------------------------------------|---------------------------|-------------------------------------------------------------------------------------|
| [`drop`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Actions#drop-actions)                                | —                         | What to drop: items, mobs, **`DEFAULT`**, **`NOTHING`**, **`XP`**, lists and groups |
| [`quantity`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Actions#quantity)                                | —                         | How many to drop                                                                    |
| [`fortune_enhance`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Actions#fortune_enhance)                  | —                         | Let Fortune increase the quantity                                                   |
| [`dropspread`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Actions#dropspread)                            | —                         | Drop items one by one, or as one stack                                              |
| [`loc-offset`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Actions#loc-offset)                            | `offsetloc`               | Move where the drop appears                                                         |
| [`loc-randomise`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Actions#loc-randomise)                      | `randomiseloc`            | Scatter the drop randomly                                                           |
| [`flags: DROP_TO_INVENTORY`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Actions#flags-drop_to_inventory) | —                         | Put drops straight into the player's inventory                                      |
| [`damagetool / fixtool`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Actions#tool-actions)                | —                         | Damage or repair the tool                                                           |
| [`consumetool / growtool`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Actions#tool-actions)              | —                         | Take from or add to the tool's stack                                                |
| [`replacetool`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Actions#tool-actions)                         | —                         | Replace the tool with another item                                                  |
| [`replacementblock`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Actions#replacementblock)                | `replaceblock`, `replace` | Turn the block into another block (or state)                                        |
| [`message`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Actions#message)                                  | `messages`                | Chat message to the player, victim, nearby players, world or server                 |
| [`title / bossbar`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Actions#titles--boss-bars)                | —                         | On-screen title or boss bar                                                         |
| [`commands`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Actions#commands)                                | `command`                 | Run commands as the player or console                                               |
| [`damage`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Actions#damage)                                    | `damageattacker`          | Damage, heal, set on fire or strike with lightning                                  |
| [`potioneffect`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Actions#potioneffect)                        | `potioneffects`           | Give or remove potion effects                                                       |
| [`pset`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Actions#pset)                                        | —                         | Set or change hunger, exhaustion, walk speed or XP                                  |
| [`money`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Actions#money)                                      | —                         | Give, take or steal money (Vault)                                                   |
| [`sound`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Actions#sound)                                      | —                         | Play a sound                                                                        |
| [`particleeffect`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Actions#particleeffect)                    | `particleeffects`         | Show particles                                                                      |
| [`effect`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Actions#effect)                                    | `effects`                 | Play a world effect (smoke, flames…)                                                |
| [`event`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Special-Events)                                     | `events`                  | Explosions, lightning, weather, trees and more                                      |
| [`delay`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Actions#delay)                                      | —                         | Wait before the drop and its actions run                                            |
