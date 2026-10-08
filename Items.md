This page covers **items**: how to write them, item groups and tags, personalizing item data (enchantments, names, lore, colors, potions…), and ready-made items saved in game or from other plugins. Items can be **tools** (something held, used, eaten, dropped…) and **drops**, and are used by **`itemrequirement`**, **`replacetool`** and mob equipment. For how names, groups and data work in general, see [Targets & Tools](Targets-and-Tools).

On this page: [Item names](#item-names) · [Item groups](#item-groups) · [Item tags](#item-tags) · [Item data](#item-data) · [Saved & plugin items](#saved--plugin-items)

# Item names
Use Minecraft's own item IDs, in any case. They're the same names as in **`/give`**, without the **`minecraft:`** prefix: **`minecraft:golden_apple`** → **`GOLDEN_APPLE`**.

```yaml
    PLAYER:
        - trigger: CONSUME_ITEM
          tool: GOLDEN_APPLE
          message: "&6Shiny!"
```
- The full list for your server version can be found in the generated **`known_lists/Material.txt`** file, or on Spigot's [Material list](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html).
- Every block also counts an item (Ex: **`tool: STONE`** means holding stone). Some blocks have a different item name: redstone dust is **`REDSTONE`**, wheat crops are **`WHEAT_SEEDS`**.
- Hold an item and run **`/od id`** to see exactly how to write it, with all its data.

> Some pre-1.13 names (Ex: **`GOLD_SPADE`**) still work for backwards compatibility, but always try to use the modern name.

# Item groups
Material groups match many items at once. As a **tool**, a group matches any of its members. As a **drop**, **`ANY_…`** drops **one** random member, and **`EVERY_…`** (or **`^ANY_…`**) drops **all** of them.

| Group                                                                              | Contains                                                                                              |
|------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| **`ANY_PICKAXE`**, **`ANY_AXE`**, **`ANY_SHOVEL`**, **`ANY_HOE`**, **`ANY_SWORD`** | Every tool of that type (wood to netherite)                                                           |
| **`ANY_BUCKET`**                                                                   | Filled buckets: water, lava, milk, powder snow, fish… (**not** the empty **`BUCKET`**)                |
| **`ANY_TOOL`**                                                                     | All above tools, swords and filled buckets, plus `FLINT_AND_STEEL`, `BOW`, `FISHING_ROD` and `SADDLE` |
| **`ANY_HELMET`**, **`ANY_CHESTPLATE`**, **`ANY_LEGGINGS`**, **`ANY_BOOTS`**        | Every armor piece of that type                                                                        |
| **`ANY_ARMOR`**                                                                    | All four armor groups above                                                                           |
| **`ANY_WEAPON`**                                                                   | Swords, bow and arrow                                                                                 |
| **`ANY_RECORD`**                                                                   | All music discs                                                                                       |
| **`ANY_PROJECTILE`**                                                               | Fire charge, snowball, egg, arrow, fishing rod, ender pearl (as items)                                |
| **`ANY_LOGS`**                                                                     | Every log, including stripped logs                                                                    |
| **`ANY_LEAVES`**                                                                   | Every type of leaves                                                                                  |
| **`ANY_SIGN`**                                                                     | Every sign, wall sign and hanging sign                                                                |
| **`ANY_RAIL`**                                                                     | Rail, powered rail, detector rail, activator rail                                                     |
| **`ANY_PISTON`**                                                                   | Piston, sticky piston and piston parts                                                                |
| **`ANY_REDSTONE_TORCH`**                                                           | Redstone torch and redstone wall torch                                                                |
| **`ANY_BLOCK`**                                                                    | Every block                                                                                           |
| **`ANY_ITEM`**                                                                     | Every item that isn't also a block                                                                    |


Block groups (**`ANY_LOGS`**, **`ANY_LEAVES`**…) work as items too; see [block groups](Blocks#block-groups).

> ⚠️ Groups only check the **type** of item. Enchantments, names and lore added to a group are ignored: **`tool: ANY_PICKAXE@silk_touch#1`** will still match any pickaxe. List the exact item instead (Ex: **`tool: [DIAMOND_PICKAXE@silk_touch#1, NETHERITE_PICKAXE@silk_touch#1]`**).

> Groups are built from the materials your server knows about, so new tools and items are included automatically on newer versions.

```yaml
    GRAVEL:
        - drop: ANY_RECORD          # one random music disc
          chance: 0.1%
```

# Item tags
Every Minecraft item tag is also usable a group, named **`TAG_`** followed by the tag's name in upper case (Ex: **`TAG_SWORDS`**, **`TAG_ARROWS`**, **`TAG_COALS`**). They work as tools and drops, like the groups above; as a drop, **`EVERY_TAG_…`** (or **`^TAG_…`**) gives all of them. All tags for your server are listed in **`known_lists/Tags.txt`**; see [block tags](Blocks#block-tags) for more on how tags work.

```yaml
    ANY_BLOCK:
        - trigger: RIGHT_CLICK
          tool: TAG_ARROWS
          message: "&7That's an arrow, not a wand."
```

# Item data
Items can have a name, lore, enchantments, damage, colors, potion effects, patterns and more. The same format works everywhere an item is used: **`drop:`**, **`tool:`**, **`itemrequirement:`**, **`replacetool:`**, mob equipment and **`drops.keep`** / **`drops.remove`**. As a tool or requirement, the player's item must have **everything** you list. Anything you'd rather set up in game can be [saved](#saved-items-od_item) instead.

```
ITEM@ENTRY!ENTRY!ENTRY~Name;lore line;lore line
```
- Data entries go after **`@`**, separated by **`!`**, in **any order**.
- The name and lore go after **`~`**, with lore lines separated by **`;`**.
- Wrap the whole thing in quotes. It's required for hex colors and inside lists, and safer everywhere.

```yaml
          drop: "DIAMOND_SWORD@sharpness#5!unbreaking#3!HIDE_ENCHANTS~&bExcalibur;&7Forged in fire"
          drop: "LEATHER_HELMET@26!RED!protection#2"
```

> **The easiest way to write an item:** hold it and use **`/od id`** (or **`/od write`**). It prints the item in this format, ready to paste.

> An entry that doesn't make sense for the item (a typo, or a color on a sword) is skipped with a warning naming it when the config loads.

## For every item
You can specify various forms of data including:

| Entry                   | Example                                  | Notes                                                                                                                                            |
|-------------------------|------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| Enchantments            | **`sharpness#5`**                        | Minecraft's enchantment names (see **`known_lists/Enchantments.txt`**). On **`ENCHANTED_BOOK`** they're stored enchantments, usable in an anvil. |
| Random levels           | **`sharpness#1-5`**, **`sharpness#?`**   | A level range, or **`?`** for any valid level                                                                                                    |
| Random enchantments     | **`RANDOM`**                             | A random enchantment that fits the item                                                                                                          |
| No enchantments (tools) | **`noench`**                             | As a tool: the item must have no enchantments                                                                                                    |
| Item flags              | **`HIDE_ENCHANTS`**                      | Spigot's [ItemFlags](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/ItemFlag.html)                                                |
| Damage (durability)     | **`15`**                                 | Durability already **lost**. On a diamond sword (1561), **`15`** leaves 1546. As a tool, a range works too: **`1500-1560`**.                     |
| Display name            | **`~&bExcalibur`**                       | After **`~`**. Supports **`&`** color codes and [variables](Actions#variables) (Ex: **`~&e%p's trophy`**).                                       |
| Lore text               | **`~&bExcalibur;&7Line one;&7Line two`** | Each line after **`;`**, following the name                                                                                                      |

> In names and lore, **`_`** characters become spaces. Use **`&_`** to type real underscores. 
>
> In drops a plain **`/`** separates the quantity and chance values. Use **`&/`** for literal slash. 
> 
> For lore, two **`;`** in a row (**`;;`**) adds an empty line, useful for spacing.

> As a **tool**, enchantments must match exactly by default (see **`enchantments_restrict_matching`** in the [Global Configuration](Global-Configuration#enchantments)). A name or lore must match exactly; **`~`** on its own means "no custom name".

> **Damage on tools:** a single number only matches exactly that much damage. This entry also supports a range. A diamond pickaxe has 1561 durability, so **`DIAMOND_PICKAXE@1500-1560`** matches one with 61 or fewer uses left:
> ```yaml
>     ANY_BLOCK:
>         - tool: DIAMOND_PICKAXE@1500-1560
>           message: "&cYour pickaxe is about to break!"
> ```

> Groups like **`ANY_SWORD`** only check the item type and ignore everything after **`@`** (see [item groups](#item-groups)).

## For specific items

| Items                                                                | Entry                                      | Example                                                      |
|----------------------------------------------------------------------|--------------------------------------------|--------------------------------------------------------------|
| Leather armor, leather horse armor, wolf armor, potions, filled maps | Color: a dye color or hex                  | **`RED`**, **`light_blue`**, **`#3366FF`**                   |
| Potions, splash/lingering potions, tipped arrows, suspicious stew    | Potion Effect: **`EFFECT@DURATION@LEVEL`** | **`strength@1200@2`**                                        |
| Firework rockets, firework stars                                     | Explosion                                  | **`effect=BALL_LARGE:RED,ORANGE:fade=YELLOW:flicker:trail`** |
| Firework rockets                                                     | Flight duration                            | **`power=2`**                                                |
| Written and writable books                                           | Title, author, pages                       | **`title=Welcome`**, **`author=Server`**, **`page=Hello\!`** |
| Banners                                                              | A pattern (in order)                       | **`pattern=RED:STRIPE_TOP`**                                 |
| Armor                                                                | Armor trim                                 | **`trim=gold:coast`**                                        |
| Bundles                                                              | Contents                                   | **`contents=DIAMOND*3,EMERALD,OD_ITEM@coin*2`**              |
| Crossbows                                                            | Loaded projectiles                         | **`charged=ARROW`**, **`charged=FIREWORK_ROCKET`**           |
| Filled maps                                                          | Which map                                  | **`map=12`**                                                 |
| Tropical fish buckets                                                | Pattern, body color, pattern color         | **`fish=KOB:ORANGE:WHITE`**                                  |
| Spawners                                                             | The mob it spawns                          | **`ZOMBIE`**                                                 |
| Player heads                                                         | Whose head                                 | **`Notch`**, **`%v`**, a skin URL                            |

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
List the items inside, separated by **`,`**, with **`*N`** for a count. Each one is a full item, so item data and [saved items](#saved-items-od_item) work too. A crossbow with **`*3`** is loaded with three projectiles (pair it with **`multishot#1`**).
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
- **Spawners:** **`SPAWNER@ZOMBIE`** spawns that mob once placed. Outside creative mode, Minecraft drops the mob on placement unless you add the [placement section](Blocks#keeping-a-spawner-items-mob-when-its-placed).
- **Filled maps:** **`FILLED_MAP@map=12`** shows map number 12.
- **Tropical fish buckets:** **`TROPICAL_FISH_BUCKET@fish=KOB:ORANGE:WHITE`** (pattern, body color, pattern color).

# Saved & plugin items
Besides writing an item's data string out in full, OtherDrops can use three kinds of "ready-made" items:

| Identifier                             | What it is                                                 | Requires                                                              |
|----------------------------------------|------------------------------------------------------------|-----------------------------------------------------------------------|
| **`OD_ITEM@<key>`**                    | Any item you saved in-game with **`/od saveitem`**         | —                                                                     |
| **`NAMESPACE_ITEM@<namespace>:<key>`** | The result of a custom recipe registered by another plugin | A plugin that registers recipes with Bukkit                           |
| **`MYTHIC_ITEM@<name>`**               | An item defined in MythicMobs                              | [MythicMobs](https://www.spigotmc.org/resources/mythicmobs.5702/) 5.x |

All three can be used anywhere an item is accepted:

| Parameter                       | Example                                        |
|---------------------------------|------------------------------------------------|
| **`drop:`**                     | `drop: OD_ITEM@greatsword`                     |
| **`tool:`** / **`toolexcept:`** | `tool: MYTHIC_ITEM@SkeletonKingSword`          |
| **`itemrequirement:`**          | `itemrequirement: OD_ITEM@ancient_key/q#1`     |
| **`replacetool:`**              | `replacetool: OD_ITEM@cracked_pickaxe`         |
| **`/od drop`**                  | `/odd NAMESPACE_ITEM@customrecipes:customlock` |

> Quantity and chance work the same as for normal items: **`drop: OD_ITEM@greatsword/2/10%`**, or with the **`quantity:`** and **`chance:`** parameters.  As a tool, **`tool: OD_ITEM@coin/5`** requires holding at least 5.

## Saved items (`OD_ITEM`)
Instead of writing long item strings like `DIAMOND_SWORD@!sharpness#5!unbreaking#3!~&6Greatsword;&7Forged in fire`, you can make the item in-game (with an anvil, another plugin, commands, etc.) and save it.

1. Hold the item in your **main hand**.
2. Run **`/od saveitem <key>`** (shortcut **`/odsi`**, permission `otherdrops.admin.saveitem`). Example: `/odsi greatsword`
3. Use **`OD_ITEM@greatsword`** in your drops file.
4. Run **`/od reload`** if you already had it in a drops file before saving.

Everything about the item is saved: name, lore, enchantments, attributes, item flags, custom model data, and anything else stored on it.

> Keys are **not case-sensitive** (they are always stored in lowercase). Saving with a key that already exists **replaces** the old item.

Saved items are stored in **`plugins/OtherDrops/ODItems.yml`**:
```yaml
greatsword:
  ==: org.bukkit.inventory.ItemStack
  v: 3218
  type: DIAMOND_SWORD
  meta:
    ==: ItemMeta
    meta-type: UNSPECIFIC
    display-name: '["",{"text":"Greatsword","italic":false,"color":"gold"}]'
    ...
```
> **⚠️ Do not edit `ODItems.yml` by hand.** It is written by Minecraft's own item serializer and is easy to break. To change an item, hold the new version and run `/od saveitem` again with the same key.

### How saved items are matched as tools
When a saved item is used as a **`tool:`**, the player's item must:
- be the same material, **and**
- have the exact same name, lore, enchantments, flags and other data as the saved item.

Durability is ignored, so a damaged sword still matches. Attribute modifiers are compared by amount, operation and slot (their internal IDs are ignored). If the saved item has no custom data at all, any item of that material matches.


## Custom recipe items (`NAMESPACE_ITEM`)
If another plugin adds custom recipes through Bukkit (Ex: Mehboss's [CustomRecipes](https://www.spigotmc.org/resources/%E2%96%BA%E2%96%BA-customrecipes-1-8-x-1-21-x-advanced-recipes-made-easy-%E2%97%84%E2%97%84.36925/)), OtherDrops can drop or check for the **result** of that recipe:
```
NAMESPACE_ITEM@<namespace>:<recipe key>
```
The namespace is usually the plugin's name, and the key is the recipe's name. Both are lowercase. If you're not sure what they are, the other plugin's config or **`/minecraft:recipe give @s`** tab-completion will show the full `namespace:key`.

A warning is printed in console if the recipe can't be found (for example, if the other plugin loads its recipes after OtherDrops).

## Mythic items (`MYTHIC_ITEM`)
Requires [MythicMobs](https://www.spigotmc.org/resources/mythicmobs.5702/) 5.x. 

Use **`MYTHIC_ITEM@<name>`**, where `<name>` is the item's internal name from your MythicMobs item config.

> Mythic items are matched as tools the same way as [saved items](#how-saved-items-are-matched-as-tools). Items with randomized stats or lore will only match if the player's copy is identical to the default.

## Examples
### Example: key and lock
Right-clicking any block while holding a saved key gives the player a custom lock from another plugin's recipe.
```yaml
    ANY_BLOCK:
        - trigger: RIGHT_CLICK
          tool: OD_ITEM@customkey
          drop: NAMESPACE_ITEM@customrecipes:customlock
          consumetool: 1
          message: "&aThe key turned into a lock!"
```

### Example: rare boss loot
The Skeletal Knight has a 5% chance to drop its sword and always drops a saved trophy item.
```yaml
    MYTHIC_MOB@SkeletalKnight:
        - drop: MYTHIC_ITEM@SkeletonKingSword
          chance: 5
          message.server: "&6%p has claimed the Skeleton King's sword!"
        - drop: OD_ITEM@knight_trophy
```
