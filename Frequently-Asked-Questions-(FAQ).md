# Frequently Asked Questions
OtherDrops is an extremely complicated plugin to learn and adapt to. We hope this FAQ page will help address some of the more commonly asked questions we receive about the plugin.

Q: Wich version of Minecraft is supported by OtherDrops?
---
A: OtherDrops 3.2.7 support all minecraft version above 1.13. For all version before the 1.13 you should use the legacy build.

Q: Does OtherDrops support items with custom names and lores?
---
A: In short, yes! OtherDrops allows you to drop items with custom lores, and even specify them as tools! In order to do so, follow the following format: `ITEM_ID@~CustomName;lore line 1;line 2;line 3`<sup>[[1]](#fn1 "Footnote 1")</sup> where  
  - `ITEM_ID` is the item you're specifying
  - `CustomName` is the name of the item (supports &x color codes)
  - `lore line 1`, `line 2`, and `line 3` are the lines of lore (supports &x color codes)

Q: Can I use custom mobs as drops and targets?
---
A: You can drop, and specify, certain entities with custom names. You should use the format `ENTITY_TYPE@~CustomName`<sup>[[1]](#fn1 "Footnote 1")</sup> where  
  - `ENTITY_TYPE` is the entity you're specifying
  - `CustomName` is the name of the mob (supports &x color codes)

See the [Creatures](https://github.com/CoolLord22/OtherDrops1.13/wiki/Creatures) page for more entity specific data.

Q: Can I use enchantments on my tool/dropped items?
---
A: You can specify as many enchantments as you want on your items. Use the format `ITEM_ID@!ENCHANTMENT1#LEVEL!ENCHANTMENT2#LEVEL!~CustomNameData`<sup>[[1]](#fn1 "Footnote 1")</sup> where  
  - `ITEM_ID` is the item you're specifying
  - `ENCHANTMENT1` and `ENCHANTMENT2` are the enchantments
  - `LEVEL` is the level of the enchantment. 

When specifying data, use the `!` character to split up new portions of your data (e.g. between different enchantments). The `#` is a separator for the enchantment and level (`ENCHANTMENT#LEVEL`). As noted on footnote 1, the custom name data comes at the end, once all other item data has been specified.
***
<a name="fn1"><sup>1</sup></a> Make sure that you specify the custom name/lore AFTER all other data has been specified.