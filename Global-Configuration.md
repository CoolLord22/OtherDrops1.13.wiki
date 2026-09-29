This page covers **`plugins/OtherDrops/otherdrops-config.yml`**, which holds the global settings for OtherDrops. Your actual drops go in **`otherdrops-drops.yml`** (see [Home](https://github.com/CoolLord22/OtherDrops1.13/wiki)).

The file is generated on first start. After changing it, run **`/od reload`** (see [Commands and Permissions](https://github.com/CoolLord22/OtherDrops1.13/wiki/Commands-and-Permissions)).

> If you are upgrading from an old version, OtherDrops will still read an old **`otherblocks-globalconfig.yml`** if no `otherdrops-config.yml` exists. An old **`plugins/OtherDrops_1.13`** folder is automatically copied into **`plugins/OtherDrops`** on startup and then deleted.

# General
| Key                                | Default  | Usage                                                                                                                                                                  |
|------------------------------------|----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **`verbosity`**                    | `normal` | How much OtherDrops logs to console. Accepted values: **`low/normal/high/highest/extreme`**. Use `highest` or `extreme` when troubleshooting why a drop isn't working. |
| **`update_checker`**               | `true`   | Check for new versions on startup. Players with `otherdrops.admin.updates` are also told when they join.                                                               |
| **`restore_deleted_config_files`** | `true`   | Re-create the default config and include files if they are deleted.                                                                                                    |
| **`color_log_messages`**           | `true`   | Use colors in console messages.                                                                                                                                        |
| **`export_enum_lists`**            | `true`   | Write the lists of valid values to the **`known_lists/`** folder on startup (see [Known lists](#known-lists) below).                                                   |

# Drops
| Key                                  | Default | Usage                                                                                                                                                                                                |
|--------------------------------------|---------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **`customdropsforexplosions`**       | `true`  | Run your custom block drops when blocks are destroyed by explosions (TNT, creepers, etc).                                                                                                            |
| **`default_dropspread`**             | `true`  | `true` drops items as individual items (like lapis from lapis ore). `false` drops them as a single stack. Can be changed per drop with the **`dropspread:`** parameter.                              |
| **`disable_xp_on_non_default`**      | `false` | When `true`, vanilla XP from a mob is cancelled whenever the mob has a custom drop that doesn't include the default drop. You then need to add your own XP drop.                                     |
| **`item_falls_on_ground`**           | `true`  | When `false`, dropped items go directly into the player's inventory (anything that doesn't fit falls on the ground). Can be done per drop with **`flags: DROP_TO_INVENTORY`**.                       |
| **`allow_any_replacementblock`**     | `false` | Allow **`replacementblock:`** to use non-block items. These can crash clients, so leave this off unless you know what you're doing.                                                                  |
| **`primed_tnt`**                     | `false` | Allow blocks to drop primed TNT. Normally only mobs can drop it, since blocks dropping TNT can create a chain reaction that crashes the server. **Only change this if you know what you are doing!** |
| **`send_customblockbreak_to_mcmmo`** | `true`  | Intended to send cancelled custom block breaks to mcMMO so players still earn mcMMO XP.                                                                                                              |

<!-- REVIEW (CoolLord22): send_customblockbreak_to_mcmmo is read into OtherDropsConfig.globalCustomBlockBreakToMcmmo
     but nothing uses that value in 3.2.8, so it currently has no effect. Remove the row or re-wire the feature. -->

## Override defaults
These decide whether a drop **replaces** the normal (vanilla) drop or is added **on top** of it.

| Key                           | Default | Usage                                                                                                         |
|-------------------------------|---------|---------------------------------------------------------------------------------------------------------------|
| **`loot_overrides_default`**  | `true`  | Item and mob drops replace the vanilla drop. Use **`drop: [DEFAULT, ...]`** to keep the vanilla drop as well. |
| **`money_overrides_default`** | `false` | Money drops replace the vanilla drop.                                                                         |
| **`xp_overrides_default`**    | `false` | XP drops replace the vanilla drop.                                                                            |

> All three can also be set in the **`defaults:`** section of any drops file, which overrides the global value for that file only.

# Money
| Key                   | Default | Usage                                                                        |
|-----------------------|---------|------------------------------------------------------------------------------|
| **`money-precision`** | `2`     | Number of decimal places money drops are rounded to (also used in messages). |

Money requires [Vault](https://www.spigotmc.org/resources/vault.34315/) and an economy plugin. See [Customising Money & XP Drops](https://github.com/CoolLord22/OtherDrops1.13/wiki/Customising-Money-XP-Drops).

# Enchantments
| Key                                  | Default | Usage                                                                                                                                                                                                                                          |
|--------------------------------------|---------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **`enchantments_use_unsafe`**        | `false` | Allow any enchantment on any item (Ex: `DIRT@!sharpness#3`).                                                                                                                                                                                   |
| **`enchantments_ignore_level`**      | `false` | Allow enchantment levels above the vanilla maximum (Ex: `DIAMOND_PICKAXE@!efficiency#50`). **Requires `enchantments_use_unsafe: true`.**                                                                                                       |
| **`enchantments_restrict_matching`** | `true`  | When `true`, a **tool** must have *exactly* the enchantments you configured. For example, a tool set as `DIAMOND_PICKAXE@!fortune#3` will not match a pickaxe with fortune 3 **and** efficiency 5. Set to `false` to allow extra enchantments. |

# Region protection
| Key                      | Default | Usage                                                                                                                                                         |
|--------------------------|---------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **`enable_wg_matching`** | `false` | When `true`, every drop behaves as if it had **`flags: WORLDGUARD_BUILD_PERMISSION`**, so drops only happen where the player can build (requires WorldGuard). |

# Mobs & spawning
| Key                                         | Default | Usage                                                                                                                                                               |
|---------------------------------------------|---------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **`custom_spawn_limit`**                    | `300`   | OtherDrops stops spawning mobs from the **`MOB_SPAWN`** trigger when the world already has more living entities than this.                                          |
| **`spawntrigger_ignores_otherdrops_spawn`** | `true`  | Mobs spawned by OtherDrops itself don't fire the **`MOB_SPAWN`** trigger again. Setting this to `false` can cause infinite spawn loops! *(not in the default file)* |
| **`match_mob_by_name_only`**                | `true`  | Compare mob types by name rather than by internal type. Leave this alone unless told otherwise. *(not in the default file)*                                         |

# Miscellaneous
| Key                                     | Default      | Usage                                                                                                                                                                                              |
|-----------------------------------------|--------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **`action_radius`**                     | `10`         | Radius (in blocks) used by the `.radius` versions of actions such as **`message.radius`**, **`potioneffect.radius`**, **`damage.radius`**, and by **`sendto: RADIUS`**.                            |
| **`override_explosion_cap`**            | `false`      | Explosions from the **`EXPLOSION`** [special event](https://github.com/CoolLord22/OtherDrops1.13/wiki/Special-Events) are capped at power 100 to protect the server. Set `true` to remove the cap. |
| **`redstonewire_triggers_surrounding`** | `true`       | When redstone wire powers up or down, also fire **`POWER_UP`**/**`POWER_DOWN`** for the blocks around it. *(not in the default file)*                                                              |
| **`enableblockto`**                     | `false`      | Let flowing water and lava fire the **`BREAK`** trigger for blocks they wash away (Ex: crops, torches). This runs very often, so use it carefully. *(not in the default file)*                     |
| **`time_format`**                       | `HH:mm:ss`   | Format of the **`%time`** message variable. Uses Java's [SimpleDateFormat](https://docs.oracle.com/javase/8/docs/api/java/text/SimpleDateFormat.html).                                             |
| **`date_format`**                       | `yyyy/MM/dd` | Format of the **`%date`** message variable.                                                                                                                                                        |

<!-- REVIEW (CoolLord22): action_radius is currently affected by the radius bug from the gap report
     (|| instead of && in the distance check), so .radius actions reach the whole world. Keep this row
     as-is if the bug is fixed for 3.2.8, otherwise add a warning. -->

## Advanced
| Key                        | Default                | Usage                                                                      |
|----------------------------|------------------------|----------------------------------------------------------------------------|
| **`rootconfig`**           | `otherdrops-drops.yml` | Name of the main drops file.                                               |
| **`config_keys_get_deep`** | `true`                 | Read target names from the drops file using nested keys. Leave this alone. |

<!-- REVIEW (CoolLord22): the "events:" section (e.g. events: Trees: force-tile-entities: true) is read via
     new ConfigurationNode(ConfigurationSection), whose constructor is an empty stub ("FIXME: doesn't do anything").
     So event options are never loaded and force-tile-entities is always false. Left undocumented until fixed. -->

# Known lists
When **`export_enum_lists`** is `true`, OtherDrops writes every valid value for your server version into **`plugins/OtherDrops/known_lists/`** on startup. These files are the easiest way to check the exact name of something:

| File                                                                                                                                                                        | Use it for                                                                                  |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|
| `Material.txt`                                                                                                                                                              | Blocks, items, **`tool:`**, **`drop:`**                                                     |
| `EntityType.txt`                                                                                                                                                            | Mobs as targets, tools, and drops                                                           |
| `Tags.txt`                                                                                                                                                                  | `TAG_` material groups                                                                      |
| `Enchantments.txt`                                                                                                                                                          | Enchantment names (Ex: `sharpness`, `efficiency`, `fortune`)                                |
| `PotionEffectType.txt`                                                                                                                                                      | **`potioneffect`** and **`potionrequirement`**                                              |
| `Sound.txt`                                                                                                                                                                 | **`sound:`**                                                                                |
| `Biome.txt`                                                                                                                                                                 | **`biome:`** and **`hookbiome:`**                                                           |
| `Weather.txt`, `MoonPhase.txt`                                                                                                                                              | **`weather:`** and **`moonphase:`**                                                         |
| `SpawnReason.txt`                                                                                                                                                           | **`spawnedby:`**                                                                            |
| `DamageCause.txt`                                                                                                                                                           | `DAMAGE_` tools (Ex: `DAMAGE_FALL`)                                                         |
| `DyeColor.txt`                                                                                                                                                              | Sheep, wolf and cat collar colors                                                           |
| `Profession.txt`, `Type.txt`                                                                                                                                                | Villager professions and villager types                                                     |
| `Horse.Color.txt`, `Horse.Style.txt`, `Axolotl.Variant.txt`, `Cat.Type.txt`, `Fox.Type.txt`, `Frog.Variant.txt`, `Llama.Color.txt`, `Parrot.Variant.txt`, `Rabbit.Type.txt` | Mob variants (see [Creatures](https://github.com/CoolLord22/OtherDrops1.13/wiki/Creatures)) |
| `ServerDetails.txt`                                                                                                                                                         | Your server version details (useful when asking for support)                                |
