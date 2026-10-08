This page covers **blocks**: how to write them, block groups and tags, and block states (fully grown crops, full beehives, stairs facing a certain way…). Blocks are a type of **target** (something broken, clicked, placed, grown…). A block in a player's hand or in a **`drop:`** is an **item**: see [Items](https://github.com/CoolLord22/OtherDrops1.13/wiki/Items). For how names, groups and data work in general, see [Targets & Tools](https://github.com/CoolLord22/OtherDrops1.13/wiki/Targets-and-Tools).

On this page: [Block names](#block-names) · [Block groups](#block-groups) · [Block tags](#block-tags) · [Block states](#block-states) · [Changing a block's state](#changing-a-blocks-state) · [Spawners](#spawners)

# Block names
Use Minecraft's own block IDs, in any case. They're the same names as in **`/setblock`**, without the **`minecraft:`** prefix: **`minecraft:diamond_ore`** → **`DIAMOND_ORE`**.

```yaml
    DIAMOND_ORE:
        - tool: NETHERITE_PICKAXE
          drop: [DEFAULT, EMERALD]
          chance: 5%
```
- The full list for your server version can be found in the generated **`known_lists/Material.txt`** file, or on Spigot's [Material list](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html).
- Look at a block and run **`/od id`** to see its name and current state.

> Some pre-1.13 names (Ex: **`GOLD_SPADE`**) still work for backwards compatibility, but always try to use the modern name.

# Block groups
Material groups match multiple blocks at once: as a **target**, a group matches any of its members. The same groups also work as [item groups](https://github.com/CoolLord22/OtherDrops1.13/wiki/Items#item-groups) in **`tool:`** and **`drop:`** (Ex: **`drop: ANY_LOGS`** drops one random log item).

| Group                    | Contains                                          |
|--------------------------|---------------------------------------------------|
| **`ANY_LOGS`**           | Every log, including stripped logs                |
| **`ANY_LEAVES`**         | Every type of leaves                              |
| **`ANY_SIGN`**           | Every sign, wall sign and hanging sign            |
| **`ANY_RAIL`**           | Rail, powered rail, detector rail, activator rail |
| **`ANY_PISTON`**         | Piston, sticky piston and piston parts            |
| **`ANY_REDSTONE_TORCH`** | Redstone torch and redstone wall torch            |
| **`ANY_BLOCK`**          | Every block                                       |

> Groups are built from the materials your server knows about, so new logs, signs and so on are included automatically on newer versions.

```yaml
    ANY_LOGS:             # Any log when broken with an axe
        - tool: ANY_AXE   # has a chance to drop a stick
          drop: STICK
          chance: 10%
```

# Block tags
Every Minecraft block tag is also available as a group, named **`TAG_`** followed by the tag's name in upper case. As a **target**, a tag matches any of its blocks. Like groups, tags also work in **`tool:`** and **`drop:`** as items (**`drop: TAG_FLOWERS`** drops one random flower; **`EVERY_TAG_…`** or **`^TAG_…`** drops all of them). Some examples:

| Minecraft tag                | OtherDrops group           | Contains                             |
|------------------------------|----------------------------|--------------------------------------|
| `minecraft:logs`             | **`TAG_LOGS`**             | All logs and wood                    |
| `minecraft:wool`             | **`TAG_WOOL`**             | All wool colors                      |
| `minecraft:flowers`          | **`TAG_FLOWERS`**          | All flowers                          |
| `minecraft:crops`            | **`TAG_CROPS`**            | Wheat, carrots, potatoes, beetroots… |
| `minecraft:mineable/pickaxe` | **`TAG_MINEABLE/PICKAXE`** | Everything best mined with a pickaxe |

All tag groups for your server are listed in **`known_lists/Tags.txt`**. The [Minecraft Wiki](https://minecraft.wiki/w/Tag) describes what each tag contains.

> Tags with a **`/`** in their name (like **`TAG_MINEABLE/PICKAXE`**) work as targets and tools, but not in **`drop:`**, where **`/`** separates the quantity and chance.

```yaml
    TAG_CROPS:                        # Every crop when broken with a hoe
        - tool: ANY_HOE               # drops vanilla loot plus bone meal
          drop: [DEFAULT, BONE_MEAL]
          chance: 5%
```

# Block states
Add the block's state after **`@`**, in square brackets **`[state]`**. This is the same format Minecraft uses in commands like **`/setblock`** and on the F3 debug screen:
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
- If a property or value doesn't exist for that block, a warning is logged when the config loads and that drop section is skipped.
> ⚠️ **The whole string must be wrapped in quotes** (**`"WHEAT@[age=7]"`**). The brackets otherwise confuse YAML inside lists like **`drop: [...]`**. 

### Finding a block's states
- **In game:** look at the block and press **F3**. Its states are listed on the right, under **Targeted Block**. **`/od id`** shows them too.
- **With commands:** type **`/setblock ~ ~ ~ minecraft:wheat[`** and use tab completion.
- **Online:** each block's page on the [Minecraft Wiki](https://minecraft.wiki/) has a **Block states** section.

### Common examples
| Target                                                                                                   | Matches                             |
|----------------------------------------------------------------------------------------------------------|-------------------------------------|
| **`"WHEAT@[age=7]"`** (also **`CARROTS`**, **`POTATOES`**: 0-7; **`BEETROOTS`**, **`NETHER_WART`**: 0-3) | Fully grown crops                   |
| **`"SWEET_BERRY_BUSH@[age=3]"`**                                                                         | A bush with ripe berries            |
| **`"CAVE_VINES@[berries=true]"`**                                                                        | Glow berry vines with berries       |
| **`"COCOA@[age=2]"`**                                                                                    | Ripe cocoa pods                     |
| **`"BEEHIVE@[honey_level=5]"`** (also used by **`BEE_NEST`**)                                            | A hive full of honey                |
| **`"WATER_CAULDRON@[level=3]"`**                                                                         | A full water cauldron               |
| **`"COMPOSTER@[level=8]"`**                                                                              | A composter with bone meal ready    |
| **`"FARMLAND@[moisture=7]"`**                                                                            | Watered farmland                    |
| **`"REDSTONE_ORE@[lit=true]"`**                                                                          | Glowing redstone ore                |
| **`"CAMPFIRE@[lit=false]"`**                                                                             | An unlit campfire                   |
| **`"OAK_DOOR@[open=true]"`**                                                                             | An open door                        |
| **`"NOTE_BLOCK@[instrument=harp,note=12]"`**                                                             | A note block set to a specific note |
| **`"RESPAWN_ANCHOR@[charges=4]"`**                                                                       | A fully charged respawn anchor      |

### Old format
Earlier versions used numbers and short names after **`@`** (Ex: **`WHEAT@7`**, **`OAK_STAIRS@NORTH`**). These still work, but are **deprecated and will be removed** in a future version. OtherDrops logs a warning for each one when the config loads, with the new format to use (Ex: **`WHEAT@7`** → **`WHEAT@[age=7]`**).

# Changing a block's state
**[`replacementblock`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Actions#replacementblock)** action accepts the same format:
```yaml
    "BEEHIVE@[honey_level=5]":
      - trigger: RIGHT_CLICK
        tool: GLASS_BOTTLE
        replacementblock: "BEEHIVE@[honey_level=0]"
```
> ⚠️ Properties you don't list are set to the block's default, not kept from the old block. Above, the beehive would end up facing north. List every property you care about (Ex: **`"BEEHIVE@[honey_level=0,facing=east]"`**).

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

# Spawners
**`SPAWNER@MOB`** matches a spawner of that mob type (Ex: **`SPAWNER@ZOMBIE`**). Use any name from [Mobs](https://github.com/CoolLord22/OtherDrops1.13/wiki/Mobs).

**`drop: THIS`** on a spawner or trial spawner gives a spawner item that keeps its mob, and on a beehive or bee nest keeps the bees and honey level, like Silk Touch.

### Keeping a spawner item's mob when it's placed
A spawner item can carry a mob type (from **`drop: THIS`** on a spawner, or **`drop: SPAWNER@ZOMBIE`**), but Minecraft only applies it when an **op in creative mode** places it. Everyone else gets an empty spawner. This section puts the mob back for everyone - one section per mob type:
```yaml
    SPAWNER:
        - trigger: BLOCK_PLACE
          tool: "SPAWNER@ZOMBIE"
          replacementblock: "SPAWNER@ZOMBIE"
        - trigger: BLOCK_PLACE
          tool: "SPAWNER@SKELETON"
          replacementblock: "SPAWNER@SKELETON"
```
