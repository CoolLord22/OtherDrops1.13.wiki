**Actions** decide *what* happens when a drop section runs: items and mobs dropped, messages sent, commands run, effects applied and more. A section can have any number of actions. They all run when the section runs (after any **`delay`**). See [Parameters](https://github.com/CoolLord22/OtherDrops1.13/wiki/Parameters) for how a section is processed.

Jump to: [Dropping things](#dropping-things) · [Tool](#tool) · [Blocks](#blocks) · [Messages](#messages) · [Titles & boss bars](#titles--boss-bars) · [Commands](#commands) · [Variables](#variables) · [Damage & healing](#damage) · [Potion effects](#potioneffect) · [Player stats](#pset) · [Money](#money) · [Sound](#sound) · [Particles](#particleeffect) · [World effects](#effect) · [Special events](#event) · [Targets](#targets)

# Dropping things

### `drop`
What to drop. Can be a single value or a list.

| Value                                                                                         | Drops                                                                                                                                                                                                                                                                                          |
|-----------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **`DIAMOND`**                                                                                 | An item ([Material List](https://github.com/CoolLord22/OtherDrops1.13/wiki/Material-List)). Enchantments, name and lore can be added: **`DIAMOND_SWORD@!sharpness#5~&bExcalibur;&7Legendary`** (see [FAQ](https://github.com/CoolLord22/OtherDrops1.13/wiki/Frequently-Asked-Questions-(FAQ))) |
| **`ZOMBIE`**                                                                                  | A mob ([Creatures](https://github.com/CoolLord22/OtherDrops1.13/wiki/Creatures))                                                                                                                                                                                                               |
| **`OD_ITEM@key`**, **`MYTHIC_ITEM@name`**, **`NAMESPACE_ITEM@ns:key`**, **`MYTHIC_MOB@name`** | [Custom items and MythicMobs](https://github.com/CoolLord22/OtherDrops1.13/wiki/Custom-Items)                                                                                                                                                                                                  |
| **`[A, B, C]`**                                                                               | **All** of the listed drops                                                                                                                                                                                                                                                                    |
| **`{A, B, C}`**                                                                               | **One** of the listed drops, picked at random                                                                                                                                                                                                                                                  |
| **`ANY_SWORD`**                                                                               | One random item from a group                                                                                                                                                                                                                                                                   |
| **`EVERY_SWORD`** (or **`^ANY_SWORD`**)                                                       | Every item in a group                                                                                                                                                                                                                                                                          |
| **`DEFAULT`**                                                                                 | The normal vanilla drop. Combine it with other drops to *add* to the vanilla drop: **`drop: [DEFAULT, DIAMOND]`**                                                                                                                                                                              |
| **`NOTHING`**                                                                                 | Nothing (removes the vanilla drop)                                                                                                                                                                                                                                                             |
| **`DENY`**                                                                                    | Cancels the event entirely: the block isn't broken, the item isn't dropped, the mob isn't hurt, etc.                                                                                                                                                                                           |
| **`THIS`** (or **`SELF`**)                                                                    | The target itself (Ex: the block that was broken)                                                                                                                                                                                                                                              |
| **`CONTENTS`**                                                                                | The contents of the target (a chest's items, a mob's equipment, etc.)                                                                                                                                                                                                                          |
| **`XP/10`**                                                                                   | Experience orbs worth 10 XP                                                                                                                                                                                                                                                                    |
| **`MONEY/5`**                                                                                 | 5 money, given straight to the player (requires Vault; see [Money](#money))                                                                                                                                                                                                                    |

Each entry can have a quantity and a chance, separated by **`/`**: **`NAME/QUANTITY/CHANCE`**.
```yaml
          drop: DIAMOND/1-3                     # 1 to 3 diamonds
          drop: [COAL/2, IRON_INGOT/1/25%]      # 2 coal, plus a 25% chance of an iron ingot
          drop: {DIAMOND/1/10%, EMERALD/1/30%}  # 10% diamond, 30% emerald, 60% nothing
```
> In a **`{ }`** list, chances act as weights. If they add up to less than 100%, the rest is "nothing". If they add up to more, each is picked in proportion. With no chances, every entry is equally likely.

> By default, a custom drop **replaces** the vanilla drop. Use **`DEFAULT`** in the list to keep it, or see [Override defaults](https://github.com/CoolLord22/OtherDrops1.13/wiki/Global-Configuration#override-defaults).

### `quantity`
How many to drop. A number or a range (a random amount each time). Same as **`/QUANTITY`** in the drop.
```yaml
          drop: GOLD_NUGGET
          quantity: 2-6
```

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

### `loc-offset`
**Alias:** `offsetloc`

Moves where the drop appears, as **`X/Y/Z`** blocks from the normal location.
```yaml
          drop: ZOMBIE
          loc-offset: 0/5/0      # spawns the zombie 5 blocks up
```

### `loc-randomise`
**Alias:** `randomiseloc`

Moves the drop a random amount, up to **`X/Y/Z`** blocks in each direction.
```yaml
          drop: EXPERIENCE_BOTTLE/5
          loc-randomise: 3/0/3
```

### `delay`
Waits this many ticks (20 ticks = 1 second) before the drop and its actions happen. A range picks a random delay.
```yaml
          delay: 40          # 2 seconds
          delay: 20-100
```
> Conditions are always checked straight away, not after the delay. **`itemrequirement`** items are taken and cooldowns start at the moment of the event (see [Conditions that change things](https://github.com/CoolLord22/OtherDrops1.13/wiki/Drop-Selection#conditions-that-change-things)).

> **`PLAYER_RESPAWN`** always waits at least 1 tick. **`RIGHT_CLICK`** with **`replacetool`** also waits 1 tick, so the new tool isn't used straight away.

### `color`
**Aliases:** `colour`, `data`

Default data for the drop, used when the drop itself doesn't specify one (same as writing **`@DATA`** after the name).

### `flags: DROP_TO_INVENTORY`
Puts dropped items straight into the player's inventory instead of on the ground. Items that don't fit fall on the ground. See [Flags](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#flags).

# Tool

| Key                     | Usage                                                                                                                                                                                                       |
|-------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **`damagetool: N`**     | Removes **N** durability from the tool. Respects Unbreaking. A range (**`1-5`**) picks a random amount.                                                                                                     |
| **`fixtool: N`**        | Repairs **N** durability. Ignored if **`damagetool`** is set.                                                                                                                                               |
| **`consumetool: N`**    | Takes **N** of the tool (Ex: uses up 1 of a stack of bones).                                                                                                                                                |
| **`growtool: N`**       | Adds **N** to the tool's stack. Ignored if **`consumetool`** is set.                                                                                                                                        |
| **`replacetool: ITEM`** | Replaces the tool with another item. Add **`/q#N`** for a quantity (range allowed): **`replacetool: BUCKET/q#1`**. Names, enchantments and lore are supported: **`DIRT@!unbreaking#1~&aLucky Dirt/q#1-5`**. |

```yaml
    COW:
        - trigger: RIGHT_CLICK
          tool: BUCKET
          consumetool: 1
          drop: MILK_BUCKET
```
> These act on the item in the hand that was actually used (main or off hand).

<!-- REVIEW (CoolLord22): replacetool doesn't support OD_ITEM@ / MYTHIC_ITEM@ / NAMESPACE_ITEM@ (ToolDamage.replaceItem uses
     ODItem.getMaterial(), which is null for saved ItemStacks). Not mentioned above. -->

# Blocks

### `replacementblock`
**Aliases:** `replaceblock`, `replace`

Turns the target block into another block after the drop. Add **`@N`** for a growth stage or level (crops, cauldrons, composters, beehives).
```yaml
    WHEAT@7:
        - drop: [DEFAULT]
          replacementblock: WHEAT@0      # auto-replant
    DIAMOND_ORE:
        - drop: DIAMOND
          replacementblock: STONE
```
> Only blocks are allowed unless **`allow_any_replacementblock`** is turned on in the [Global Configuration](https://github.com/CoolLord22/OtherDrops1.13/wiki/Global-Configuration#drops).

# Messages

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

# Titles & boss bars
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

| Key                                             | Default      | Usage                                                                                               |
|-------------------------------------------------|--------------|-----------------------------------------------------------------------------------------------------|
| **`title.title`** / **`title.subtitle`**        | (empty)      | Title and subtitle text                                                                             |
| **`title.fadein`** / **`stay`** / **`fadeout`** | 10 / 70 / 20 | Times in ticks (20 ticks = 1 second)                                                                |
| **`bossbar.message`**                           | (empty)      | Boss bar text                                                                                       |
| **`bossbar.color`**                             | `RED`        | One of Spigot's [BarColors](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/boss/BarColor.html) |
| **`bossbar.style`**                             | `SOLID`      | One of Spigot's [BarStyles](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/boss/BarStyle.html) |
| **`bossbar.progress`**                          | `1.0`        | How full the bar is, from **`0.0`** to **`1.0`**                                                    |
| **`bossbar.time`**                              | `10`         | How long the bar is shown, in seconds                                                               |
| **`sendto`**                                    | `ATTACKER`   | **`ATTACKER`**, **`VICTIM`**, **`RADIUS`**, **`WORLD`** or **`SERVER`**                             |

> Both support color codes and [variables](#variables).

> If a section has both a title and a boss bar with different **`sendto`** values, **both** are sent to the widest of the two (Ex: **`ATTACKER`** + **`WORLD`** → both go to the whole world).

> Action bar messages (**`actionbar:`**) are temporarily unavailable. They're ignored with a warning in console.

# Commands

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

# Variables
These can be used in messages, titles, boss bars and commands. Some also work in [cooldown](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#cooldown) names.

| Variable                                                   | Replaced with                                                                                                                                                                                   |
|------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **`%p`** / **`%P`**                                        | Name of the player who caused the event (**`%P`**: upper case)                                                                                                                                  |
| **`%v`**                                                   | Name of the target (block, mob or player)                                                                                                                                                       |
| **`%t`** / **`%T`**                                        | Name of the tool (**`%T`**: upper case)                                                                                                                                                         |
| **`%d`** / **`%D`**                                        | Name of what was dropped (**`%D`**: upper case)                                                                                                                                                 |
| **`%q`**                                                   | Quantity dropped                                                                                                                                                                                |
| **`%displayname`**                                         | Custom name of the tool item or mob (alias: **`%lorename`**)                                                                                                                                    |
| **`%deathmessage`**                                        | The death message (player deaths only)                                                                                                                                                          |
| **`%uuid`**                                                | UUID of the target mob/player (or the mob that spawned, for **`MOB_SPAWN`**)                                                                                                                    |
| **`%loc.x`**, **`%loc.y`**, **`%loc.z`**, **`%loc.world`** | Where the event happened                                                                                                                                                                        |
| **`%date`** / **`%time`**                                  | Current date and time (format set by **`date_format`** / **`time_format`** in the [Global Configuration](https://github.com/CoolLord22/OtherDrops1.13/wiki/Global-Configuration#miscellaneous)) |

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
# Effects on players and mobs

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
```
- Duration defaults to 100 ticks (5 seconds) and level to I if left out.
- Any existing effect of the same type is replaced.
- Add **`.remove`** to a key to **remove** the listed effects instead (Ex: **`potioneffect.victim.remove`**).
- **`potioneffect.drop`** applies the effects to the mobs this section drops.
- 
<!-- REVIEW (CoolLord22): same getByName() version caveat as potionrequirement (see Conditions REVIEW): modern names like
     SLOWNESS only resolve on 1.20.5+, and the built-in "strength" alias maps to the legacy INCREASE_DAMAGE. -->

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

> The shorthand **`TARGET: 5`** (a number instead of a list of drops) is the same as **`money: 5`**. See [Customising Money & XP Drops](https://github.com/CoolLord22/OtherDrops1.13/wiki/Customising-Money-XP-Drops).

<!-- REVIEW (CoolLord22): two money bugs, documented above as intended behaviour:
     (1) money.steal: playerWithdraw() calls withdrawPlayer(withDraw * -1), i.e. a NEGATIVE withdrawal for positive steal
         amounts, so most economies refuse it: the attacker is paid, the victim isn't charged.
     (2) "won't go below 0": the check is "balance - amount < 0" with amount already negative for penalties, so it never
         triggers. Fix suggestion in chat (playerWithdraw takes a positive amount and clamps to balance unless "!").
     Also stealMoney doesn't check Dependencies.hasVaultEcon() (NPE without Vault). -->

# Sounds, particles & effects

### `sound`
Plays a sound. Format: **`NAME/VOLUMEv/PITCHp`**, where volume and pitch are optional and can be ranges. Names are matched loosely, so **`ENTITY_PLAYER_LEVELUP`** and **`entity.player.levelup`** both work (see **`known_lists/Sound.txt`**).
```yaml
          sound: ENTITY_PLAYER_LEVELUP
          sound: BLOCK_NOTE_BLOCK_BELL/2v/0.5-1.5p
          sound: [ENTITY_CHICKEN_EGG, ENTITY_ITEM_PICKUP]   # plays both
          sound: {ENTITY_CAT_AMBIENT, ENTITY_WOLF_AMBIENT}  # plays one at random
```
> **`sound`** on its own plays at the **target's** location. Use **`sound.attacker`** for the player's location, or the other [target](#targets) suffixes.

### `particleeffect`
**Alias:** `particleeffects`

Shows particles. Format: **`NAME@SPEED@COUNT@SPREAD`**. Names are Spigot particle names (see **`known_lists/Particle.txt`**). Spread is how far (in blocks) the particles are scattered.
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

# Targets
Most actions accept a suffix that chooses who or where they apply to.

| Suffix                                            | Applies to                                                                                                                                                                                 |
|---------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| *(none)* or **`.attacker`**                       | The player or mob that caused the event (**`sound`**: the target's location)                                                                                                               |
| **`.victim`** (alias **`.target`**)               | The target: the mob or player hit, killed, clicked, etc.                                                                                                                                   |
| **`.radius`**                                     | Every player within **`action_radius`** blocks of the event (default 10; see [Global Configuration](https://github.com/CoolLord22/OtherDrops1.13/wiki/Global-Configuration#miscellaneous)) |
| **`.world`**                                      | Every player in the same world                                                                                                                                                             |
| **`.server`** (aliases **`.global`**, **`.all`**) | Every player on the server                                                                                                                                                                 |
| **`.drop`**                                       | The mobs dropped by this section (**`potioneffect`** and **`particleeffect`** only)                                                                                                        |
| **`.steal`**                                      | Moves money from the victim to the attacker (**`money`** only)                                                                                                                             |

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