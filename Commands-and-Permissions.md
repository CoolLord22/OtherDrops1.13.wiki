# Commands
All OtherDrops commands start with **`/od`** (alias: **`/otherdrops`**). Most commands also have a shortcut, which is `/od` joined to the shortcut letters (Ex: **`/odr`** is the same as **`/od reload`**).

| Command                              | Shortcut             | Permission                       | Usage                                                                                                                                                                                                                                                                                                                   |
|--------------------------------------|----------------------|----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **`/od reload`**                     | `/odr`               | `otherdrops.admin.reloadconfig`  | Reloads `otherdrops-config.yml`, every drops file, and `ODItems.yml`. Also clears all active cooldowns.                                                                                                                                                                                                                 |
| **`/od saveitem <key>`**             | `/odsi`              | `otherdrops.admin.saveitem`      | Saves the item in your main hand so it can be used anywhere as **`OD_ITEM@<key>`**. See [Custom Items](https://github.com/CoolLord22/OtherDrops1.13/wiki/Custom-Items).                                                                                                                                                 |
| **`/od id`**                         | `/odi`               | `otherdrops.admin.id`            | Shows details of the item in your hand (material, durability, name) and the block you are looking at (material, light level, biome). Also prints the item in OtherDrops config format with everything it has (name, lore, enchantments, damage, color, potion effects, patterns, trims…), ready to paste into a config. |
| **`/od id mob`**                     | `/odi mob`           | `otherdrops.admin.id`            | Shows the type, data and `spawnedby` reason of the mob you are looking at. (`creature` also works instead of `mob`)                                                                                                                                                                                                     |
| **`/od write`**                      | `/odw`               | `otherdrops.admin.id`            | Writes the item in your hand (in OtherDrops config format) to `plugins/OtherDrops/ItemOutput.txt`. The file is overwritten each time.                                                                                                                                                                                   |
| **`/od drop <drop>`**                | `/odd` or `/o`       | `otherdrops.admin.drop`          | Drops anything you could put in a `drop:` parameter. See [Using /od drop](#using-od-drop) below.                                                                                                                                                                                                                        |
| **`/od show <target>`**              | `/ods`               | `otherdrops.admin.show`          | Lists every drop configured for a target, for every trigger. (Ex: `/ods STONE`)                                                                                                                                                                                                                                         |
| **`/od triggers`**                   | `/odt`               | `otherdrops.admin.triggers`      | Lists all available triggers.                                                                                                                                                                                                                                                                                           |
| **`/od settings`**                   | `/odst`              | `otherdrops.admin.settings`      | Shows the current global settings (enabled, verbosity, money precision, enchantment settings).                                                                                                                                                                                                                          |
| **`/od enable`** / **`/od disable`** | `/ode` (enable only) | `otherdrops.admin.enabledisable` | Turns OtherDrops on or off. This resets on server restart. (`on`/`off` and `enabled`/`disabled` also work)                                                                                                                                                                                                              |

> All commands support tab completion. **`/od saveitem`** and **`/od drop`** will also suggest your saved `OD_ITEM@` keys.

<!-- REVIEW (CoolLord22): /od customspawn (/odc) and /od heroestest are left out on purpose.
     customspawn only logs "Customspawn disabled" and currently falls through into /od show (missing break).
     heroestest has no permission node. Decide whether to remove them before documenting. -->

## Using /od drop
**`/od drop`** parses a drop string exactly like the **`drop:`** parameter does, so it is a quick way to test a drop before putting it in a config.
```
/odd DIAMOND/5
/odd OD_ITEM@greatsword
/odd ZOMBIE@~&cBoss_Zombie
```
When run by a player, the drop appears on top of the block you are looking at. You can also give a location, which is required from the console:

| Option       | Usage                                                                       |
|--------------|-----------------------------------------------------------------------------|
| `x y z`      | Three numbers, the coordinates to drop at. Must be used together with `w:`. |
| `w:<world>`  | The world to drop in.                                                       |
| `p:<player>` | Drop at a player's location instead.                                        |

```
/odd w:world 100 64 -200 DIAMOND/3
/odd p:CoolLord22 EXPERIENCE_BOTTLE/10
```
**`/od drop`** also works from command blocks, where the default location is the command block itself.

# Permissions

## Admin permissions
| Permission                       | Default | Usage                                                                                                                                                                                                              |
|----------------------------------|---------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `otherdrops.admin.reloadconfig`  | op      | Use **`/od reload`**                                                                                                                                                                                               |
| `otherdrops.admin.saveitem`      | op      | Use **`/od saveitem`**                                                                                                                                                                                             |
| `otherdrops.admin.id`            | op      | Use **`/od id`** and **`/od write`**                                                                                                                                                                               |
| `otherdrops.admin.drop`          | op      | Use **`/od drop`**                                                                                                                                                                                                 |
| `otherdrops.admin.show`          | op      | Use **`/od show`**                                                                                                                                                                                                 |
| `otherdrops.admin.triggers`      | op      | Use **`/od triggers`**                                                                                                                                                                                             |
| `otherdrops.admin.settings`      | op      | Use **`/od settings`**                                                                                                                                                                                             |
| `otherdrops.admin.enabledisable` | op      | Use **`/od enable`** and **`/od disable`**                                                                                                                                                                         |
| `otherdrops.admin.updates`       | op      | Receive a message on join when a new version of OtherDrops is available (only if `update_checker` is `true` in the [Global Configuration](https://github.com/CoolLord22/OtherDrops1.13/wiki/Global-Configuration)) |

<!-- REVIEW (CoolLord22): saveitem, triggers, settings, updates (and customspawn) are NOT declared in plugin.yml yet.
     Undeclared permissions default to false for normal players and are still granted to ops, so the "Default: op"
     column is accurate in practice. Add them to plugin.yml so permission plugins can list them. -->

## Drop permissions
The **`permissions:`** condition checks custom permissions. These are always prefixed with **`otherdrops.custom.`** unless the value starts with `!`:

| Config                            | Permission checked                                                                                 |
|-----------------------------------|----------------------------------------------------------------------------------------------------|
| `permissions: vip`                | `otherdrops.custom.vip`                                                                            |
| `permissions: [hunter, fisher]`   | `otherdrops.custom.hunter` or `otherdrops.custom.fisher`                                           |
| `permissions: -vip`               | everyone **except** players with `otherdrops.custom.vip` (same as `permissionsexcept: vip`)        |
| `permissions: "!essentials.fly"`  | `essentials.fly` (full node, no prefix)                                                            |
| `permissions: "-!essentials.fly"` | everyone **except** players with `essentials.fly` (same as `permissionsexcept: "!essentials.fly"`) |

The **`permissiongroups:`** condition checks for the `group.<name>` or `groups.<name>` permission node that most permission plugins give to group members.

See [Conditions](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#permissions) for more details on both conditions.
