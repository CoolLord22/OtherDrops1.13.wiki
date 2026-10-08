**Actions** decide *what happens* when a drop section runs: items or mobs appear, messages are sent, commands run, effects are applied, and so on. Every action is optional and independent. A section doesn't need a **`drop:`** at all; for example, a section with only **`message:`** just sends a message. See [Parameters](https://github.com/CoolLord22/OtherDrops1.13/wiki/Parameters) for how a section is processed.

On this page: [Drop actions](#drop-actions) · [Tool actions](#tool-actions) · [Block actions](#block-actions) · [Message actions](#message-actions) · [Command actions](#command-actions) · [Player & mob actions](#player--mob-actions) · [Sound & visual actions](#sound--visual-actions) · [Timing](#timing) · [Variables](#variables) · [Targets](#targets)

# Drop actions
**`drop:`** decides what appears when the section runs. Below are all the kinds of things it can drop, then how to control the amount, the chance and where they appear.

## What to drop

### Items
Any item (see [Items](https://github.com/CoolLord22/OtherDrops1.13/wiki/Items)). Blocks drop as their item: **`drop: STONE`** drops a stone item. Enchantments, display name, lore, potion effects and more can be added (see [Item data](https://github.com/CoolLord22/OtherDrops1.13/wiki/Items#item-data)). Saved and custom items from other plugins work too (see [Saved & plugin items](https://github.com/CoolLord22/OtherDrops1.13/wiki/Items#saved--plugin-items)).
```yaml
          drop: DIAMOND
          drop: DIAMOND_SWORD@!sharpness#5~&bExcalibur;&7Legendary
          drop: OD_ITEM@greatsword
          drop: MYTHIC_ITEM@SkeletonKingSword
          drop: NAMESPACE_ITEM@customrecipes:customlock
```

### Mobs and vehicles
Any mob from [Mobs](https://github.com/CoolLord22/OtherDrops1.13/wiki/Mobs), including [mob data](https://github.com/CoolLord22/OtherDrops1.13/wiki/Mobs#mob-data) such as a baby, a name or equipment. MythicMobs work here as well.
```yaml
          drop: ZOMBIE
          drop: MYTHIC_MOB@SkeletalKnight
          drop: VEHICLE_MINECART      # spawns a minecart (plain MINECART drops the item)
```
> Vehicles need the **`VEHICLE_`** prefix to be spawned; see [Mobs → Vehicles](https://github.com/CoolLord22/OtherDrops1.13/wiki/Mobs#vehicles).

### Special drops

| Value                      | Drops                                                                                                                                                                                                                                                                                   |
|----------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **`DEFAULT`**              | The normal vanilla drop. Combine it with other drops to *add* to the vanilla drop: **`drop: [DEFAULT, DIAMOND]`**                                                                                                                                                                       |
| **`NOTHING`**              | Nothing (removes the vanilla drop)                                                                                                                                                                                                                                                      |
| **`DENY`**                 | Cancels the event entirely: the block isn't broken, the item isn't dropped, the mob isn't hurt, etc.                                                                                                                                                                                    |
| **`THIS`** (or **`SELF`**) | The target itself, as the item you'd get with pick-block (Ex: redstone dust gives **`REDSTONE`**, a wall sign gives the sign, carrots give **`CARROT`**). Spawners and trial spawners keep their mob, and beehives and bee nests keep their bees and honey level, like with Silk Touch. |
| **`CONTENTS`**             | The contents of the target (a chest's items, a mob's equipment, etc.). See [filtering with `drops.keep` / `drops.remove`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Drop-Selection#content-filter).                                                                             |
| **`XP`**                   | Experience orbs (use **`quantity:`** for the amount of XP). XP is added **on top of** the vanilla drop unless **`xp_overrides_default: true`** ([Global Configuration](https://github.com/CoolLord22/OtherDrops1.13/wiki/Global-Configuration#drops)).                                  |
| **`MONEY`**                | Money, given straight to the player (requires Vault; use **`quantity:`** for the amount). See also the [money](#money) action.                                                                                                                                                          |

> By default, a custom drop **replaces** the vanilla drop. Use **`DEFAULT`** to keep it, or see [Override defaults](https://github.com/CoolLord22/OtherDrops1.13/wiki/Global-Configuration#override-defaults).

### Lists and groups

| Value                                   | Drops                                                                                                                                                                                                              |
|-----------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **`[A, B, C]`**                         | **All** of the listed drops                                                                                                                                                                                        |
| **`{A, B, C}`**                         | **One** of the listed drops, picked at random. If the pick is **`DEFAULT`**, or nothing is picked (shorthand chances under 100%), the vanilla drop happens. Add **`NOTHING`** as an entry to drop nothing instead. |
| **`ANY_SWORD`**                         | One random item from a [group](https://github.com/CoolLord22/OtherDrops1.13/wiki/Targets-and-Tools#groups)                                                                                                         |
| **`EVERY_SWORD`** (or **`^ANY_SWORD`**) | Every item in a group                                                                                                                                                                                              |

```yaml
          drop: [COAL, IRON_INGOT, GOLD_INGOT]   # all three
          drop: {COAL, IRON_INGOT, GOLD_INGOT}   # one of the three
```
> **Don't put quotes around a whole list.** **`[ ]`** and **`{ }`** are YAML lists here; in quotes they become a single name and the drop fails. Quote the **entries** inside instead when they need it: **`drop: {"DIAMOND_SWORD@sharpness#5~&bExcalibur", EMERALD}`**.

## How many and how likely

### `quantity`
How many to drop. A number or a range (a random amount each time).
```yaml
        - drop: GOLD_NUGGET
          quantity: 2-6

        - drop: XP
          quantity: 10
```
> **`quantity`** repeats the whole drop. With a list, the list is repeated: **`drop: [COAL, IRON_INGOT]`** with **`quantity: 2`** gives 2 coal and 2 iron, and **`drop: {COAL, IRON_INGOT}`** with **`quantity: 3`** makes 3 separate random picks.

### `chance`
The chance that the section runs at all. See [chance](https://github.com/CoolLord22/OtherDrops1.13/wiki/Drop-Selection#chance).
```yaml
        - drop: DIAMOND
          chance: 5%
          message: "&bYou found a diamond!"    # only sent when the diamond drops
```

### Shorthand: `DROPPING/QUANTITY/CHANCE`
Inside **`drop:`** you can also give an amount and a chance for each individual drop, separated by **`/`**. This is mainly useful **inside lists**, where each entry needs its own amount or chance:
```yaml
          drop: [COAL/2, IRON_INGOT/1/25%]         # 2 coal, plus a 25% chance of an iron ingot
          drop: {DIAMOND/1/10%, EMERALD/1/30%}     # 10% diamond, 30% emerald, 60% the vanilla drop
```
For a single drop, prefer **`quantity:`** and **`chance:`**. They're easier to read. If you do combine them with the shorthand, this is how they work together: **`quantity:`** repeats the drop, and each repeat rolls the shorthand chance on its own (in lists too).

| You write                                                | Result                                                                              |
|----------------------------------------------------------|-------------------------------------------------------------------------------------|
| **`drop: DIAMOND`** + **`quantity: 3`**                  | 3 diamonds                                                                          |
| **`drop: DIAMOND/2`** + **`quantity: 3`**                | **6** diamonds: the shorthand amount is dropped 3 times                             |
| **`drop: DIAMOND/2/25%`** + **`quantity: 3`**            | **3 separate** 25% rolls, each worth 2 diamonds (0, 2, 4 or 6 in total)             |
| **`drop: DIAMOND/6/25%`**                                | **One** 25% roll: 6 diamonds or none. Use this for all-or-nothing.                  |
| **`drop: [COAL, IRON_INGOT/1/25%]`** + **`quantity: 5`** | 5 coal, and a **separate** 25% roll for iron on each of the 5 repeats (0 to 5 iron) |

**Shorthand chance vs. `chance:`** — the section only counts as having run if **something** dropped. If every shorthand roll fails (for a single drop, or for every entry in a list), the whole section is skipped, just like a failed **`chance:`**: no messages, commands or other actions, and the vanilla drop is kept. The difference is *when* it's rolled:

- **`chance:`** is rolled **first**, before anything else. A failed roll costs nothing.
- The **shorthand chance** is rolled only when the section **runs**: after [weight / UNIQUE](https://github.com/CoolLord22/OtherDrops1.13/wiki/Drop-Selection#weight) picked it, after any **`delay`**, and after **`itemrequirement`** items were taken and cooldowns started. A failed roll can still cost the player those, and a weighted pick can land on a section that then drops nothing.

> In a **`{ }`** list, shorthand chances act as weights. If they add up to less than 100%, the rest of the time nothing is picked and the **vanilla drop** happens (to drop nothing instead, add **`NOTHING`** with the remaining chance: **`{DIAMOND/1/10%, EMERALD/1/30%, NOTHING/1/60%}`**). If they add up to more, each is picked in proportion. With no chances, every entry is equally likely.

## Where and how it drops

### `fortune_enhance`
**`true`** to let the Fortune enchantment increase the quantity, following vanilla's rules. Can also be set in the **`defaults:`** section and overridden per section.
```yaml
    STONE:
        - drop: LAPIS_LAZULI
          tool: ANY_PICKAXE
          chance: 50%
          fortune_enhance: true
```
<details>
<summary>How Fortune changes the quantity</summary>

![Fortune drop multipliers](https://github.com/CoolLord22/OtherDrops1.13/assets/16751239/1ead8bb8-b8c8-4129-8f25-50083ec3a284)
</details>

### `dropspread`
**`true`** drops items one by one (scattered, like lapis from lapis ore). **`false`** drops them as a single stack. A chance (Ex: **`50%`**) decides randomly each time. Defaults to **`default_dropspread`** in the [Global Configuration](https://github.com/CoolLord22/OtherDrops1.13/wiki/Global-Configuration#drops).

> **`dropspread`** only decides whether **one** drop's stack is split up. **`quantity:`** repeats the whole drop, so each repeat is already a separate item on the ground, whatever **`dropspread`** says.

### `loc-offset`
**Alias:** `offsetloc`

Moves where the drop appears, as **`X/Y/Z`** blocks from the normal location.
```yaml
        - drop: ZOMBIE
          loc-offset: 0/5/0      # spawns the zombie 5 blocks up
```

### `loc-randomise`
**Alias:** `randomiseloc`

Moves the drop a random amount, up to **`X/Y/Z`** blocks in each direction.
```yaml
        - drop: EXPERIENCE_BOTTLE
          quantity: 5
          loc-randomise: 3/0/3
```

### `flags: [DROP_TO_INVENTORY]`
Puts dropped items straight into the player's inventory instead of on the ground. Items that don't fit fall on the ground. See [Flags](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#flags).

# Tool actions
These change the tool the player used: the item in whichever hand they used (main or off hand).

| Key                     | Usage                                                                                                                                                                                                                                                                                                                                                                                    |
|-------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **`damagetool: N`**     | Removes **N** durability. Respects Unbreaking. The tool breaks when its durability runs out.                                                                                                                                                                                                                                                                                             |
| **`fixtool: N`**        | Repairs **N** durability, up to full. Ignored if **`damagetool`** is set.                                                                                                                                                                                                                                                                                                                |
| **`consumetool: N`**    | Takes **N** from the stack (Ex: uses up 1 from a stack of bones).                                                                                                                                                                                                                                                                                                                        |
| **`growtool: N`**       | Adds **N** to the stack. Ignored if **`consumetool`** is set.                                                                                                                                                                                                                                                                                                                            |
| **`replacetool: ITEM`** | Replaces the tool with another item. Add **`/q#N`** for a quantity (range allowed). Accepts normal items with enchantments/name/lore and [saved and plugin items](https://github.com/CoolLord22/OtherDrops1.13/wiki/Items#saved--plugin-items) (**`OD_ITEM@`**, **`MYTHIC_ITEM@`**, **`NAMESPACE_ITEM@`**). The replacement is a brand new item: nothing carries over from the old tool. |

Any number from **N** can be a range (**`1-5`**) for a random amount.

```yaml
    PIG:
      # Use consumetool + drop to take bucket and drop milk
      - trigger: RIGHT_CLICK
        tool: BUCKET
        consumetool: 1
        drop: MILK_BUCKET
      # Use replacetool to swap bucket with milk
      - trigger: RIGHT_CLICK
        tool: BUCKET
        replacetool: MILK_BUCKET
    STONE:
      # Golden pickaxe prevents cobblestone drop
      - tool: GOLDEN_PICKAXE
        drop: STONE
        damagetool: 1 # keep damaging by 1 until no durability
        replacetool: OD_ITEM@cracked_pickaxe # once it breaks
```

**Combining them:**

| You set                               | Result                                                                                                                     |
|---------------------------------------|----------------------------------------------------------------------------------------------------------------------------|
| **`damagetool`**                      | Damaged; removed when it breaks                                                                                            |
| **`consumetool`**                     | Takes N each time; removed when the stack is used up                                                                       |
| **`replacetool`**                     | Replaced every time                                                                                                        |
| **`damagetool`** + **`replacetool`**  | Damaged; replaced (instead of removed) when it breaks                                                                      |
| **`consumetool`** + **`replacetool`** | Takes N; replaced when the stack is used up (Ex: a single water bucket → empty bucket)                                     |
| **`damagetool`** + **`consumetool`**  | For sections whose **`tool:`** accepts both kinds of item: tools with durability are damaged, stackable items are consumed |

> Unbreakable tools never take damage, and tools without durability ignore **`damagetool`** / **`fixtool`**.

> **Vanilla tool damage:** when a section replaces the vanilla drop, vanilla doesn't damage the tool, so **`damagetool`** is the only damage (if it isn't set, OtherDrops applies the usual 1 damage itself). When a section **doesn't** replace the vanilla drop (no **`drop:`**, or **`drop: DEFAULT`**), vanilla's normal damage happens **as well**. For example, **`damagetool: 5`** then costs 6 per block, and a tool replaced on that break starts with 1 damage.

> On the **`ITEM_DROP`** trigger, any tool action takes exactly **one** of the dropped item instead.

<!-- REVIEW (CoolLord22): ITEM_DROP: DropRunner.run() reduces the dropped stack by exactly 1 whenever any ToolDamage is set
     (consumetool: 3 still takes 1) and skips normal tool damage. Documented as-is; change the note if you make it
     respect the configured consumetool amount. -->

# Block actions

### `replacementblock`
**Aliases:** `replaceblock`, `replace`

Turns the target block into another block after the drop. Add a [block state](https://github.com/CoolLord22/OtherDrops1.13/wiki/Blocks#block-states) to set things like a crop's growth stage or a cauldron's level.
```yaml
    "WHEAT@[age=7]":                   # right-click with a hoe to harvest and replant
      - trigger: RIGHT_CLICK
        tool: ANY_HOE
        drop: [WHEAT, WHEAT_SEEDS/0-2]
        replacementblock: "WHEAT@[age=0]"
        damagetool: 1
    DIAMOND_ORE:
      - drop: DIAMOND
        replacementblock: STONE
```
> A fuller crop-harvesting example can be found at [Blocks](https://github.com/CoolLord22/OtherDrops1.13/wiki/Blocks#example-harvesting-crops-with-a-hoe).


> **Timing:** on **`BREAK`** and **`BLOCK_PLACE`**, the new block is set **one tick later**, once Minecraft has finished breaking or placing. A placement still goes ahead (it's never undone); the placed block is then replaced. **`loc-offset`** doesn't move the replacement - it always replaces the target block.

> Only blocks are allowed unless **`allow_any_replacementblock`** is turned on in the [Global Configuration](https://github.com/CoolLord22/OtherDrops1.13/wiki/Global-Configuration#drops).

# Message actions

### `message`
**Alias:** `messages`

Sends a chat message. Supports **`&`** color codes and [variables](#variables). With a list, one line is picked at random each time.
```yaml
          message: "&aYou found a diamond, %p!"
          message:
            - "&7Lucky!"
            - "&7Nice find!"
            - "&7The cave provides."
```

| Key                  | Sent to                                                                                                                                                           |
|----------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **`message`**        | The player who caused the event (alias: **`message.attacker`**)                                                                                                   |
| **`message.victim`** | The target, if it's a player                                                                                                                                      |
| **`message.radius`** | Every player within **`action_radius`** blocks (see [Global Configuration](https://github.com/CoolLord22/OtherDrops1.13/wiki/Global-Configuration#miscellaneous)) |
| **`message.world`**  | Every player in the same world                                                                                                                                    |
| **`message.server`** | Every player on the server (aliases: **`message.global`**, **`message.all`**)                                                                                     |

> Underscores in messages become spaces (**`Hello_world`** → **`Hello world`**). Use **`&_`** for a real underscore, and **`&&`** for a literal **`&`**.

### Titles & boss bars
Show a title on screen and/or a boss bar at the top of the screen.
```yaml
    ANY_BLOCK:
        - trigger: RIGHT_CLICK
          tool: STICK
          title:
            title: "&aWelcome, %p"
            subtitle: "&7to the mines"
            fadein: 10
            stay: 70
            fadeout: 20
            sendto: ATTACKER
          bossbar:
            message: "&cBoss incoming!"
            color: RED
            style: SEGMENTED_20
            progress: 0.5
            time: 10
            sendto: WORLD
```

| Key                                                         | Default      | Usage                                                                                               |
|-------------------------------------------------------------|--------------|-----------------------------------------------------------------------------------------------------|
| **`title.title`** / **`title.subtitle`**                    | (empty)      | Title and subtitle text                                                                             |
| **`title.fadein`** / **`title.stay`** / **`title.fadeout`** | 10 / 70 / 20 | Times in **ticks** (20 ticks = 1 second)                                                            |
| **`bossbar.message`**                                       | (empty)      | Boss bar text                                                                                       |
| **`bossbar.color`**                                         | `RED`        | One of Spigot's [BarColors](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/boss/BarColor.html) |
| **`bossbar.style`**                                         | `SOLID`      | One of Spigot's [BarStyles](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/boss/BarStyle.html) |
| **`bossbar.progress`**                                      | `1.0`        | How full the bar is, from **`0.0`** to **`1.0`**                                                    |
| **`bossbar.time`**                                          | `10`         | How long the bar is shown, in seconds                                                               |
| **`sendto`**                                                | `ATTACKER`   | **`ATTACKER`**, **`VICTIM`**, **`RADIUS`**, **`WORLD`** or **`SERVER`**                             |

> Both support color codes and [variables](#variables).

> If a section has both a title and a boss bar with different **`sendto`** values, **both** are sent to the widest of the two (Ex: **`ATTACKER`** + **`WORLD`** → both go to the whole world).

> Action bar messages (**`actionbar:`**) are temporarily unavailable. They're ignored with a warning in console.

# Command actions

### `commands`
**Alias:** `command`

Runs one or more commands. [Variables](#variables) work in commands too. Add a prefix to choose who runs the command and who sees the output:

| Prefix | Runs as                          | Output goes to |
|--------|----------------------------------|----------------|
| `/`    | The player                       | The player     |
| `/!`   | The player                       | Console        |
| `/*`   | The player, ignoring permissions | The player     |
| `/!*`  | The player, ignoring permissions | Console        |
| `/$`   | Console                          | The player     |
| `/!$`  | Console                          | Console        |

```yaml
          commands:
            - "/!$crate key give %p vote 1"
            - "/!$broadcast %p found a rare drop!"
```
> If no player is involved (Ex: **`LEAF_DECAY`**), commands run from the console.

# Player & mob actions

### `damage`
Damages the target, in half hearts (**`2`** = one heart). Use a range for a random amount.

| Value                       | Effect                                                    |
|-----------------------------|-----------------------------------------------------------|
| **`4`** or **`2-6`**        | Deals that much damage                                    |
| **`-4`**                    | Heals that much                                           |
| **`FIRE`** / **`FIRE@100`** | Sets the target on fire for that many ticks (default 60)  |
| **`LIGHTNING`**             | Strikes harmless lightning (visual only)                  |
| **`LIGHTNING@1`**           | Strikes real lightning, which damages and can start fires |

```yaml
    ZOMBIE:
        - trigger: HIT
          tool: GOLDEN_SWORD
          damage.victim: [4, FIRE@100]
```
See [Targets](#targets) for **`damage.victim`**, **`damage.radius`** and the others. **`damage`** on its own (alias **`damageattacker`**) targets the attacker.

### `potioneffect`
**Alias:** `potioneffects`

Gives potion effects. Format: **`EFFECT@DURATION@LEVEL`**, where duration is in ticks (20 ticks = 1 second) and level is the in-game level (1 = I). Valid names are in **`known_lists/PotionEffectType.txt`**.
```yaml
          potioneffect: SPEED@600@2                       # Speed II for 30 seconds
          potioneffect.victim: [SLOWNESS@200@1, GLOWING@200@1]
          potioneffect.remove: POISON                     # removes poison instead
          potioneffect.drop: REGENERATION                 # give regeneration to whatever entity was dropped
```
- Duration defaults to 100 ticks (5 seconds) and level to I if left out.
- Any existing effect of the same type is replaced.
- Add **`.remove`** to a key to **remove** the listed effects instead (Ex: **`potioneffect.victim.remove`**).
- **`potioneffect.drop`** applies the effects to the mobs this section drops.

### `pset`
Sets or changes a player's stats. Prefix the value with **`+`** to add or **`-`** to subtract, and always put it in **quotes**: YAML reads an unquoted **`-5`** as "set to -5".

| Key                   | Value                                                     |
|-----------------------|-----------------------------------------------------------|
| **`pset.hunger`**     | Food level, 0 to 20                                       |
| **`pset.exhaustion`** | Exhaustion, 0 to 4 (higher = hunger drains faster)        |
| **`pset.speed`**      | Walk speed, -1 to 1 (normal is **`0.2`**)                 |
| **`pset.xp`**         | Gives that many experience points (negative removes them) |

```yaml
          pset.hunger: 20         # fill the hunger bar
          pset.speed: "+0.1"      # a bit faster
          pset.xp: 50
```
All the normal [target](#targets) suffixes work, like **`pset.hunger.radius`**.

### `money`
Gives or takes money. Requires [Vault](https://www.spigotmc.org/resources/vault.34315/) and an economy plugin.

| Value                  | Effect                                                      |
|------------------------|-------------------------------------------------------------|
| **`10`** or **`5-15`** | Gives that amount                                           |
| **`-10`**              | Takes that amount (won't go below 0)                        |
| **`-10!`**             | Takes that amount, even if the balance goes negative        |
| **`5%`** / **`-5%`**   | Gives or takes a percentage of the player's current balance |

```yaml
          money: 25
          money.victim: "-10%"
          money.steal: 10%         # takes 10% from the victim and gives it to the attacker
```
**`money.steal`** only works when both the attacker and the victim are players.

<!-- REVIEW (CoolLord22): two money bugs, documented above as intended behaviour:
     (1) money.steal: playerWithdraw() calls withdrawPlayer(withDraw * -1), i.e. a NEGATIVE withdrawal for positive steal
         amounts, so most economies refuse it: the attacker is paid, the victim isn't charged.
     (2) "won't go below 0": the check is "balance - amount < 0" with amount already negative for penalties, so it never
         triggers. Fix suggestion in chat (playerWithdraw takes a positive amount and clamps to balance unless "!").
     Also stealMoney doesn't check Dependencies.hasVaultEcon() (NPE without Vault). -->

# Sound & visual actions

### `sound`
Plays a sound. Format: **`NAME/<VOLUME>v/<PITCH>p`**, where volume and pitch are optional and can be ranges.

**`NAME`** is the sound's Minecraft name, the same one the **`/playsound`** command uses (Ex: **`entity.player.levelup`**). Case and underscores don't matter, so **`ENTITY.PLAYER.LEVELUP`** and **`entity.player.levelup`** work identically. Values are from Spigot's [Sounds](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html).
```yaml
          sound: entity.player.levelup
          sound: block.note_block.bell/2v/0.5-1.5p
          sound: [entity.chicken.egg, entity.item.pickup]   # plays both
          sound: {entity.cat.ambient, entity.wolf.ambient}  # plays one at random
```
> **`sound`** on its own plays at the **target's** location. Use **`sound.attacker`** for the player's location, or the other [target](#targets) suffixes.

### `particleeffect`
**Alias:** `particleeffects`

Shows particles. Format: **`NAME@SPEED@COUNT@SPREAD`**. Names are Spigot [Particles](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html) (see **`known_lists/Particle.txt`** for your server's version). Spread is how far (in blocks) the particles are scattered.
```yaml
          particleeffect.victim: HEART@0@10@0.5
          particleeffect.drop: FLAME@0.05@30@1
```
> Particles that need extra data (like **`DUST`** colors or **`BLOCK`**/**`ITEM`** particles) aren't supported and are skipped with a warning.

> Particle names changed in Minecraft 1.20.5 (Ex: **`VILLAGER_HAPPY`** → **`HAPPY_VILLAGER`**). Check **`known_lists/Particle.txt`** for the names your server uses.

### `effect`
**Alias:** `effects`

Plays a built-in world effect at the drop location, like smoke, mob spawner flames or the ender eye signal. Names are Spigot's [Effects](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Effect.html), matched loosely. Some take data after **`@`**.
```yaml
          effect: MOBSPAWNER_FLAMES
          effect: [SMOKE, EXTINGUISH]
```

### `event`
**Alias:** `events`

Explosions, lightning, weather, trees and sheep effects. See [Special Events](https://github.com/CoolLord22/OtherDrops1.13/wiki/Special-Events).

# Timing

### `delay`
Waits this many ticks (20 ticks = 1 second) before the section's drop **and all of its actions** happen. A range picks a random delay. It works on any section, with or without a drop.
```yaml
    PLAYER:
        - trigger: PLAYER_JOIN
          delay: 60                          # 3 seconds after joining
          message.server: "&eWahoo! %p is here!"
```
```yaml
          delay: 20-100                      # somewhere between 1 and 5 seconds
```
> Conditions are always checked straight away, not after the delay. **`itemrequirement`** items are taken and cooldowns start at the moment of the event (see [Conditions that change things](https://github.com/CoolLord22/OtherDrops1.13/wiki/Drop-Selection#conditions-that-change-things)).

> On **`BREAK`** and mob deaths, a delayed drop does **not** remove the vanilla drop (Ex: stone still drops cobblestone, on top of your drop). The vanilla drop is decided when the event happens, before the delayed drop has run.

> **`PLAYER_RESPAWN`** always waits at least 1 tick. With **`RIGHT_CLICK`**, **`replacetool`** swaps the tool **1 tick after** the click, so the click itself still uses the old tool (Ex: an empty bucket isn't emptied as the water bucket it's turning into). Everything else in the section happens straight away.
> 
# Variables
These can be used in messages, titles, boss bars and commands. Some also work in [cooldown](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#cooldown) names.

| Variable                                                   | Replaced with                                                                                                                                                                                                |
|------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **`%p`** / **`%P`**                                        | Name of the player who caused the event (**`%P`**: upper case)                                                                                                                                               |
| **`%v`**                                                   | Name of the target (block, mob or player)                                                                                                                                                                    |
| **`%t`** / **`%T`**                                        | Name of the tool (**`%T`**: upper case)                                                                                                                                                                      |
| **`%d`** / **`%D`**                                        | What was dropped, as written in the config (**`%D`**: upper case). For items with data or lists this includes the extra text (Ex: **`[coal, iron ingot/25.0%]`**), so it reads best with plain single drops. |
| **`%q`**                                                   | The **`quantity:`** that was rolled (including Fortune). This isn't always the number of items: with **`drop: [COAL, IRON_INGOT/25%]`** and **`quantity: 5`**, **`%q`** is 5 even if 6 items dropped.        |
| **`%displayname`**                                         | Custom name of the tool item or mob (alias: **`%lorename`**)                                                                                                                                                 |
| **`%deathmessage`**                                        | The death message (player deaths only)                                                                                                                                                                       |
| **`%uuid`**                                                | UUID of the target mob/player (or the mob that spawned, for **`MOB_SPAWN`**)                                                                                                                                 |
| **`%loc.x`**, **`%loc.y`**, **`%loc.z`**, **`%loc.world`** | Where the event happened                                                                                                                                                                                     |
| **`%date`** / **`%time`**                                  | Current date and time (format set by **`date_format`** / **`time_format`** in the [Global Configuration](https://github.com/CoolLord22/OtherDrops1.13/wiki/Global-Configuration#miscellaneous))              |

**Random text and numbers:**

| Syntax                   | Replaced with                      |
|--------------------------|------------------------------------|
| **`<red\|green\|blue>`** | One of the options, at random      |
| **`<1-10>`**             | A random whole number in the range |

```yaml
          message: "&aYou found <a shiny|an old|a rusty> coin worth <1-50> gold!"
```

**PlaceholderAPI:** with [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) installed, write placeholders as **`%:PAPI:placeholder%`** instead of **`%placeholder%`**. In messages, titles and boss bars, write each underscore in the placeholder as **`&_`** (underscores there are turned into spaces):
```yaml
          message: "&7Balance: %:PAPI:vault&_eco&_balance%"
          commands: "/!$broadcast %p now has %:PAPI:vault_eco_balance% coins"   # in commands, plain underscores are fine
```
> The **`:PAPI:`** prefix stops OtherDrops' own variables from changing the placeholder first (Ex: the **`%p`** in **`%player_name%`**).

# Targets
Most actions accept a suffix that chooses who or where they apply to.

| Suffix                                            | Applies to                                                                                                                                                                                                                                                                                    |
|---------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| *(none)* or **`.attacker`**                       | The player or mob that caused the event (**`sound`**: the target's location)                                                                                                                                                                                                                  |
| **`.victim`** (alias **`.target`**)               | The target: the mob or player hit, killed, clicked, etc.                                                                                                                                                                                                                                      |
| **`.radius`**                                     | Every player within **`action_radius`** blocks of the event location: the target block or mob (for projectiles, where it **hit**, not where it was fired from). Default 10; see [Global Configuration](https://github.com/CoolLord22/OtherDrops1.13/wiki/Global-Configuration#miscellaneous)) |
| **`.world`**                                      | Every player in the same world                                                                                                                                                                                                                                                                |
| **`.server`** (aliases **`.global`**, **`.all`**) | Every player on the server                                                                                                                                                                                                                                                                    |
| **`.drop`**                                       | The mobs dropped by this section (**`potioneffect`** and **`particleeffect`** only)                                                                                                                                                                                                           |
| **`.steal`**                                      | Moves money from the victim to the attacker (**`money`** only)                                                                                                                                                                                                                                |

| Action                      | `.attacker`        | `.victim`        | `.radius`        | `.world`        | `.server`        | Other              |
|-----------------------------|--------------------|------------------|------------------|-----------------|------------------|--------------------|
| **`message`**               | ✔                 | ✔               | ✔               | ✔              | ✔               |                    |
| **`damage`**                | ✔                 | ✔               | ✔               | ✔              | ✔               |                    |
| **`potioneffect`**          | ✔                 | ✔               | ✔               | ✔              | ✔               | `.drop`, `.remove` |
| **`pset.*`**                | ✔                 | ✔               | ✔               | ✔              | ✔               |                    |
| **`money`**                 | ✔                 | ✔               | ✔               | ✔              | ✔               | `.steal`           |
| **`sound`**                 | ✔                 | ✔               | ✔               | ✔              | ✔               |                    |
| **`particleeffect`**        | ✔                 | ✔               | ✔               | ✔              | ✔               | `.drop`            |
| **`title`** / **`bossbar`** | `sendto: ATTACKER` | `sendto: VICTIM` | `sendto: RADIUS` | `sendto: WORLD` | `sendto: SERVER` |                    |