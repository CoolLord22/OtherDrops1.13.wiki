# ![OtherDrops](https://i.imgur.com/Ep0hdRz.png)
Welcome to the OtherDrops wiki! 

**OtherDrops** is a plugin that lets you change what blocks, mobs and players drop, and so much more: run commands, give potion effects, send messages, spawn mobs, replace blocks and trigger events when players break, click, fish, eat or kill things. Every drop can depend on the tool, world, biome, time, weather, permissions and dozens of other conditions.

Out of the box it does nothing; **you** decide what changes.

# Start here
| I want to…                         | Go to                                                                       |
|------------------------------------|-----------------------------------------------------------------------------|
| **Write my first drops**           | [🚀 Getting Started](Getting-Started): a 10-minute walkthrough              |
| **See what's possible**            | [💡 Examples](Basic-Examples): ready-to-use configs                         |
| **Look up an option**              | [📇 Parameter index](Parameters#parameter-index): every option in one table |
| **Find a block, item or mob name** | [Blocks](Blocks) · [Items](Items) · [Mobs](Mobs)                            |
| **Fix a drop that doesn't work**   | [❓ FAQ & troubleshooting](Frequently-Asked-Questions-(FAQ))                |
| **Upgrade from an older version**  | [⬆️ Upgrading to 3.2.8](Upgrading-to-3.2.8)                                 |

# Installing
1. Download the OtherDrops plugin. Version 3.2.8+ requires **Spigot and Paper 1.17 or newer**.
    - **Stable:** the latest release on [Spigot](https://www.spigotmc.org/resources/otherdrops-updated.51793/).
    - **Beta:** to early-access upcoming features and help us test see [how to get beta builds](Frequently-Asked-Questions-(FAQ)#how-do-i-install-beta-builds-of-otherdrops).
2. Stop the server, put the jar in **`plugins/`** (replacing any older OtherDrops jar), and start the server.
3. OtherDrops creates **`plugins/OtherDrops/`**. Your drops go in **`otherdrops-drops.yml`**; see [Getting Started](Getting-Started).
4. After editing, run **`/od reload`** (or **`/odr`**). No restart needed.

> **Example files:** **`plugins/OtherDrops/includes/`** has ready-made drop files you can switch on by listing them under **`include-files:`** at the top of **`otherdrops-drops.yml`**: fixing undroppable blocks (glass, bookshelves…), smelting with gold tools, leaf drop overhauls, stopping mob farms and more. They're also a good way to learn by example.

# What it can do
**Triggers**: block breaks, mob and player deaths, hits, right-clicks, pressure plates, block placing, crop growth, leaf decay, redstone, projectiles, mob spawns, player connections, player respawning, eating, dropping items, fishing, and even some Jobs Reborn events. See [Triggers](Triggers).

**Conditions**: tool (with enchantments, name/lore, durability), world, region, biome, height, light, time, weather, moon phase, player permissions, potion effects, sneaking, how a mob spawned, how far away the attacker was, cooldowns, chances and weighted picks. See [Conditions](Conditions) and [Drop Selection](Drop-Selection).

**Actions**: drop any item (with enchantments, names, lore, colors, potions, patterns, trims…), mobs (with equipment, health and displaynames), XP or money; damage, heal, set on fire or strike with lightning; give potion effects, send messages, titles, boss bars, run commands, play sounds and particles; damage, use up or entirely replace the tool in hand; replace the block; trigger explosions, grow trees, change weather and more. See [Actions](Actions) and [Special Events](Special-Events).

**Integrations**: WorldGuard, Towny, GriefPrevention, Vault, PlaceholderAPI, MythicMobs, Jobs Reborn, MobArena, WildStacker and mcMMO. See [Supported Plugins](Supported-Plugins).


# Ideas
* Give leaves a chance to drop apples, sticks, cocoa beans or saplings when they decay.
* Make glass, bookshelves and ice blocks drop themselves.
* Let special named golden pickaxes smelt ores straight into ingots.
* Right-click crops with a hoe to harvest and replant them.
* Stop mob farms by removing drops from entities killed by falling or originating from spawners.
* Turn zombies into a horde, causing a zombie apocalypse by having them multiply.
* Reward players with money, XP or custom items for mining, fishing or PvP.

# Help & support
Found a bug? [Open an issue on GitHub](https://github.com/CoolLord22/OtherDrops1.13/issues/new/choose) and include any console errors and reproduction steps. For general questions, join our [Discord](https://discord.gg/eHBxk5q).

[![](https://i.imgur.com/Q9m1B9C.png)](https://discord.com/invite/eHBxk5q)
[![](https://i.imgur.com/WyauNtT.png)](https://www.spigotmc.org/conversations/add?to=CoolLord22&title=OtherDrops%20Support)
