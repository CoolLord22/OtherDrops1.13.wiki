This page lists everything to check when updating an existing config to **OtherDrops 3.2.8**. Most old configs keep working: the old formats below still load, but log a **deprecation warning** that shows the new form. Update them when you can, since they'll be removed in a future version.

On this page: [Old formats](#old-formats-still-work-for-now) · [Removed](#removed) · [Behaviour changes](#behaviour-changes-to-check) · [After updating](#after-updating)

# Old formats (still work for now)

| Old                                       | New                                             | Notes                                                                                                   |
|-------------------------------------------|-------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| **`WHEAT@7`**                             | **`"WHEAT@[age=7]"`**                           | Block data now uses Minecraft's own block states. See [Block states](Blocks#block-states).              |
| **`OAK_STAIRS@NORTH`**                    | **`"OAK_STAIRS@[facing=north]"`**               | Only the properties you list are checked.                                                               |
| **`SPECIAL_LEAFDECAY`**                   | **`ANY_LEAVES`** with **`trigger: LEAF_DECAY`** | Or **`TAG_LEAVES`** for every leaf type.                                                                |
| **`WOLF@TAMED!!BABY`**, **`WOLF@!TAMED`** | **`"WOLF@TAMED!BABY"`**                         | Mob data is separated by a single **`!`**, in any order. See [Mob data](Mobs#mob-data).                 |
| **`DIAMOND_SWORD@!SHARPNESS#5~Name`**     | **`"DIAMOND_SWORD@sharpness#5~Name"`**          | Item data can be in any order; a leading **`!`** is no longer needed. See [Item data](Items#item-data). |

> Hold any item and run **`/od id`** to get it in the current format.

# Removed

| Removed                                                                           | Use instead                                                                                                                                                    |
|-----------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **`exclusive:`**                                                                  | **`weight:`** (pick one section out of several). **`exclusive`** is ignored, with a warning. See [weight](Drop-Selection#weight).                              |
| **`RICHRED`**, **`RICHGREEN`** and other named rich colors                        | Hex colors: **`"LEATHER_CHESTPLATE@#AA0000"`**                                                                                                                 |
| **`THIS`** in spawner and spawn egg names                                         | The mob name: **`SPAWNER@ZOMBIE`**, **`ZOMBIE_SPAWN_EGG`**                                                                                                     |
| A plain number on items without durability (**`STONE@3`**)                        | Nothing; it has no meaning on those items, and now logs a warning                                                                                              |
| Pre-1.13 names (**`GOLD_SPADE`**, **`LEAVES@BIRCH`**, **`PROJECTILE_SNOW_BALL`**) | Minecraft's current names: **`GOLDEN_SHOVEL`**, **`BIRCH_LEAVES`**, **`PROJECTILE_SNOWBALL`**. See [Blocks](Blocks#block-names) and [Items](Items#item-names). |

# Behaviour changes to check
These don't produce warnings, so check whether your config relies on the old behaviour.

**Drops**
- **`quantity:` rolls a drop's own chance once per repeat.** **`drop: IRON_INGOT/1/25%`** with **`quantity: 5`** now gives 0–5 iron instead of 0 or 5. For "all or nothing", put the amount in the drop: **`IRON_INGOT/5/25%`**.
- **`DEFAULT` inside lists** now keeps the vanilla drop (**`[DEFAULT, DIAMOND]`**, and **`DEFAULT`** picked from a **`{ }`** list). Before, the list could cancel it.
- **`drop: THIS`** gives the item you'd get with pick-block: crops give their seed or crop item, redstone dust gives redstone. Spawners keep their mob, and beehives keep their bees.
- **`potioneffect`** without a level now gives level I (was IV).

**Conditions**
- **Tools, `itemrequirement` and drop filters check all item data** you list, including colors, potion effects, books and heads. **`itemrequirement: LEATHER_HELMET@RED`** no longer accepts any leather helmet.
- **`itemrequirement` and `cooldown` only take effect when the section actually runs.** Items aren't taken, and cooldowns don't start, when the chance misses or another section wins a weighted or UNIQUE pick.
- **Conditions are checked from broadest to most specific**, with **`itemrequirement`** and **`cooldown`** last.
- **`PROJECTILE_ARROW` no longer matches tipped arrows.** Use **`PROJECTILE_TIPPED_ARROW`** too, or list all three arrow types.

**Triggers and actions**
- **Right-clicks are checked per hand.** With items in both hands, a section matching both runs twice; an empty hand is ignored. See [Hands](Triggers#block--entity-triggers).
- **`.radius` actions** (messages, potion effects, sounds, money…) now only reach players **within** **`action_radius`** in every direction.
- **`replacetool` on `RIGHT_CLICK`** swaps the tool one tick after the click; the rest of the section no longer waits.
- **`replacementblock`** on **`BREAK`** is applied one tick later, so **`drop: DEFAULT`** with a replacement (auto-replanting) now works. It also works with **`BLOCK_PLACE`**.

# After updating
1. Back up **`plugins/OtherDrops/`**.
2. Replace the jar and start the server (or **`/od reload`** after a restart).
3. Read the console: each deprecation warning names the old text and the new form to use.
4. Test your most important drops. Setting **`verbosity: highest`** shows why a section did or didn't run.

The full list of changes is in the [3.2.8 release notes](https://www.spigotmc.org/resources/otherdrops-updated.51793/updates).
