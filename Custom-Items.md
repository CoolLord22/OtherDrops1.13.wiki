Besides normal items (see [Material List](https://github.com/CoolLord22/OtherDrops1.13/wiki/Material-List) and the [FAQ](https://github.com/CoolLord22/OtherDrops1.13/wiki/Frequently-Asked-Questions-(FAQ)) for the `ITEM@!ENCHANT#LEVEL!~Name;Lore` format), OtherDrops can use three kinds of "ready-made" items:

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
| **`/od drop`**                  | `/odd NAMESPACE_ITEM@customrecipes:customlock` |

> Quantity and chance work the same as normal items: **`drop: OD_ITEM@greatsword/2/10%`**, or with the **`quantity:`** and **`chance:`** parameters.

<!-- REVIEW (CoolLord22): replacetool does NOT support these items. ToolDamage.replaceItem calls
     ODItem.getMaterial(), which is null for a saved ItemStack, so "replacetool: OD_ITEM@x" would break.
     Not listed above on purpose. -->

# Saved items (OD_ITEM)
Instead of writing long item strings like `DIAMOND_SWORD@!sharpness#5!unbreaking#3!~&6Greatsword;&7Forged in fire`, you can make the item in-game (with an anvil, another plugin, commands, etc.) and save it.

1. Hold the item in your **main hand**.
2. Run **`/od saveitem <key>`** (shortcut **`/odsi`**, permission `otherdrops.admin.saveitem`). Example: `/odsi greatsword`
3. Use **`OD_ITEM@greatsword`** in your drops file.
4. Run **`/od reload`** if you already had it in a drops file before saving.

Everything about the item is saved: name, lore, enchantments, attributes, item flags, custom model data, and anything else stored on it.

> **Important:** the saved item keeps the **stack size** you were holding. If you saved a stack of 16, every drop of `OD_ITEM@key` gives 16. Save a single item unless you want a full stack each time.

> Keys are **not case-sensitive** (they are stored in lowercase). Saving with a key that already exists **replaces** the old item.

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
**⚠️ Do not edit `ODItems.yml` by hand.** It is written by Minecraft's own item serializer and is easy to break. To change an item, hold the new version and run `/od saveitem` again with the same key.

## How saved items are matched as tools
When a saved item is used as a **`tool:`**, the player's item must:
- be the same material, **and**
- have the exact same name, lore, enchantments, flags and other data as the saved item.

Durability is ignored, so a damaged sword still matches. Attribute modifiers are compared by amount, operation and slot (their internal IDs are ignored). If the saved item has no custom data at all, any item of that material matches.


# Custom recipe items (NAMESPACE_ITEM)
If another plugin adds custom recipes through Bukkit (Ex: Mehboss's CustomRecipes), OtherDrops can drop or check for the **result** of that recipe:
```
NAMESPACE_ITEM@<namespace>:<recipe key>
```
The namespace is usually the plugin's name, and the key is the recipe's name. Both are lowercase. If you're not sure what they are, the other plugin's config or **`/minecraft:recipe give @s`** tab-completion will show the full `namespace:key`.

A warning is printed in console if the recipe can't be found (for example, if the other plugin loads its recipes after OtherDrops).

# MythicMobs
OtherDrops supports MythicMobs items and mobs. **MythicMobs support requires Spigot 1.17 or newer.**

## Mythic items
Use **`MYTHIC_ITEM@<name>`**, where `<name>` is the item's internal name from your MythicMobs item config.

> Mythic items are matched as tools the same way as [saved items](#how-saved-items-are-matched-as-tools). Items with randomised stats or lore will only match if the player's copy is identical to the default.

## Mythic mobs
Use **`MYTHIC_MOB@<name>`**, where `<name>` is the mob's internal name from your MythicMobs mob config. Use **`MYTHIC_MOB@ANY`** to match every MythicMob.

| Used as     | Result                                                                                 |
|-------------|----------------------------------------------------------------------------------------|
| Target      | The drop runs for that MythicMob (when it dies, is hit, is right-clicked, etc.)        |
| **`tool:`** | The drop only runs if that MythicMob caused it (Ex: a player hit **by** the MythicMob) |
| **`drop:`** | Spawns that MythicMob                                                                  |

# Examples

## Key and lock
Right-clicking any block while holding a saved key gives the player a custom lock from another plugin's recipe.
```yaml
    ANY_BLOCK:
        - trigger: RIGHT_CLICK
          tool: OD_ITEM@customkey
          drop: NAMESPACE_ITEM@customrecipes:customlock
          consumetool: 1
          message: "&aThe key turned into a lock!"
```

## Rare boss loot
The Skeletal Knight has a 5% chance to drop its sword and always drops a saved trophy item.
```yaml
    MYTHIC_MOB@SkeletalKnight:
        - drop: MYTHIC_ITEM@SkeletonKingSword
          chance: 5
          message.server: "&6%p has claimed the Skeleton King's sword!"
        - drop: OD_ITEM@knight_trophy
```

## Summoning altar
Right-clicking a lodestone while carrying a saved summoning scroll uses up the scroll and spawns a MythicMob.
```yaml
    LODESTONE:
        - trigger: RIGHT_CLICK
          itemrequirement: OD_ITEM@summoning_scroll/q#1
          drop: MYTHIC_MOB@SkeletalKnight
          message.world: "&c%p has summoned the Skeletal Knight!"
```

## Mythic attacks
Players hit by the Skeletal Knight take 2 extra damage (ignores armor), and players hit by any MythicMob are told about it.
```yaml
    PLAYER:
        - trigger: HIT
          tool: MYTHIC_MOB@SkeletalKnight
          damage.victim: 2
        - trigger: HIT
          tool: MYTHIC_MOB@ANY
          message.victim: "&cYou were hit by a MythicMob!"
```

## Right-click a MythicMob
```yaml
    MYTHIC_MOB@SkeletalKnight:
        - trigger: RIGHT_CLICK
          tool: MYTHIC_ITEM@SkeletonKingSword
          message: "&aThe knight bows to its king's blade."
```
