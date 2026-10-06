# FAQ & troubleshooting
On this page: [My drop doesn't work](#my-drop-doesnt-work) · [YAML mistakes](#common-yaml-mistakes) · [Drops](#questions-about-drops) · [Items & mobs](#questions-about-items-and-mobs) · [Other](#other-questions)

# My drop doesn't work
Work through these in order. Most problems are found by step 2 or 3.

1. **Reload and read the console.** Run **`/od reload`**. OtherDrops reports every section it couldn't load, with the reason (an unknown block, an invalid condition, a typo in an item…). A section that failed to load never runs.
2. **Verify that it loaded what you expect.** **`/od show <target>`** (Ex: **`/od show DIAMOND_ORE`**) lists every section for that target, with its trigger. If yours isn't there, the target name is wrong or the section failed to load.
3. **Check the names.** Look at the block (or hold the item) and run **`/od id`**; it prints the exact name, and for items the full config text. **`/od id mob`** does the same for the mob you're looking at.
    - Mobs that share a name with an item (**`CHICKEN`**, **`COD`**, **`SALMON`**, **`PUFFERFISH`**, **`TROPICAL_FISH`**) need **`CREATURE_`** in front: **`CREATURE_CHICKEN`**.
    - Blocks with a growth stage or other state need it written out: **`"WHEAT@[age=7]"`** is only fully grown wheat; plain **`WHEAT`** is any wheat.
4. **If it is loaded properly, figure out why it didn't run.** Set **`verbosity: highest`** in **`otherdrops-config.yml`**, run **`/od reload`**, and try again. The console now shows each section OtherDrops checked and which condition stopped it (Ex: `Tool match = false`). Set verbosity back to **`normal`** afterwards.
5. **Check the trigger.** Without a specified **`trigger:`**, the section runs when a block is **broken** or a mob **dies** (`BREAK` trigger is default). Right-clicking, hitting, fishing and so on need their own trigger; see [Triggers](Triggers).

> Still stuck? Join us on [Discord](https://discord.gg/eHBxk5q) and include the section from your config and the console output with **`verbosity: highest`**.

# Common YAML mistakes
| Problem                                 | Fix                                                                                                              |
|-----------------------------------------|------------------------------------------------------------------------------------------------------------------|
| **Tab indents** in the file             | Use spaces only. Most editors can convert tabs to spaces.                                                        |
| Options not lined up under the **`- `** | Every option of a section must start in the same column as the first one after **`- `**.                         |
| **`message: &aHello`** breaks the file  | Text starting with **`&`** (or containing **`:`** or **` #`**) must be quoted: **`message: "&aHello"`**.         |
| **`height: >10`** breaks the file       | Comparisons must be quoted: **`height: ">10"`**.                                                                 |
| **`"WHEAT@[age=7]":`** doesn't match    | Block states as **targets** must be quoted, including the colon outside the quotes: **`"WHEAT@[age=7]":`**.      |
| **`drop: "[DEFAULT, DIAMOND]"`** fails  | Don't quote a whole list. Quote individual entries if needed: **`drop: [DEFAULT, "DIAMOND~&bShiny"]`**.          |
| A **`\!`** in text breaks the file      | Inside double quotes YAML rejects **`\!`**. Use single quotes around that value: **`'WRITTEN_BOOK@page=Hi\!'`**. |

> An online YAML checker (search for "YAML lint") will point to the exact line of most of these.

# Questions about drops

#### Why did the normal drop disappear?
Standard behavior is that item and mob drops **replace** the vanilla drop. Add **`DEFAULT`** to keep it: **`drop: [DEFAULT, DIAMOND]`**. See [what happens to the normal drop](Getting-Started#what-happens-to-the-normal-drop).

---

#### Why does the normal drop still appear?
A custom section either didn't run (a condition failed or the chance missed), only gave XP or money (added on top by default), or picked nothing from a **`{ }`** list. Add **`drop: NOTHING`** to remove the normal drop.

---

#### How do I make something very rare?
Use **`chance:`** with a small percentage (**`chance: 0.1%`**), or put the chance in the drop itself (**`drop: DIAMOND/1/0.1%`**). See [Drop Selection](Drop-Selection#chance).

---

#### How do I give only one of several rewards?
Either a **`{ }`** list in one section (**`drop: {DIAMOND, EMERALD, GOLD_INGOT}`**), or several sections with **`weight:`** when each reward needs its own message or conditions. See [weight](Drop-Selection#weight).

---

#### How do I stop drops from mob farms?
Check how the mob spawned: **`spawnedby: -SPAWNER`** (not from a spawner), or match the killer: **`tool: DAMAGE_FALL`** for mobs killed by falling. See [spawnedby](Conditions#spawnedby).

---

#### Does Fortune work with custom drops?
Add **`fortune_enhance: true`** to the section. To require Silk Touch, put it in the tool: **`tool: DIAMOND_PICKAXE@silk_touch#1`**. By default a tool's enchantments must match **exactly**, so that wouldn't match a pickaxe that also has Efficiency; set **`enchantments_restrict_matching: false`** in the [Global Configuration](Global-Configuration#enchantments) to only require the listed ones.

---

#### Why did a right-click section run twice?
Minecraft sends a right-click once per hand. When **both** hands hold an item that matches the section, it runs once for each. See [Hands](Triggers#block--entity-triggers).

# Questions about items and mobs

#### How do I drop an item with a name, lore or enchantments?
Hold a finished item in game and run **`/od id`**; it prints the exact config text. Or write it yourself: **`"DIAMOND_SWORD@sharpness#5~&bExcalibur;&7A legendary blade"`**. Everything you can set is on [Block & Item Data](Data-Values#item-data).

---

#### How do I use a tool with a custom name as a condition?
Put the name in the tool: **`tool: "STICK~&aMagic Wand"`**. The player's item must match exactly.

---

#### Can I use items from other plugins?
Save the item with **`/od saveitem <key>`** and use **`OD_ITEM@<key>`** anywhere. MythicMobs items and custom recipe items are supported natively. See [Saved & Custom Items](Custom-Items).

---

#### How do I drop a mob with equipment or a name?
**`drop: "ZOMBIE@BABY!eq:head:DIAMOND_HELMET~&cTiny Knight"`**. See [Creatures](Creatures#equipment-health--names).

---

#### How do I target only a named mob?
Add the name to the target: **`"ZOMBIE~&cTiny Knight":`**.

# Other questions

#### Which versions are supported?
OtherDrops 3.2.8 runs on **Spigot and Paper 1.17 or newer**. A few features need a newer version, and say so where they're documented.

---

#### Why do I get "deprecated" warnings after updating?
Your config uses an older syntax that still works for now but will be removed. The warning shows the new form; the page on [Upgrading to 3.2.8](Upgrading-to-3.2.8) lists every change.

---

#### How do I install beta builds of OtherDrops?
Beta builds have the newest features and fixes before they reach Spigot. They're tested, but may still have bugs, so back up **`plugins/OtherDrops/`** first, and please report anything odd.
1. Join our [Discord](https://discord.gg/eHBxk5q) and accept the rules.
2. In the [#plugin-selection](https://discord.com/channels/418432278113550337/604078032671473715) channel, find **Release Notifications and Beta Access**, then select **Beta Builds**.
![Plugin Selection Menu](https://i.imgur.com/wIwt6VF.png)
3. The beta updates channel appears. Download the jar from its most recent message, and install it like a normal update.

For a stable version, use the latest release on [Spigot](https://www.spigotmc.org/resources/otherdrops-updated.51793/).