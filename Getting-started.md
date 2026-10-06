This page walks you through writing your own drops, from a single line up to complete sections with conditions and messages. It takes about ten minutes. After that, the reference pages ([Triggers](https://github.com/CoolLord22/OtherDrops1.13/wiki/Triggers), [Conditions](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions), [Actions](https://github.com/CoolLord22/OtherDrops1.13/wiki/Actions)…) cover every option in detail.

On this page: [Where drops go](#where-your-drops-go) · [Your first drop](#your-first-drop) · [Building a section](#building-up-a-section) · [The normal drop](#what-happens-to-the-normal-drop) · [Testing](#testing-your-drops) · [Several items](#dropping-several-items) · [Quick format](#the-quick-format) · [Next steps](#next-steps)

# Where your drops go
After the first start, OtherDrops creates **`plugins/OtherDrops/`** with:

| File                        | What it's for                                                                                                         |
|-----------------------------|-----------------------------------------------------------------------------------------------------------------------|
| **`otherdrops-drops.yml`**  | **Your drops.** This is the file you'll edit.                                                                         |
| **`otherdrops-config.yml`** | Global settings (see [Global Configuration](https://github.com/CoolLord22/OtherDrops1.13/wiki/Global-Configuration)). |
| **`includes/`**             | Example drop files you can switch on, and a good place for your own files.                                            |

Everything goes under **`otherdrops:`** in the drops file:
```yaml
otherdrops:
    DIAMOND_ORE:
        - drop: EMERALD
```
After every change, save the file and run **`/od reload`** (or **`/odr`**) in game or in the console.

> **YAML basics** - most "my drop doesn't work" problems are one of these:
> - Indent with **spaces, never tabs**, and keep the indentation consistent.
> - Each section starts with **`- `** (dash and a space), and its options line up underneath it.
> - Put **quotes** around values with special characters: colors (**`"&aHello"`**), block states (**`"WHEAT@[age=7]"`**), comparisons (**`">10"`**) and item names with **`~`** or **`#`**.

> **Splitting into files:** as your config grows, you can move drops into separate files and list them at the top of **`otherdrops-drops.yml`**:
> ```yaml
> include-files:
>   - includes/mining.yml
>   - includes/mobs.yml
> ```
> Each file has its own **`otherdrops:`** section. Drops from all files are combined.

# Your first drop
```yaml
otherdrops:
  DIAMOND_ORE:        # Your TARGET
    - drop: EMERALD   # Your ACTION
```
Breaking diamond ore now drops an emerald **instead of** a diamond.

- **`DIAMOND_ORE`** is the **target**: what the drop is for. Targets can be blocks (**`OAK_LOG`**), mobs (**`ZOMBIE`**), players (**`PLAYER`**) or groups (**`ANY_LOG`**); see [Blocks & Items](https://github.com/CoolLord22/OtherDrops1.13/wiki/Material-List) and [Creatures](https://github.com/CoolLord22/OtherDrops1.13/wiki/Creatures) for more info on what these entail.
- Under it is a list of **sections**. Each section starts with **`- `** and is one rule: "*when this happens, under these conditions, do this.*"
- **`drop: EMERALD`** is an **action**: what to drop.

For a block, the drop happens when it's **broken**. For a mob, when it **dies**. That's the default **trigger**; other triggers (right-clicking, fishing, crops growing…) can be found on the [Triggers](https://github.com/CoolLord22/OtherDrops1.13/wiki/Triggers) page.

# Building up a section
Let's turn that into something more interesting, one option at a time.

**1. Make it rare** with drop-selection using [chance](https://github.com/CoolLord22/OtherDrops1.13/wiki/Drop-Selection#chance):
```yaml
    DIAMOND_ORE:
        - drop: EMERALD
          chance: 25%     # new DROP-SELECTION
```
Now the section only runs a quarter of the time. The other 75%, it doesn't run at all, so the ore drops its normal diamond.

**2. Require a tool** with a [condition](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions):
```yaml
    DIAMOND_ORE:
        - drop: EMERALD
          chance: 25%
          tool: DIAMOND_PICKAXE   # new CONDITION
```
Only diamond pickaxes can find the emerald. Note that EVERY condition must pass for the section to run.

**3. Add a fun message** with an [action](https://github.com/CoolLord22/OtherDrops1.13/wiki/Actions#message-actions):
```yaml
    DIAMOND_ORE:
        - drop: EMERALD
          chance: 25%
          tool: DIAMOND_PICKAXE
          message: "&aYou're quite lucky, %p! &7You found an emerald!"    # new ACTION
```
**`&a`** is the color code and **`%p`** is the player's name; see [variables](https://github.com/CoolLord22/OtherDrops1.13/wiki/Actions#variables) for what else you can include in a message.

**4. Add a second section.** Each section is checked on its own, so one target can have as many as you like:
```yaml
    DIAMOND_ORE:
        - drop: EMERALD
          chance: 25%
          tool: DIAMOND_PICKAXE
          message: "&aYou're quite lucky, %p! &7You found an emerald!"
        - drop: XP      # new SECTION indicated by the "-" character on this line
          quantity: 20
          time: NIGHT
```
Mining diamond ore at night now also gives 20 XP, whatever the tool, and independently of the emerald.

That's the whole model. Every option you'll find on the other pages is one of three kinds:

| Kind                                                                                                                                                                      | Answers                 | Examples                                                        |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------|-----------------------------------------------------------------|
| [**Trigger**](https://github.com/CoolLord22/OtherDrops1.13/wiki/Triggers)                                                                                                 | *When* is this checked? | **`BREAK`** (default), **`RIGHT_CLICK`**, **`FISH_CAUGHT`**     |
| [**Conditions**](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions) and [**drop selection**](https://github.com/CoolLord22/OtherDrops1.13/wiki/Drop-Selection) | *Should* it run?        | **`tool`**, **`world`**, **`time`**, **`chance`**, **`weight`** |
| [**Actions**](https://github.com/CoolLord22/OtherDrops1.13/wiki/Actions)                                                                                                  | *What* happens?         | **`drop`**, **`message`**, **`commands`**, **`potioneffect`**   |

# What happens to the normal drop
This is the part that surprises people most, so it's worth a minute:

| When a section runs with…                                           | The normal (vanilla) drop…                                                                        | Configuration                        |
|---------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|--------------------------------------|
| **`drop:`** an item or mob                                          | is **replaced**                                                                                   | **`loot_overrides_default: true`**   |
| **`drop: XP`**                                                      | **stays**, and the XP is added on top                                                             | **`xp_overrides_default: false`**    |
| **`money:`**                                                        | **stays**, and the money is added on top                                                          | **`money_overrides_default: false`** |
| **`drop: DEFAULT`**                                                 | **stays** (so **`drop: [DEFAULT, EMERALD]`** adds an emerald)                                     | always                               |
| **`drop: NOTHING`**                                                 | is removed, and nothing drops                                                                     | always                               |
| **`drop: DENY`**                                                    | doesn't happen, because the event is cancelled (the block doesn't break, the item isn't dropped…) | always                               |
| no **`drop:`** (only messages, commands…)                           | **stays**                                                                                         | always                               |
| *(the section doesn't run: a condition failed, the chance missed…)* | **stays**                                                                                         | always                               |

To **add** something to the normal drop, you must include **`DEFAULT`**:
```yaml
    ZOMBIE:
        - drop: [DEFAULT, GOLD_NUGGET]
          chance: 10%
```
> The "replaced" / "added on top" defaults can be changed with **`loot_overrides_default`**, **`xp_overrides_default`** and **`money_overrides_default`** in the [Global Configuration](https://github.com/CoolLord22/OtherDrops1.13/wiki/Global-Configuration#override-defaults).

# Testing your drops
| Command                    | Use it to                                                                                                                                                                                                                          |
|----------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **`/od reload`**           | Load your changes. **Read the console**: any section that couldn't be loaded is reported, with the reason.                                                                                                                         |
| **`/od show DIAMOND_ORE`** | See every section OtherDrops loaded for a target.                                                                                                                                                                                  |
| **`/od id`**               | Hold an item to see exactly how to write it in a config (enchantments, name, colors…). Also shows the block you're looking at, with its [block state](https://github.com/CoolLord22/OtherDrops1.13/wiki/Data-Values#block-states). |
| **`/od drop EMERALD/3`**   | Try out a drop without editing the config.                                                                                                                                                                                         |

> **Nothing happens?** Set **`verbosity: highest`** in **`otherdrops-config.yml`**, run **`/od reload`** and try again. The console then shows every section OtherDrops checked and which condition stopped it. Set it back to **`normal`** when you're done, as it's very chatty. The [FAQ](https://github.com/CoolLord22/OtherDrops1.13/wiki/Frequently-Asked-Questions-(FAQ)) covers the most common mistakes.

# Dropping several items
**`drop:`** can also take lists. These can be `[INCLUSIVE]` or `{EXCLUSIVE}`

| Write                                       | Drops                                           |
|---------------------------------------------|-------------------------------------------------|
| **`drop: [DEFAULT, EMERALD, GOLD_NUGGET]`** | **All** of them `[inclusive]`                   |
| **`drop: {EMERALD, DIAMOND, GOLD_INGOT}`**  | **One** of them, picked at random `{exclusive}` |

Inside the drop you can optionally add an amount and chance directly: **`ITEM/AMOUNT/CHANCE`**.
```yaml
    ZOMBIE:
        - drop: [DEFAULT, IRON_INGOT/1/10%, DIAMOND/1-3/0.5%]   # normal drops, +10% iron, +0.5% 1-3 diamonds - chance to get all 3 at once
    COAL_ORE:
        - drop: {DIAMOND/1/10%, EMERALD/1/30%}                  # 10% diamond, 30% emerald, otherwise the normal coal will drop
```
> In a **`{ }`** list, if nothing is picked (the chances add up to less than 100%), the normal vanilla drop happens. Add **`NOTHING`** with the remaining chance to drop nothing instead i.e., **`{DIAMOND/1/10%, EMERALD/1/30%, NOTHING/1/60%}`**.

> **NEVER put quotes around a whole list.** Quote individual entries instead if they need it: **`drop: [DEFAULT, "DIAMOND_SWORD~&bExcalibur"]`**.

Lists are handy for simple loot. When different items need **different conditions or messages**, give each its own section instead, or group them with a [drop group](https://github.com/CoolLord22/OtherDrops1.13/wiki/Drop-Selection#drop-groups). For more granular control, see [Drop Selection](https://github.com/CoolLord22/OtherDrops1.13/wiki/Drop-Selection) on conditions such as **`weight`** (pick one section out of several) and **`UNIQUE`**.

# The quick format
For the very simplest cases, a target can be followed by the drop directly, with no section at all. Keep in mind, the default trigger is `BREAK` (block broken, mob killed):
```yaml
otherdrops:
    GLASS: GLASS_PANE                        # glass drops a glass pane
    DIAMOND_ORE: DIAMOND/2/5%                # 5% chance of 2 diamonds, otherwise the normal drop
    ZOMBIE: [DEFAULT, IRON_INGOT/1/10%]      # normal drops, plus 10% iron
    SKELETON: 1-5                            # a plain number gives money (requires Vault)
```
Each line is a shortcut for a one-section drop. The following two are identical, just different ways of writing a drop:
```yaml
# Quick format
    ZOMBIE: [DEFAULT, IRON_INGOT/1/10%]

# Full format
    ZOMBIE:
        - drop: [DEFAULT, IRON_INGOT/1/10%]
```
The quick format can't have conditions, messages, other triggers or multiple sections. **As soon as you need any of those, switch that target to the full format.** All examples on this wiki will use the full format for that reason.

# Next steps
- **See what's possible:** [Examples](https://github.com/CoolLord22/OtherDrops1.13/wiki/Basic-Examples) has ready-to-use configs, grouped by what they do.
- **Look something up:** the [Parameter index](https://github.com/CoolLord22/OtherDrops1.13/wiki/Parameters#parameter-index) lists every option in one table, with a link to their full descriptions.
- **Go deeper on items and mobs:** [Block & Item Data](https://github.com/CoolLord22/OtherDrops1.13/wiki/Data-Values) (learn how to specify enchantments, custom display name, lores, potions, crop growth…) and [Creatures](https://github.com/CoolLord22/OtherDrops1.13/wiki/Creatures) (specify baby mobs, sheep colors, custom mob equipment…).
- **Stuck somewhere?** Check the [FAQ](https://github.com/CoolLord22/OtherDrops1.13/wiki/Frequently-Asked-Questions-(FAQ)), or ask us for help on [Discord](https://discord.gg/eHBxk5q).