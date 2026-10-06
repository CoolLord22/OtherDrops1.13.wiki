A **trigger** decides *when* a drop section is checked. Set it with **`trigger:`** (aliases: **`triggers`**, **`trig`**). This page lists every trigger, what counts as its **target** (the key the drop section sits under) and its **tool** (what caused it).

On this page: [Default trigger](#default-trigger) · [Block & entity triggers](#block--entity-triggers) · [Player triggers](#player-triggers) · [Jobs Reborn triggers](#jobs-reborn-triggers) · [Examples](#examples)

```yaml
    OAK_LEAVES:
        - trigger: LEAF_DECAY
          drop: APPLE
          chance: 5%
```
Multiple triggers can be given as a list. The section is checked for **any** of them:
```yaml
          trigger: [BREAK, LEAF_DECAY]
```

# Default trigger
If a drop section has no **`trigger:`**, it uses **`BREAK`**. You can change this for a whole file in the **`defaults:`** section (see [Parameters](https://github.com/CoolLord22/OtherDrops1.13/wiki/Parameters#defaults)):
```yaml
defaults:
    trigger: RIGHT_CLICK
```
The **`SPECIAL_LEAFDECAY`** target is the exception: it defaults to **`LEAF_DECAY`**.

> In a [drop group](https://github.com/CoolLord22/OtherDrops1.13/wiki/Drop-Selection#drop-groups), **`trigger:`** must go on the group itself, not on the drops inside it.

# Block & entity triggers
| Trigger                    | Fires when                                                                     | Target                                               | Tool                                                                                 | Notes                                                                                                                                                                                                                                                                                              |
|----------------------------|--------------------------------------------------------------------------------|------------------------------------------------------|--------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **`BREAK`**                | A block is broken, a mob/player dies, or a vehicle is destroyed                | The block / mob or player / vehicle                  | The entity's item, the killing entity, projectile, explosion, or **`DAMAGE_`** cause | Also fires for blocks destroyed by explosions (if **`customdropsforexplosions`** is on), and for blocks washed away by water/lava (only if **`enableblockto`** is on). See [Global Configuration](https://github.com/CoolLord22/OtherDrops1.13/wiki/Global-Configuration).                         |
| **`HIT`**                  | A player left-clicks a block, or a mob/player takes damage                     | The block / mob / player                             | The entity's item, the attacking mob, projectile, or **`DAMAGE_`** cause             | Alias: **`LEFT_CLICK`**.  Fires on **every** left-click, so holding the button or clicking quickly can fire it several times in a row; add a short **[cooldown](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#cooldown)** if that matters.                                          |
| **`RIGHT_CLICK`**          | A player right-clicks a block or entity                                        | The block / entity                                   | The player's item                                                                    | Works with either hand.  (see **Hands** below). **`drop: DEFAULT`** drops nothing here, since right-clicking has no vanilla drop.                                                                                                                                                                  |
| **`PHYSICAL`**             | A player physically triggers a block by stepping on it                         | The block (pressure plate, tripwire, farmland, etc.) | The player's item                                                                    | Use this to react to pressure plates, tripwires, or trampled crops.                                                                                                                                                                                                                                |
| **`BLOCK_PLACE`**          | A player places a block                                                        | The placed block                                     | The player's item                                                                    | Alias: **`PLACE`**.                                                                                                                                                                                                                                                                                |
| **`BLOCK_GROW`**           | A plant grows (Ex: crops growing a stage, cactus or sugar cane growing taller) | The block it grew into                               | —                                                                                    | Alias: **`GROW`**.                                                                                                                                                                                                                                                                                 |
| **`LEAF_DECAY`**           | Leaves decay naturally                                                         | The leaves                                           | —                                                                                    | Default trigger for the **`SPECIAL_LEAFDECAY`** target.                                                                                                                                                                                                                                            |
| **`POWER_UP`**             | A block starts receiving a redstone signal                                     | The powered block                                    | —                                                                                    | With **`redstonewire_triggers_surrounding`** on (default), redstone wire also triggers the blocks around it.                                                                                                                                                                                       |
| **`POWER_DOWN`**           | A block stops receiving a redstone signal                                      | The block                                            | —                                                                                    | Same as `POWER_UP`.                                                                                                                                                                                                                                                                                |
| **`PROJECTILE_HIT_BLOCK`** | A projectile hits a block                                                      | The block that was hit                               | The projectile (Ex: **`PROJECTILE_ARROW`**)                                          | Conditions like **`lorename`**, **`permissions`** and **`loreline`** check the player who shot it.                                                                                                                                                                                                 |
| **`MOB_SPAWN`**            | A mob spawns                                                                   | The mob                                              | —                                                                                    | Use **[`spawnedby`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#spawnedby)** to filter by spawn reason. Stops when a world has more than **`custom_spawn_limit`** entities. Mobs spawned *by* OtherDrops don't re-trigger this (see **`spawntrigger_ignores_otherdrops_spawn`**). |

> **Clicking air:** **`HIT`** and **`RIGHT_CLICK`** also fire when a player clicks without reaching a block (Ex: a block further away than they can reach). The target is then the block they're **looking at**, up to 200 blocks away, or the block they're standing in if they're looking at the sky.

> **Hands:** Minecraft sends a right-click once for each hand. OtherDrops checks:
> - **one hand holding something:** only that hand (the empty one is ignored),
> - **both hands empty:** once, with an empty hand (**`tool: AIR`**),
> - **both hands holding something:** each hand separately. A section whose **`tool`** matches both items runs **twice**, once per hand.
>
> Keep this in mind for sections that take items (**`itemrequirement`**, **`consumetool`**): with matching items in both hands, they take from both.

# Player triggers
The target for these is required to be **`PLAYER`**.

| Trigger              | Fires when                                                                                                | Tool              | Notes                                                                                                                                                                                                                                                                                              |
|----------------------|-----------------------------------------------------------------------------------------------------------|-------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **`PLAYER_JOIN`**    | A player joins the server                                                                                 | —                 |                                                                                                                                                                                                                                                                                                    |
| **`PLAYER_RESPAWN`** | A player respawns                                                                                         | —                 | Always runs at least **1 tick** after the respawn (as if **`delay: 1`** were set), so items and effects are given to the respawned player.                                                                                                                                                         |
| **`PLAYER_MOVE`**    | A player moves                                                                                            | —                 | The target is the **block the player is standing on** (so use a block as the target, not `PLAYER`). ⚠️ This fires on *every* movement, including turning your head. Keep conditions simple and consider a **[`cooldown`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#cooldown)**. |
| **`CONSUME_ITEM`**   | A player finishes eating or drinking                                                                      | The item consumed | Alias: **`EAT`**, **`DRINK`**. Uses whichever hand the item was consumed from.                                                                                                                                                                                                                     |
| **`ITEM_DROP`**      | A player drops an item (Q key or dragging out of the inventory)                                           | The dropped item  | **`drop: DENY`** stops the item from being dropped.                                                                                                                                                                                                                                                |
| **`FISH_CAUGHT`**    | A player reels in a catch                                                                                 | The fishing rod   | The rod is found in either hand. Use **[`hookbiome`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#hookbiome)** to check where the bobber was.                                                                                                                                      |
| **`FISH_FAILED`**    | A fish bites but the player misses it: they reel in too late, or don't reel in at all before it gets away | The fishing rod   | Same as `FISH_CAUGHT`. Reeling in when nothing has bitten doesn't count.                                                                                                                                                                                                                           |

# Jobs Reborn triggers
These require [Jobs Reborn](https://www.spigotmc.org/resources/jobs-reborn.4216/). The target is required to be **`PLAYER`**.

| Trigger             | Fires when                    | Notes                                                                                                                    |
|---------------------|-------------------------------|--------------------------------------------------------------------------------------------------------------------------|
| **`JOBS_LEVEL_UP`** | A player levels up a job      | **[`jobs`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#jobs)** checks the job that levelled up.         |
| **`JOBS_EXP_GAIN`** | A player earns job experience | **[`jobs`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#jobs)** checks the job that gave the experience. |
| **`JOBS_PAYMENT`**  | A player is paid by a job     | **[`jobs`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#jobs)** checks the job that paid the player.     |

# Examples
Here are some examples for different triggers and how they can be used to achieve custom behavior. 
## Pressure plate reward
Stepping on a stone pressure plate gives a random reward, once per minute per player.
```yaml
    STONE_PRESSURE_PLATE:
        - trigger: PHYSICAL
          cooldown: plate@60
          drop: {DIAMOND, EMERALD, GOLD_INGOT}
          message: "&aYou found a hidden reward!"
          cooldownmessage: "You must wait %time seconds before getting rewarded again!"
```

## Welcome kit
Players with the `otherdrops.custom.newbie` permission get a starter kit 3 seconds after they join.
```yaml
    PLAYER:
        - trigger: PLAYER_JOIN
          delay: 60 # measured in ticks (3 seconds * 20)
          permissions: newbie
          commands: "/!$kit starter %p"
          message: "&6Welcome to the server, %p!"
```

## No dropping lore-having swords
A sword containing "&7Soulbound" as a lore line cannot be dropped.
```yaml
    PLAYER:
        - trigger: ITEM_DROP
          tool: ANY_SWORD
          loreline: "&7Soulbound"
          drop: DENY
          message: "&cSoulbound items can't be dropped!"
```
<img src="soulbound_swords.png" alt="Soulbound swords"/>

## Lucky harvest
Fully grown wheat has a 1% chance to also give a golden carrot when broken.
```yaml
    "WHEAT@[age=7]":
        - drop: [DEFAULT, GOLDEN_CARROT]
          chance: 1%
```

## Fishing in the ocean
```yaml
    PLAYER:
        - trigger: FISH_CAUGHT
          hookbiome: [OCEAN, DEEP_OCEAN, WARM_OCEAN]
          drop: PRISMARINE_SHARD
          chance: 10%
```
