**Conditions** decide *whether* a drop section runs. Every condition on a section must pass. See [Parameters](https://github.com/CoolLord22/OtherDrops1.13/wiki/Parameters#shared-syntax) for how lists, negation (**`-`**) and comparisons (**`"<10"`**) work in general. Anything different is noted below.

On this page: [Tool & item](#tool--item) · [Location](#location) · [Time & weather](#time--weather) · [Player](#player) · [Target](#target) · [Cooldowns](#cooldown) · [Flags](#flags)

# Tool & item

### `tool`
**Aliases:** `tools`, `agent`, `agents`

**What caused the event.** When a player did it, that's the **item** in the hand they used. When nobody was holding anything, it's the **thing** that caused it: a mob, a projectile, an explosion or a type of damage. Full lists of every kind of tool are on [Targets & Tools](https://github.com/CoolLord22/OtherDrops1.13/wiki/Targets-and-Tools#tools).

**Item tools** (the player's item: usually for triggers involving breaking, clicking, hitting, killing, eating, fishing…):
```yaml
          tool: ANY_PICKAXE                                 # any pickaxe
          tool: [DIAMOND_PICKAXE, NETHERITE_PICKAXE]        # only a diamond or netherite pickaxe
          tool: [ANY, -WOODEN_PICKAXE]                      # anything except a wooden pickaxe
          tool: "DIAMOND_SWORD@sharpness#5~&bExcalibur"     # a Sharpness V diamond sword named Excalibur
          tool: AIR                                         # both hands empty
```

**Causation tools** (no item involved: usually for triggers involving mob attacks, projectiles, explosions, environmental damage):
```yaml
          tool: SKELETON                    # caused by a skeleton
          tool: CREATURE_UNDEAD             # caused by any undead mob
          tool: PROJECTILE_ARROW@PLAYER     # an arrow shot by a player
          tool: EXPLOSION_CREEPER           # a creeper explosion
          tool: DAMAGE_FALL                 # fall damage
```

| Tool Type                                                                                   | See                                                                                                                                              |
|---------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| An item, with optional enchantments, name, lore and other data                              | [Items](https://github.com/CoolLord22/OtherDrops1.13/wiki/Items), [Item data](https://github.com/CoolLord22/OtherDrops1.13/wiki/Items#item-data) |
| An item group or tag (**`ANY_PICKAXE`**, **`ANY_SWORD`**, **`TAG_…`**)                      | [Item groups](https://github.com/CoolLord22/OtherDrops1.13/wiki/Items#item-groups)                                                               |
| A saved or external plugin item (**`OD_ITEM@`**, **`MYTHIC_ITEM@`**, **`NAMESPACE_ITEM@`**) | [Saved & plugin items](https://github.com/CoolLord22/OtherDrops1.13/wiki/Items#saved--plugin-items)                                              |
| A mob or mob group (the attacker), or a MythicMobs mob (**`MYTHIC_MOB@`**)                  | [Mobs](https://github.com/CoolLord22/OtherDrops1.13/wiki/Mobs), [MythicMobs](https://github.com/CoolLord22/OtherDrops1.13/wiki/Mobs#mythicmobs)  |
| A player or permission group (**`PLAYER`**, **`PLAYERGROUP@role`**)                         | [Players](https://github.com/CoolLord22/OtherDrops1.13/wiki/Mobs#players)                                                                        |
| A projectile, explosion or damage type (**`PROJECTILE_`**, **`EXPLOSION_`**, **`DAMAGE_`**) | [Causes](https://github.com/CoolLord22/OtherDrops1.13/wiki/Targets-and-Tools#causes-damage-projectiles--explosions)                              |
| A wildcard (**`ANY`**, **`ANY_OBJECT`**, **`AIR`**, **`ANY_CREATURE`**, **`ANY_DAMAGE`**…)  | [Wildcards](https://github.com/CoolLord22/OtherDrops1.13/wiki/Targets-and-Tools#wildcards)                                                       |

If no tool is set, any tool matches.

> **Excluding tools:** a tool list needs at least one allowed entry. **`tool: -WOODEN_PICKAXE`** on its own never matches; write **`tool: [ANY, -WOODEN_PICKAXE]`** instead.

> **`toolexcept:`** (aliases: `toolsexcept`, `agentexcept`, `agentsexcept`) works the same as adding **`-`** entries to **`tool`**, but it is only read when **`tool`** is also set. Using the **`-`** form inside **`tool`** is clearer.

> **Groups ignore item data.** For groups like **`ANY_PICKAXE`** or **`TAG_`** groups, only the item type is checked, and anything after **`@`** is ignored: **`tool: ANY_PICKAXE@silk_touch#1`** matches any pickaxe. To require an enchantment, list each item instead (**`tool: [DIAMOND_PICKAXE@silk_touch#1, NETHERITE_PICKAXE@silk_touch#1]`**). To require a name or lore line, keep the group and add **[`lorename`](#lorename)** or **[`loreline`](#loreline)**, which work with groups.

> **Enchantment matching is exact by default:** a tool set as **`DIAMOND_PICKAXE@efficiency#5`** won't match a pickaxe that also has Unbreaking. Change this with **`enchantments_restrict_matching`** in the [Global Configuration](https://github.com/CoolLord22/OtherDrops1.13/wiki/Global-Configuration#enchantments).

> **Right-clicks** are checked once per hand that holds something; see [Hands](https://github.com/CoolLord22/OtherDrops1.13/wiki/Triggers#block--entity-triggers).

### `lorename`
**Aliases:** `displayname`

The tool's display name must match exactly. Supports **`&`** color codes, so wrap the value in quotes.
```yaml
          tool: DIAMOND_SHOVEL
          lorename: "&aSuper Shovel"
```
> Also works for projectiles. It checks the item held by the player who shot it.

### `loreline`
One line of the tool's lore must match exactly. Supports **`&`** color codes.
```yaml
          tool: ANY_PICKAXE
          loreline: "&7Ore Finder"
```
> The item can have other lore lines; only one needs to match. Works for projectiles the same way as **`lorename`**.

### `itemrequirement`
The player must have the item(s) in their inventory. By default the item is only checked. Adding a quantity to also **remove** it.
```
itemrequirement: ITEM/q#QUANTITY/s#SLOTS
```
| Part          | Required | Usage                                                                                                                                                                                                                                                                                                                                                  |
|---------------|----------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `ITEM`        | ✔       | Any item, with any [item data](https://github.com/CoolLord22/OtherDrops1.13/wiki/Items#item-data) (Ex: **`NETHER_STAR@~&dMining Enhancer`**, **`LEATHER_HELMET@RED`**), or a [saved or plugin item](https://github.com/CoolLord22/OtherDrops1.13/wiki/Items#saved--plugin-items) (**`OD_ITEM@key`**). The player's item must have everything you list. |
| `/q#QUANTITY` |          | How many to **remove**. Can be a range (**`/q#1-3`**, a random amount each time). Leave it out (or use **`/q#0`**) to require the item without removing it.                                                                                                                                                                                            |
| `/s#SLOTS`    |          | Only look in these inventory slots. Comma-separated, ranges allowed (**`/s#0-8,40`**). Leave it out to search the whole inventory - items are then taken from the **first** matching stacks, not necessarily the one in the player's hand. Use **`/s#40`** for the off hand.                                                                           |

| Slot                   | Location                            |
|------------------------|-------------------------------------|
| `0-8`                  | Hotbar                              |
| `9-35`                 | Main inventory                      |
| `36`, `37`, `38`, `39` | Boots, leggings, chestplate, helmet |
| `40`                   | Off hand                            |

```yaml
    STONE:
        # 10% iron normally
        - drop: RAW_IRON
          chance: 10%
        # 75% iron while carrying the Mining Enhancer (not consumed)
        - drop: RAW_IRON
          chance: 75%
          itemrequirement: "NETHER_STAR@~&dMining Enhancer"

    LODESTONE:
        # clicking a lodestone uses up 1 dungeon key from the hotbar
        - trigger: RIGHT_CLICK
          itemrequirement: OD_ITEM@dungeon_key/q#1/s#0-8
          commands: "/!$warp dungeon %p"
```
> The whole quantity must be in **one stack**. For **`/q#3`**, a stack of 3 or more passes, but two stacks of 2 don't.

> Items are only taken if the section actually **runs**. Nothing is taken if the chance roll or any condition fails, or if another section wins a weighted or UNIQUE pick. Items are taken at the moment of the event, even if the drop has a **`delay`**. See [Conditions that change things](https://github.com/CoolLord22/OtherDrops1.13/wiki/Drop-Selection#conditions-that-change-things).

> With several items in a list, the section passes if the player has **at least one** of them, and every listed item they have is removed.

<!-- REVIEW (CoolLord22): still open: ItemRequirementCheck passes if ANY listed item matches (OR) and removes every
     listed item it finds. The 3.2.7 notes described AND. Removal timing is now documented as intended. -->

# Location

### `world`
**Aliases:** `worlds` · **Exclude with:** `-name` or `worldexcept`

World name(s), case-sensitive.
```yaml
          world: [ANY, -world_nether]   # any world except world_nether
```

### `region`
**Aliases:** `regions` · **Exclude with:** `-name` or `regionexcept` · **Requires:** WorldGuard

The drop location must be inside **at least one** of the listed regions and outside **all** excluded ones. A list with only excluded regions means "anywhere except these".
```yaml
          region: [mine, -spawn]    # must be in 'mine' region, that does not overlap with 'spawn'
```

### `biome`
**Aliases:** `biomes`

Biome at the drop location. See **`known_lists/Biome.txt`** for valid names.
```yaml
          biome: [DESERT, BADLANDS]                   # either in desert or badlands
          biome: [-NETHER_WASTES, -CRIMSON_FOREST]    # any biome except nether waste and crimson forest
```

### `hookbiome`
**Aliases:** `hookbiomes`, `fishhookbiome`, `fishhookbiomes`

Biome where the **fishing bobber** is, rather than where the player stands. Only use this with **`FISH_CAUGHT`** and **`FISH_FAILED`**.
```yaml
    PLAYER:
        - trigger: FISH_CAUGHT
          hookbiome: [WARM_OCEAN, LUKEWARM_OCEAN]   # bobber was either in warm ocean or lukewarm ocean
          drop: TROPICAL_FISH
```

### `height`
Y coordinate of the drop location. Uses [comparisons](https://github.com/CoolLord22/OtherDrops1.13/wiki/Parameters#comparisons).
```yaml
          height: "<0"          # deepslate layers
          height: "60-80"
```

### `lightlevel`
Light level (0-15) at the drop location. Uses [comparisons](https://github.com/CoolLord22/OtherDrops1.13/wiki/Parameters#comparisons).
```yaml
          lightlevel: "<8"
```
> **How it's measured:** for air, glass, plants and other blocks light passes through, it's the light at the block itself. For solid blocks (which have no light inside them), it's the light on their **brightest open side** - so a block with a torch next to it counts as lit. It's the **combined** sky and block light, and sky light dims with the time of day: open sky reads about 15 at noon but about 4 at night. (The F3 screen shows sky light *before* that dimming, so it can say 15 while OtherDrops reads 4.)

### `distance`
The drop location must be **further** than this many blocks from a point, measured horizontally (X and Z; Y is ignored). The point defaults to **0, 0**.
```yaml
          distance: 5000               # more than 5000 blocks from 0,0
          distance: 1000@250;64;-300   # more than 1000 blocks from X=250, Z=-300
```
> The point is written as **`X;Y;Z`** (all three are required, Y is not used). The check applies in every world.

### `faces`
**Aliases:** `face`

The side of the block that was clicked: **`UP`**, **`DOWN`**, **`NORTH`**, **`SOUTH`**, **`EAST`**, **`WEST`**. Only useful with **`HIT`** and **`RIGHT_CLICK`**.
```yaml
          trigger: RIGHT_CLICK
          faces: UP
```

### `msir`
**Aliases:** `mobspawnerinradius`, `mobspawnerwithinradius`

A mob spawner (a regular spawner or, on 1.21+, a trial spawner) must be within this many blocks. Use **`msir.not`** (or `mobspawnerinradius.not`) to require that there is **no** spawner nearby.
```yaml
    ZOMBIE:
        - drop: DEFAULT
        # rare diamonds, but not from spawner farms  
        - msir.not: 16
          drop: DIAMOND
          chance: 1%      
```
> The search is a cube around the drop location, so large values get expensive quickly (a radius of 16 checks ~35,000 blocks every time). Keep it as small as you can. Only one of **`msir`** or **`msir.not`** can be used per section.

# Time & weather

### `time`
**Aliases:** `times`

Time of day in the world. Accepts names or a tick range (0-23999).

| Value               | Ticks                                |
|---------------------|--------------------------------------|
| **`DAY`**           | 0 – 11999                            |
| **`DUSK`**          | 12000 – 13799                        |
| **`NIGHT`**         | 13800 – 22199                        |
| **`DAWN`**          | 22200 – 23999                        |
| **`DARKNESS`**      | 12000 – 23999 (dusk, night and dawn) |
| ex. **`1000-5000`** | Any custom tick range                |

```yaml
          time: [DUSK, DAWN]           # during dusk or dawn 
          time: -DAY                   # any time except day
          time: [DARKNESS, -DUSK]      # night or dawn
          time: 18000-19000            # around midnight
```
> A list with only excluded times means "any time except these". Mixing both (like **`[DARKNESS, -DUSK]`**) is useful here because times overlap: **`DARKNESS`** includes **`DUSK`**.

### `weather`
Weather at the drop location. The biome matters: cold biomes (and high altitudes) snow instead of raining, and dry biomes never get rain or snow.

| Value         | Matches                                                                                      |
|---------------|----------------------------------------------------------------------------------------------|
| **`CLEAR`**   | Not raining, in a biome that can have weather                                                |
| **`RAIN`**    | Raining (not thundering)                                                                     |
| **`THUNDER`** | Thunderstorm (in cold biomes, a thunderstorm counts as **`SNOW`**)                           |
| **`SNOW`**    | Snowing (cold biomes or high up while it's raining elsewhere)                                |
| **`STORM`**   | **`RAIN`** or **`SNOW`**                                                                     |
| **`CLOUD`**   | Raining in the world, but in a dry biome where no rain falls (Ex: desert, savanna, badlands) |
| **`NONE`**    | A dry biome while it's not raining, or anywhere in the Nether or the End                     |

```yaml
          weather: [RAIN, THUNDER]
          weather: [CLEAR, NONE]       # not raining overhead, including deserts
```
> Rain, snow and dry biomes are worked out from the biome's own climate, so this also works for biomes added in newer Minecraft versions.

### `moonphase`
**Aliases:** `moon`, `moons`, `moonphases`

Phase of the moon. Values: **`FULL_MOON`**, **`WANING_GIBBOUS`**, **`LAST_QUARTER`**, **`WANING_CRESCENT`**, **`NEW_MOON`**, **`WAXING_CRESCENT`**, **`FIRST_QUARTER`**, **`WAXING_GIBBOUS`**, **`ANY`**.
```yaml
    PLAYER:
        - trigger: HIT
          tool: ANY_CREATURE
          moonphase: FULL_MOON
          time: NIGHT
          damage.victim: 2
          message.victim: "&cThe full moon makes monsters stronger..."
```
> This is worked out from the world's day count and does **not** check whether the moon is visible. Combine it with **`time: NIGHT`** if you only want it at night.

# Player

### `permissions`
**Aliases:** `permission` · **Exclude with:** `-name`, or `permissionsexcept` (alias `permissionexcept`)

The player must have **at least one** of the listed permissions and **none** of the excluded ones. Names are prefixed with **`otherdrops.custom.`** automatically. Start a name with **`!`** to use a full permission node instead.

| Config                            | Checks for                                                                                         |
|-----------------------------------|----------------------------------------------------------------------------------------------------|
| `permissions: vip`                | `otherdrops.custom.vip`                                                                            |
| `permissions: [hunter, fisher]`   | `otherdrops.custom.hunter` **or** `otherdrops.custom.fisher`                                       |
| `permissions: "!essentials.fly"`  | `essentials.fly`                                                                                   |
| `permissions: -banned`            | everyone **except** players with `otherdrops.custom.banned`                                        |
| `permissions: "-!essentials.fly"` | everyone **except** players with `essentials.fly` (same as `permissionsexcept: "!essentials.fly"`) |
| `permissions: [vip, -banned]`     | `otherdrops.custom.vip`, but not if they also have `otherdrops.custom.banned`                      |

```yaml
          permissions: [vip, mvp]
          permissionsexcept: noloot     # same as adding -noloot to the list above
```
> A list with only excluded permissions means "everyone except these".

> If the tool is a projectile, the player who shot it is checked. For anything else that isn't a player, the section never runs.


### `permissiongroups`
**Aliases:** `permissiongroup` · **Exclude with:** `-name`, or `permissiongroupsexcept` (alias `permissiongroupexcept`)

The player must be in **at least one** of the listed permission groups and **none** of the excluded ones. This checks for the **`group.<name>`** or **`groups.<name>`** permission that most permission plugins give group members.
```yaml
          permissiongroups: [builder, moderator]
          permissiongroups: -guest               # everyone except guests
```

### `player.sneaking`
**`true`** if the player must be sneaking, **`false`** if they must not be.
```yaml
          player.sneaking: true
```

### `potionrequirement`
Potion effects that must (or must not) be active.

| Key                                                        | Checks                                                             |
|------------------------------------------------------------|--------------------------------------------------------------------|
| **`potionrequirement`** / **`potionrequirement.attacker`** | The player or mob that caused the event                            |
| **`potionrequirement.victim`**                             | The target (the mob or player that was hit, killed, clicked, etc.) |

Each entry is **`EFFECT`** or **`EFFECT@LEVEL`**. Level uses [comparisons](https://github.com/CoolLord22/OtherDrops1.13/wiki/Parameters#comparisons) and defaults to any level. Put **`-`** in front to require that the effect is **not** active. **All** entries must pass. Valid effect names are in **`known_lists/PotionEffectType.txt`**.
```yaml
          # Strength I-III and not invisible
          potionrequirement: [STRENGTH@1-3, -INVISIBILITY]

          # victim has Slowness II or higher
          potionrequirement.victim: "SLOWNESS@>1"
```
> Levels are counted like in-game: **`STRENGTH@1`** is Strength I.


### `jobs`
**Requires:** [Jobs Reborn](https://www.spigotmc.org/resources/jobs-reborn.4216/)

The player's jobs and levels. Each entry is **`JOB`** or **`JOB@LEVEL`**. Level uses [comparisons](https://github.com/CoolLord22/OtherDrops1.13/wiki/Parameters#comparisons) and defaults to any level (the player just has to have joined the job). Put **`-`** in front to require that the player has **not** joined the job.
```yaml
          jobs: miner                    # has joined Miner
          jobs: "miner@>10"              # Miner above level 10
          jobs: ["miner@5-20", -digger]  # is a miner between 5-20 but not digger at same time
```
> Unlike most conditions, **every** entry in a **`jobs`** list must pass.

> On **`JOBS_LEVEL_UP`** and **`JOBS_EXP_GAIN`**, only the job from the event is checked, and it must be in the list. For example, **`jobs: miner`** on **`JOBS_LEVEL_UP`** only runs when the player levels up **Miner**.

# Target

### `placedby`
Whether the target block was placed by a player or generated naturally. Values: **`PLAYER`**, **`NATURAL`**.
```yaml
    DIAMOND_ORE:
        - placedby: NATURAL
          drop: DEFAULT
        - placedby: PLAYER
          drop: DIAMOND_ORE     # no fortune abuse
```
> Placement tracking started with OtherDrops **3.2.7**. Blocks placed before that count as **`NATURAL`**.

### `spawnedby`
How the target mob was spawned. Accepts any of Spigot's [SpawnReasons](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/CreatureSpawnEvent.SpawnReason.html) (also in **`known_lists/SpawnReason.txt`**). Some of the common ones:

| Reason             | How the mob appeared         |
|--------------------|------------------------------|
| **`NATURAL`**      | Normal world spawning        |
| **`SPAWNER`**      | A mob spawner                |
| **`SPAWNER_EGG`**  | A player used a spawn egg    |
| **`DISPENSE_EGG`** | A dispenser used a spawn egg |
| **`BREEDING`**     | Bred by a player             |
| **`COMMAND`**      | **`/summon`**                |
| **`CUSTOM`**       | Spawned by a plugin          |

```yaml
    ZOMBIE:
        - spawnedby: [-SPAWNER, -SPAWNER_EGG] # mob came from any source except spawner or egg
          drop: DEFAULT
        - spawnedby: SPAWNER                  # mob came from a spawner
          drop: NOTHING
```
> The spawn reason is stored on the mob, so it survives restarts. OtherDrops only records it while at least one drop section uses **`spawnedby`**, so mobs that spawned before that won't match any positive reason. **`/od id mob`** shows the stored reason for the mob you're looking at.

### `attackrange`
Distance between the attacker and the target, in **whole blocks, rounded down** (so 3.9 blocks counts as 3). Uses [comparisons](https://github.com/CoolLord22/OtherDrops1.13/wiki/Parameters#comparisons).
```yaml
    ZOMBIE:
        - tool: PROJECTILE_ARROW
          attackrange: ">30"
          drop: EXPERIENCE_BOTTLE
          message: "&aLong shot!"
```
> For projectiles, the distance is measured to whoever **shot** it, not to where the projectile landed. For projectiles fired by a dispenser, it's measured to the dispenser. Damage with no source, such as fall damage, counts as a range of 0.


# Cooldown
Limit how often a drop section can run.

| Key                                | Usage                                                                                                   |
|------------------------------------|---------------------------------------------------------------------------------------------------------|
| **`cooldown: name@seconds`**       | Per-player cooldown. Each player has their own timer.                                                   |
| **`globalcooldown: name@seconds`** | Server-wide cooldown. One timer shared by everyone.                                                     |
| **`cooldownmessage: text`**        | Sent to the player when a cooldown blocks the drop. **`%time`** is replaced with the seconds remaining. |

The **name** links cooldowns together: sections that use the same name share the same timer. If **`@seconds`** is left out, the cooldown is 2 seconds. Names can include [variables](https://github.com/CoolLord22/OtherDrops1.13/wiki/Actions#variables), for example **`globalcooldown: "boss_%loc.world@600"`** gives each world its own timer.
```yaml
          cooldown: dailychest@86400
          globalcooldown: bosskill@300
          cooldownmessage: "&cYou must wait %time seconds!"
```
Both can be used **in the same section**; the section then runs only when **both** timers have run out. For example, with **`cooldown: break@60`** and **`globalcooldown: serverbreak@30`**:
- Player 1 triggers the drop. Both cooldowns start.
- For 30 seconds, nobody can trigger it.
- After 30 seconds, Player 2 can trigger it (Player 1 still has 30 seconds left). The global cooldown starts again.
- After another 30 seconds, Player 1 can trigger it again, but Player 2 can't.

> Cooldowns in **separate** sections are independent: each section only checks its own. So a **`cooldown`** section and a **`globalcooldown`** section for the same target can each run while the other is still cooling down. Put both in one section to require both.

> **`cooldown`** is per player, so it's skipped when no player is involved (Ex: **`LEAF_DECAY`**). **`globalcooldown`** works for any trigger. Both are reset by **`/od reload`** and server restarts.

> A cooldown only starts if the section actually **runs**. It doesn't start if a condition fails or another section wins a weighted or UNIQUE pick, and it starts at the moment of the event even if the drop has a **`delay`**. If two sections share a cooldown name and both pass in the same event, only the first one runs. See [Conditions that change things](https://github.com/CoolLord22/OtherDrops1.13/wiki/Drop-Selection#conditions-that-change-things).

# Flags
**Aliases:** `flag`

Extra switches for a drop section. Several can be combined as a list: **`flags: [UNIQUE, WORLDGUARD_BUILD_PERMISSION]`**.

| Flag                                      | Usage                                                                                                                                                                                                                                            |
|-------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **`WORLDGUARD_BUILD_PERMISSION`**         | Only run if the player can build here according to WorldGuard. Can be turned on for every drop with **`enable_wg_matching`** ([Global Configuration](https://github.com/CoolLord22/OtherDrops1.13/wiki/Global-Configuration#region-protection)). |
| **`TOWNY_BUILD_PERMISSION`**              | Only run if the player can build here according to Towny.                                                                                                                                                                                        |
| **`GRIEFPREVENTION_BUILD_PERMISSION`**    | Only run if the player can build here according to GriefPrevention.                                                                                                                                                                              |
| **`IN_MOB_ARENA`**                        | Only run inside a running MobArena arena. Without this flag, drops **never** run inside running arenas.                                                                                                                                          |
| **`UNIQUE`**                              | Only one section can run. See [Drop Selection](https://github.com/CoolLord22/OtherDrops1.13/wiki/Drop-Selection#unique).                                                                                                                         |
| **`DROP_TO_INVENTORY`** (not a condition) | Put dropped items straight into the player's inventory. Items that don't fit fall on the ground.                                                                                                                                                 |