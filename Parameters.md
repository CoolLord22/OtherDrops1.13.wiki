# Drop Conditions
Ways to restrict how a drop is triggered. Multiple values can be applied for a single condition using brackets and commas.
Negative conditions can be made by using a minus symbol before. _(Ex: `tool: [ANY_SWORD, -STONE_SWORD]`)_

## Event Restrictions
**`trigger:`**
> (alias: **`trig:`**) determines the event by which the drop is triggered.
If using a [drop group](https://github.com/CoolLord22/OtherDrops1.13/wiki/Drop-Groups), the trigger must be placed **outside** the drop group. _(This is the only parameter not allowed inside a drop group)_

<details>
<summary>List of all valid triggers</summary>

<!--StartFragment-->
Trigger | Event Details
-- | --
`BREAK` | Triggers when a block breaks or an entity is destroyed. _(This is the default action trigger and doesn't need to be specified)_
`LEFT_CLICK` | Triggers when you left-click a block/entity.
`RIGHT_CLICK` | Triggers when you right-click a block/entity.
`LEAF_DECAY` | Triggers when a LEAVES block decays naturally.
`FISH_CAUGHT` | Triggers when a player catches a fish (you must specify "PLAYER" as the object)
`FISH_FAILED` | Triggers when player finishes fishing with no catch
`MOB_SPAWN` | Triggers when a mob spawns
`HIT` | Triggers when the target is hit
`BLOCK_PLACE` | Triggers when a block is placed
`POWER_UP` | Triggers when a block receives a redstone signal
`POWER_DOWN` | Triggers when a block loses a redstone signal
`PLAYER_MOVE` | Triggers when a player moves over a specified block type (Warning - Don't overuse this)
`PLAYER_JOIN` | Triggers when a player joins the server
`PLAYER_RESPAWN` | Triggers when a player re-spawns
`CONSUME_ITEM` | Triggers when a player eats or drinks an item ("PLAYER" is the object; the fooditem is the tool)
`BLOCK_GROW` | Triggers when a block(Plants) grow a stage
`PROJECTILE_HIT_BLOCK` | Triggers when a projectile hits a block
`ITEM_DROP` | Triggers when a player drops an item ("PLAYER" is the object; the dropped item<sup>[[1]](#fn1 "Footnote 1")</sup> is the tool)
`JOBS_LEVEL_UP` | Triggers when player levelup his job
`JOBS_PAYMENT` | Triggers when player get money from his job
`JOBS_EXP_GAIN` | Triggers when player get exp from his job
<!--EndFragment-->

</details>

> You may specify multiples triggers using square brackets _(ex: **`trigger: [BREAK, LEAF_DECAY]`**)_. In this example, it will trigger if the block was detroyed or it decayed naturally.

## Item Restrictions
**`tool:`**
> The drop will trigger only if the player is using the specified tool(s)<sup>[[1]](#fn1 "Footnote 1")</sup>.

**`lorename:`**  
> The drop can only be triggered if the player is using an item with the specific name. (Ex. **`lorename: SuperShovel`**) Can be combined with a tool parameter to require a specific tool with that name. Supports colors (eg. &a, etc) but you need to surround the name in quotes (eg. **`lorename: "&aSuperShovel"`**).

**`itemrequirement:`**
> The drop will only trigger if the player has the specified item(s)<sup>[[1]](#fn1 "Footnote 1")</sup> in their inventory. _(**`itemrequirement: ITEM/q#QUANTITY`** or **`itemrequirement: ITEM/q#MIN_QT-MAX_QT`**)_ The specified quantity is subsequently **removed** from the player's inventory. Can be set to `0` to not remove the item, but still require it in the inventory.

## World Restrictions
**`world:`**
> World(s) in which this drop can trigger. (Negative matches allowed)

**`region:`**  
> Worldguard region(s) in which this drop can trigger. (Negative matches allowed)

**`biome:`**  
> Biomes in which this drop can trigger. (Negative matches allowed)

**`time:`**
> The drops can only trigger during the specified time of day (**`DAY/NIGHT/DUSK/DAWN/DARKNESS`** _(`DARKNESS` is anything except DAY)_). (Negative matches allowed)

**`weather:`**
> The drops can only trigger during the specified weather condition(s) (**`RAIN/SNOW/THUNDER/CLEAR/CLOUD/STORM`**).

**`height:`**  
> The drop can only be triggered at the specified **y** coordinate. (Ex: (quotes are required) **`<15`**, **`>64`**, **`=30`**)

**`lightlevel:`**  
> The drop can only be triggered at the specified **light level** (0-15). (Ex: (quotes are required) **`<7`**, **`>7`**, **`=15`**)

## Player Restrictions
**`permissions:`**  
> The drop will only trigger for players with the specified permission(s). (Negative matches allowed)
>> Example: **`permissions: [hunter, fisher]`** would trigger only for players with one or both of the permissions nodes **`[otherdrops.custom.hunter]`** or **`[otherdrops.custom.hunter]`**.

**`player.sneaking:`**
> Look if the player is sneaking or not (accepted values: **`true/false`**).

**`jobs:`**
> Look if the player have a job or not (negative matches allowed).
>> Example: **`jobs: [miner, fisher]`** would trigger only for players with one or both of the jobs **`[miner]`** or **`[fisher]`**

## Mob Spawner Restrictions
**`msir:`**  
> The drop will only trigger if there is a mob spawner within the specified range. (Ex: **`msir: 15`**)

**`msir.not:`**
> The drop will only trigger if there is a **not** mob spawner within the specified range. (Ex: **`msir.not: 15`**)

## Cooldown Restriction
  - **`globalcooldown:`**
  - **`cooldown:`**
  - **`cooldownmessage:`**

> Limit how often a drop can be triggered by the player by adding a cooldown _(in seconds)_ with **`cooldown: name_of_cooldown@time`** and you can send a message with the time remaining by using the **`cooldownmessage: You have to wait %time seconds!`**  
>> Using **`globalcooldown`** means the drop can only be triggered every x seconds by the entire server.
>>> The global and player cooldowns can be used at the same time! See example posted below:

>>> - player1 triggers the drop, both cooldowns are initiated 
>>> - neither player can trigger for at least 30 seconds  
>>> - after 30sec player1 can't trigger, but player2 can. Both his and server cooldowns start again  
>>> - neither player can trigger for next 30 seconds
>>> - after those 30 seconds (his minute is now over) player1 can now trigger, but 2 can't
```yaml
cooldown: break@60 # allow the player to run the drop every 60 seconds
globalcooldown: serverbreak@30 # allow the server to trigger the drop every 30
cooldownmessage: You must wait %time seconds before breaking this! # message sent for any cooldown 
```

## Miscellaneous Restrictions
**`placedby:`**  
> The drop can only be triggered if the block target was either naturally occurring or placed by a player (accepted values: **`PLAYER/NATURAL`**). (Negative matches allowed)

**`spawnedby:`**  
> The drop can only be triggered if the mob target was spawned by a specific reason. (Ex: **`spawnedby: SPAWN_EGG`**) Accepts all of Spigot's [SpawnReasons](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/CreatureSpawnEvent.SpawnReason.html)

**`attackrange:`**  
> The drop can only be triggered at the specified **attack range**. (Ex: (quotes are required) **`<4`**, **`>2`**, **`=3`**)

**`faces:`**  
> If the trigger is **`LEFT_CLICK`** or **`RIGHT_CLICK`**, this parameter restricts the trigger to a certain side of the block (**`UP/DOWN/NORTH/SOUTH/WEST/EAST`**). (Negative matches allowed)

**`flags:`**
> Different restrictions/actions for drops. Supports multiple flags in list format. Ex `flags: [UNIQUE, DROP_TO_INVENTORY]`
> <!--StartFragment-->
> Flag| Usage
> -- | --
> **`UNIQUE`** | Prevents further drop event processing for the current object once this drop event processes successfully. This can also be used to restrict to 1 drop group. 
> **`WORLDGUARD_BUILD_PERMISSION`** | Prevents the drop from occurring if the player fails WorldGuard build permissions.
> **`TOWNY_BUILD_PERMISSION`** | Prevents the drop from occurring if the player fails Towny build permissions.
> **`GRIEFPREVENTION_BUILD_PERMISSION`** | Prevents the drop from occurring if the player fails GriefPrevention build permissions.
> **`IN_MOB_ARENA`** | Prevents the drop from occurring if the player is not in a MobArena.
> **`DROP_TO_INVENTORY`** | Items from this drop are directly placed into the player's inventory
> <!--EndFragment-->


# Drop Actions
Events that can be added onto a drop to enhance it.

**`damage.(victim/attacker/world/server/radius):`**  
> Inflict damage on the player ignoring his armor. The value is calculated in amount of half hearts.  
Radius damage is from the **`otherdrops-config.yml`** 

**`fortune_enhance:`**
> Allows the drop to be affected by fortune enchant (following vanilla behavior). Can be defined in the default section, and can be overridden on specific drops (accepted values: **`true/false`**). See footnote<sup>[[2]](#fn2 "Footnote 2")</sup> for how fortune impacts the drop.

**`damagetool:`**
> Remove the specified durability on the item. (Random amount between 2 values can be defined with **`<1-5>`**) Respects unbreaking enchant!

**`fixtool:`**
> Repair the specified durability on the item. (Random amount between 2 values can be defined with **`<1-5>`**)

**`consumetool:`**
> Take the specified quantity of the tools. (Random amount between 2 values can be defined with **`<1-5>`**)

**`growtool:`**
> Add the specified quantity of the tools. Ignored if consumetool is present.  
(Random amount between 2 values can be defined with **`<1-5>`**)

**`replacetool:`**
> Replace the tool held by the specified item<sup>[[1]](#fn1 "Footnote 1")</sup>. 

**`potioneffects.`(`victim/attacker/world/server`)`:`**
> Apply potion effect on the specified target. **`EFFECT_NAME@DURATION@POTION_LEVEL`**

**`message:`**
> Send a message to the player when the drop occur. (More details below on [Message Action](https://github.com/CoolLord22/OtherDrops1.13/wiki/Parameters#message-action))

**`commands:`**
> Define a command which will be executed when the drop occurs. (More details below on [Command Action](https://github.com/CoolLord22/OtherDrops1.13/wiki/Parameters#command-action))

## Message Action

### Variables

<!--StartFragment-->
Action | Usage
-- | --
**`message:`** | Send a message to the player who triggered the action (alias: **`message.attacker:`**).  
**`message.victim:`** | Send a message to the killed or interacted player.  
**`message.world:`** | Send a message to all player in the world where the event occurred.  
**`message.server:`** | Send a message to all online players.  
**`message.radius@RADIUS:`** | Send a message to all players in the specified radius.
<!--EndFragment-->

### Supported Placeholders

<!--StartFragment-->
Placeholder | Usage
-- | --
**`%loc.x`** | Display the X coordinate of the player/drop.  
**`%loc.y`** | Display the Y coordinate of the player/drop.  
**`%loc.z`** | Display the Z coordinate of the player/drop.  
**`%loc.world`** | Display the world of the player/drop.  
**`%date`** | Display the date (take the format from **`otherdrops-config.yml`**).  
**`%time`** | Display the time (take the format from **`otherdrops-config.yml`**).  
**`%displayname`** | Show the custime name of the tool or the mob.  
**`%deathmessage`** | Show the death message for the tool or mob used.  
**`%t`** | Display the name of the used tool.  
**`%q`** | Display the quantity of the drop.  
**`%p`** | Display the player who's attacking or broking the block.  
**`%v`** | Display the victim or the block broken.  
**`%uuid`** | Display the victim entity's UUID.  
<!--EndFragment-->

## Command Action

### Supported Placeholders

All placeholders from messages also work for commands.

### Prefixes
Prefix that should be added before the command. Usage: **`command: <prefix><command>`**
<!--StartFragment-->
Prefix | Usage
-- | --
`/` | Force player to execute command, and send command feedback to player.  
`/!` | Force player to execute command, and send command feedback to console.  
`/*` | Force player to execute command (ignores any permission requirements) and send feedback to player.  
`/!*` | Force player to execute command (ignores any permission requirements) and send feedback to console.
`/$` | Execute command from console and send command feedback to the player.  
`/!$` | Execute command from console and send command feedback to it it.
<!--EndFragment-->

Example:
```/!$case givekey %p premium 1```
***
<a name="fn1"><sup>1</sup></a> All items allow for enchantment, custom name, and lore line specifications. `ITEM_MATERIAL@!ENCHANTMENT1#LEVEL!ENCHANTMENT2#LEVEL!~CustomName;lore line1;lore line2` See [FAQs](https://github.com/CoolLord22/OtherDrops1.13/wiki/Frequently-Asked-Questions-(FAQ)#q-can-i-use-enchantments-on-my-tooldropped-items) for more info.

<a name="fn2"><sup>2</sup></a> Fortune enchant enhances drop quantities for each increasing level. ![image](https://github.com/CoolLord22/OtherDrops1.13/assets/16751239/1ead8bb8-b8c8-4129-8f25-50083ec3a284)
