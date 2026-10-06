This page explains how to match or create blocks and items **in a particular state**: fully grown crops, full beehives, stairs facing a certain way, enchanted or renamed items, potions, dyed armor, and so on. For mobs (baby zombies, sheep colors…), see [Creatures](https://github.com/CoolLord22/OtherDrops1.13/wiki/Creatures).

On this page: [Block states](#block-states) · [Item data](#item-data)

# Block states
Add the block's state after **`@`**, in square brackets. This is the same format Minecraft uses in commands like **`/setblock`** and on the F3 debug screen:
```
BLOCK@[property=value]
BLOCK@[property=value,property=value]
```
```yaml
    "WHEAT@[age=7]":                      # fully grown wheat
        - drop: [DEFAULT, GOLDEN_CARROT]
          chance: 1%
    "OAK_STAIRS@[half=top]":              # upside-down oak stairs, facing any direction
        - trigger: RIGHT_CLICK
          message: "&7Those stairs are upside down!"
```
- **Only the properties you list are checked.** **`WHEAT@[age=7]`** matches every fully grown wheat block. **`WHEAT`** on its own matches wheat at any stage.
- Property names and values are the same as in vanilla Minecraft. Case doesn't matter.
- **Wrap the whole thing in quotes** (**`"WHEAT@[age=7]"`**). The brackets would otherwise confuse YAML inside lists like **`drop: [...]`**.
- If a property or value doesn't exist for that block, a warning is logged when the config loads and that drop section is skipped.

### Finding a block's states
- **In game:** look at the block and press **F3**. Its states are listed on the right, under **Targeted Block**.
- **With commands:** type **`/setblock ~ ~ ~ minecraft:wheat[`** and use tab completion.
- **Online:** each block's page on the [Minecraft Wiki](https://minecraft.wiki/) has a **Block states** section.

### Common examples
| Target                                                                                                   | Matches                             |
|----------------------------------------------------------------------------------------------------------|-------------------------------------|
| **`"WHEAT@[age=7]"`** (also **`CARROTS`**, **`POTATOES`**: 0-7; **`BEETROOTS`**, **`NETHER_WART`**: 0-3) | Fully grown crops                   |
| **`"SWEET_BERRY_BUSH@[age=3]"`**                                                                         | A bush with ripe berries            |
| **`"CAVE_VINES@[berries=true]"`**                                                                        | Glow berry vines with berries       |
| **`"COCOA@[age=2]"`**                                                                                    | Ripe cocoa pods                     |
| **`"BEEHIVE@[honey_level=5]"`** (also **`BEE_NEST`**)                                                    | A hive full of honey                |
| **`"WATER_CAULDRON@[level=3]"`**                                                                         | A full water cauldron               |
| **`"COMPOSTER@[level=8]"`**                                                                              | A composter with bone meal ready    |
| **`"FARMLAND@[moisture=7]"`**                                                                            | Watered farmland                    |
| **`"REDSTONE_ORE@[lit=true]"`**                                                                          | Glowing redstone ore                |
| **`"CAMPFIRE@[lit=false]"`**                                                                             | An unlit campfire                   |
| **`"OAK_DOOR@[open=true]"`**                                                                             | An open door                        |
| **`"NOTE_BLOCK@[instrument=harp,note=12]"`**                                                             | A note block set to a specific note |
| **`"RESPAWN_ANCHOR@[charges=4]"`**                                                                       | A fully charged respawn anchor      |

## Changing a block's state
**[`replacementblock`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Actions#replacementblock)** accepts the same format:
```yaml
    "BEEHIVE@[honey_level=5]":
      - trigger: RIGHT_CLICK
        tool: GLASS_BOTTLE
        replacementblock: "BEEHIVE@[honey_level=0]"
```
> Properties you don't list are set to the block's default, not kept from the old block. Above, the beehive would end up facing north. List every property you care about (Ex: **`"BEEHIVE@[honey_level=0,facing=east]"`**).

<!-- REVIEW (CoolLord22): BlockTarget.setTo always calls bl.setType(material) first, which resets the block to its default
     state, so the merge only keeps the listed properties on top of the defaults. If replacing with the SAME material
     should keep the old state (e.g. a beehive keeps its facing), skip setType when bl.getType() == replacement
     material. If you make that change, replace the note above with: "When the block stays the same type, properties
     you don't list are kept." -->

### Example: harvesting crops with a hoe
Right-click fully grown crops with any hoe to harvest them. The crop replants itself, the hoe loses a little durability, and a Fortune hoe gives more.
```yaml
    "WHEAT@[age=7]":
        - trigger: RIGHT_CLICK
          tool: ANY_HOE
          drop: [WHEAT, WHEAT_SEEDS/1-2]
          fortune_enhance: true
          replacementblock: "WHEAT@[age=0]"
          damagetool: 1
          sound: item.crop.plant
    "CARROTS@[age=7]":
        - trigger: RIGHT_CLICK
          tool: ANY_HOE
          drop: CARROT
          quantity: 1-4
          fortune_enhance: true
          replacementblock: "CARROTS@[age=0]"
          damagetool: 1
          sound: item.crop.plant
```
The same pattern works for **`POTATOES`** (age 7), **`BEETROOTS`** (age 3) and **`NETHER_WART`** (age 3); adjust the drops to match.

> Right-click is the better trigger for replanting. Harvesting by **breaking** the crop (with **`drop: DEFAULT`**) works too, but a player holding the mouse button can break the new seedling straight away, because crops break instantly.

## Spawners
**`SPAWNER@MOB`** matches a spawner of that mob type (Ex: **`SPAWNER@ZOMBIE`**). Use any name from [Creatures](https://github.com/CoolLord22/OtherDrops1.13/wiki/Creatures).

### Keeping a spawner item's mob when it's placed
A spawner item can carry a mob type (from **`drop: THIS`** on a spawner, or **`drop: SPAWNER@ZOMBIE`**), but Minecraft only applies it when an **op in creative mode** places it. Everyone else gets a pig spawner. This section puts the mob back for everyone - one section per mob type:
```yaml
    SPAWNER:
        - trigger: BLOCK_PLACE
          tool: "SPAWNER@ZOMBIE"
          replacementblock: "SPAWNER@ZOMBIE"
        - trigger: BLOCK_PLACE
          tool: "SPAWNER@SKELETON"
          replacementblock: "SPAWNER@SKELETON"
```

## Old format
Earlier versions used numbers and short names after **`@`** (Ex: **`WHEAT@7`**, **`OAK_STAIRS@NORTH`**). These still work, but are **deprecated and will be removed** in a future version. OtherDrops logs a warning for each one when the config loads, with the new format to use (Ex: **`WHEAT@7`** → **`WHEAT@[age=7]`**).

# Item data
Items can have a name, lore, enchantments, damage, colors, potion effects, patterns and more. The same format works everywhere an item is used: **`drop:`**, **`tool:`**, **`itemrequirement:`**, **`replacetool:`**, mob equipment and **`drops.keep`** / **`drops.remove`**. As a tool or requirement, the player's item must have **everything** you list. Anything you'd rather set up in game can be saved instead (see [Custom Items](https://github.com/CoolLord22/OtherDrops1.13/wiki/Custom-Items)).

```
ITEM@ENTRY!ENTRY!ENTRY~Name;lore line;lore line
```
- Entries go after **`@`**, separated by **`!`**, in **any order**.
- The name and lore go after **`~`**, with lore lines separated by **`;`**.
- Wrap the whole thing in quotes. It's required for hex colors and inside lists, and safer everywhere.

```yaml
          drop: "DIAMOND_SWORD@sharpness#5!unbreaking#3!HIDE_ENCHANTS~&bExcalibur;&7Forged in fire"
          drop: "LEATHER_HELMET@26!RED!protection#2"
```

> **The easiest way to write an item:** hold it and use **`/od id`** (or **`/od write`**). It prints the item in this format, ready to paste.

> An entry that doesn't make sense for the item (a typo, or a color on a sword) is skipped with a warning naming it when the config loads.

## For every item

| Entry                   | Example                                  | Notes                                                                                                                                                        |
|-------------------------|------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Enchantment             | **`sharpness#5`**                        | Minecraft's enchantment names (see **`known_lists/Enchantments.txt`**). On **`ENCHANTED_BOOK`** they're stored enchantments, usable in an anvil.             |
| Random level            | **`sharpness#1-5`**, **`sharpness#?`**   | A level range, or **`?`** for any valid level                                                                                                                |
| Random enchantment      | **`RANDOM`**                             | A random enchantment that fits the item                                                                                                                      |
| No enchantments (tools) | **`noench`**                             | As a tool: the item must have no enchantments                                                                                                                |
| Item flag               | **`HIDE_ENCHANTS`**                      | Spigot's [ItemFlags](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/ItemFlag.html)                                                            |
| Damage                  | **`15`**                                 | Durability already **lost**. On a diamond sword (1561), **`15`** leaves 1546. As a tool, a range works too: **`1500-1560`**.                                 |
| Name                    | **`~&bExcalibur`**                       | After **`~`**. Supports **`&`** color codes and [variables](https://github.com/CoolLord22/OtherDrops1.13/wiki/Actions#variables) (Ex: **`~&e%p's trophy`**). |
| Lore                    | **`~&bExcalibur;&7Line one;&7Line two`** | Each line after **`;`**, following the name                                                                                                                  |

> In names and lore, **`_`** becomes a space. Use **`&_`** for a real underscore, and **`&/`** for a slash (in drops, a plain **`/`** separates the quantity and chance). Two **`;`** in a row (**`;;`**) add an empty lore line, useful for spacing.

> As a **tool**, enchantments must match exactly by default (see **`enchantments_restrict_matching`** in the [Global Configuration](https://github.com/CoolLord22/OtherDrops1.13/wiki/Global-Configuration#enchantments)). A name or lore must match exactly; **`~`** on its own means "no custom name".

> **Damage on tools:** a single number only matches exactly that much damage, so use a range. A diamond pickaxe has 1561 durability, so **`DIAMOND_PICKAXE@1500-1560`** matches one with 61 or fewer uses left:
> ```yaml
>     ANY_BLOCK:
>         - tool: DIAMOND_PICKAXE@1500-1560
>           message: "&cYour pickaxe is about to break!"
> ```

> Groups like **`ANY_SWORD`** only check the item type and ignore everything after **`@`** (see [tool](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#tool)).

## For specific items

| Items                                                                | Entry                               | Example                                                      |
|----------------------------------------------------------------------|-------------------------------------|--------------------------------------------------------------|
| Leather armor, leather horse armor, wolf armor, potions, filled maps | Color: a dye color or hex           | **`RED`**, **`light_blue`**, **`#3366FF`**                   |
| Potions, splash/lingering potions, tipped arrows, suspicious stew    | Effect: **`EFFECT@DURATION@LEVEL`** | **`strength@1200@2`**                                        |
| Firework rockets, firework stars                                     | Explosion                           | **`effect=BALL_LARGE:RED,ORANGE:fade=YELLOW:flicker:trail`** |
| Firework rockets                                                     | Flight duration                     | **`power=2`**                                                |
| Written and writable books                                           | Title, author, pages                | **`title=Welcome`**, **`author=Server`**, **`page=Hello\!`** |
| Banners                                                              | A pattern (in order)                | **`pattern=RED:STRIPE_TOP`**                                 |
| Armor                                                                | Armor trim                          | **`trim=gold:coast`**                                        |
| Bundles                                                              | Contents                            | **`contents=DIAMOND*3,EMERALD,OD_ITEM@coin*2`**              |
| Crossbows                                                            | Loaded projectiles                  | **`charged=ARROW`**, **`charged=FIREWORK_ROCKET`**           |
| Filled maps                                                          | Which map                           | **`map=12`**                                                 |
| Tropical fish buckets                                                | Pattern, body color, pattern color  | **`fish=KOB:ORANGE:WHITE`**                                  |
| Spawners                                                             | The mob it spawns                   | **`ZOMBIE`**                                                 |
| Player heads                                                         | Whose head                          | **`Notch`**, **`%v`**, a skin URL                            |

### Colors
A dye color (**`RED`**, **`LIGHT_BLUE`**, **`PINK`**…, in any case) or a hex color (**`#3366FF`**). Wrap hex colors in quotes, since YAML treats **`#`** as a comment.
```yaml
          drop: "LEATHER_CHESTPLATE@RED"
          drop: "LEATHER_BOOTS@#3366FF!2"           # blue, slightly damaged
          drop: "LEATHER_HORSE_ARMOR@light_blue"
```

### Potion effects
**`EFFECT@DURATION@LEVEL`**: duration in ticks (20 ticks = 1 second, default 100), level from 1 (default 1). Use Minecraft's effect names (**`strength`**, **`slowness`**, **`haste`**…). Add a color for the potion's liquid.
```yaml
          drop: "POTION@pink!strength@1200@2!regeneration@600@1~&dEpic Potion"
          drop: "SUSPICIOUS_STEW@night_vision@200"
```
> On 1.17, use the older effect names instead (Ex: **`INCREASE_DAMAGE`** for strength, **`SLOW`** for slowness).

> **Tipped arrows** show only **1/8** of the duration in their tooltip (**`TIPPED_ARROW@slowness@200`** shows about 1 second). That's how Minecraft displays arrow effects; the full duration you wrote is what's applied.

### Fireworks
**`effect=`** describes one explosion. Its parts are separated by **`:`**, in any order:
- a shape: **`BALL`**, **`BALL_LARGE`**, **`STAR`**, **`BURST`** or **`CREEPER`** (default **`BALL`**),
- one or more colors, separated by **`,`**,
- **`fade=`** colors,
- **`flicker`** and/or **`trail`**.

Rockets can have several **`effect=`** entries, plus **`power=`** (1-3, how high they fly). A plain color (**`FIREWORK_ROCKET@LIME`**) is a shortcut for a simple explosion in that color.
```yaml
          drop: "FIREWORK_ROCKET@power=2!effect=STAR:YELLOW:trail!effect=BALL:RED,WHITE:fade=BLUE"
```

### Books
**`title=`**, **`author=`** and one **`page=`** per page. Text supports **`&`** color codes. For an exclamation mark in the text, write **`\!`** and wrap the whole thing in **single** quotes (in double quotes, YAML rejects **`\!`**).
```yaml
          drop: 'WRITTEN_BOOK@title=Welcome!author=Server!page=Welcome to the server\!!page=Have fun.'
```

### Banners and armor trims
Banner patterns are applied in the order written, on top of the banner's own color (**`RED_BANNER`**…). Pattern names are Spigot's [PatternTypes](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/block/banner/PatternType.html). Armor trims use Minecraft's names for the [trim material and pattern](https://minecraft.wiki/w/Smithing_Template).
```yaml
          drop: "WHITE_BANNER@pattern=RED:STRIPE_TOP!pattern=BLACK:BORDER"
          drop: "DIAMOND_CHESTPLATE@trim=gold:coast!protection#4"
```

### Bundles and crossbows
List the items inside, separated by **`,`**, with **`*N`** for a count. Each one is a full item, so item data and [saved items](https://github.com/CoolLord22/OtherDrops1.13/wiki/Custom-Items) work too. A crossbow with **`*3`** is loaded with three projectiles (pair it with **`multishot#1`**).
```yaml
          drop: "BUNDLE@contents=DIAMOND*3,EMERALD,OD_ITEM@coin"
          drop: "CROSSBOW@charged=TIPPED_ARROW@slowness@2000@1*3!multishot#1"
          drop: 'BUNDLE@contents=DIAMOND_SWORD@sharpness#5\!unbreaking#3,EMERALD*2'
```
> An item inside another item can't use **`,`** (it separates the list) or **`;`** (lore lines), so nested items can't have lore. Between a nested item's **own** entries, write **`\!`** - and wrap the whole thing in **single** quotes, since YAML rejects **`\!`** inside double quotes. **`/od id`** writes nested items this way, ready to paste.

### Player heads
The player's name, **`%v`** for the victim, or a skin texture URL. With **`%v`**, a player drops their own head.
```yaml
    PLAYER:
        - drop: PLAYER_HEAD@%v
          chance: 10%
          message.server: "&c%p collected %v's head!"
```
> Skin URLs (**`PLAYER_HEAD@https://textures.minecraft.net/texture/…`**) need 1.18.1 or newer.

> For **mobs**, **`%v`** can currently show the default skin. Use the mob's own head item instead (**`CREEPER_HEAD`**, **`ZOMBIE_HEAD`**, **`SKELETON_SKULL`**, **`WITHER_SKELETON_SKULL`**, **`PIGLIN_HEAD`**, **`DRAGON_HEAD`**), or a skin URL. Hold any head and use **`/od id`** to get its URL.

### Other items
- **Spawners:** **`SPAWNER@ZOMBIE`** spawns that mob once placed. Outside creative mode, Minecraft drops the mob on placement unless you add the [placement section](#keeping-a-spawner-items-mob-when-its-placed).
- **Filled maps:** **`FILLED_MAP@map=12`** shows map number 12.
- **Tropical fish buckets:** **`TROPICAL_FISH_BUCKET@fish=KOB:ORANGE:WHITE`** (pattern, body color, pattern color).