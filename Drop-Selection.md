When several drop sections match the same event, these parameters decide **which** of them actually run. For the full processing order, see [How a drop is processed](https://github.com/CoolLord22/OtherDrops1.13/wiki/Parameters#how-a-drop-is-processed).

Jump to: [chance](#chance) · [weight](#weight) · [UNIQUE](#unique) · [exclusive](#exclusive-removed) · [Drop groups](#drop-groups) · [Content filter](#content-filter) · [Conditions that change things](#conditions-that-change-things)

# chance
The percent chance (0-100) that the section runs. The **`%`** is optional and decimals are allowed. If left out, the chance is **100%**.
```yaml
          chance: 25%
          chance: 0.5         # 1 in 200
```
- Each section rolls its own chance, independently of every other section.
- Chance is rolled **first**, before any condition. A failed roll means the section's conditions aren't checked at all (so its cooldowns don't start and its **`itemrequirement`** items aren't taken).
- On a [drop group](#drop-groups), **`chance`** applies to the whole group.

```yaml
    STONE:
        - drop: RAW_IRON
          chance: 10%
        - drop: RAW_GOLD
          chance: 5%
```
Here each break has a 10% chance of iron **and**, separately, a 5% chance of gold, so both can drop at once.

> Invalid values (Ex: **`chance: ten`**) are treated as **100%**.

# weight
Picks **exactly one** section from several, with some sections more likely than others.
```yaml
    DIAMOND_ORE:
        - drop: DIAMOND
          weight: 70
        - drop: DIAMOND/2
          weight: 25
        - drop: DIAMOND/5
          weight: 5
```
Every break drops **one** of these: 1 diamond 70% of the time, 2 diamonds 25%, 5 diamonds 5%.

- Weights are **relative**, not percentages. **`70/25/5`** works the same as **`14/5/1`**. The chance of a section is its weight divided by the total weight of all matching weighted sections.
- Only sections that **passed** their chance and conditions take part. If a section's conditions fail, its weight is ignored for that event and the others share the odds.
- Weighting applies to the sections **directly under the same target** (or directly inside the same [drop group](#drop-groups)). A group's own **`weight`** competes with the sections around it.

> ⚠️ When any matching section in a list has a **`weight`**, **every matching section without one is skipped** (a warning is logged). Put unweighted drops for the same target inside their own [drop group](#drop-groups), or give them a weight too.

> A **`weight`** of **0** is never picked. Negative weights are ignored and log a warning.

## Weight and chance together
Chance is rolled before weights are applied. A section that fails its chance roll is left out of the weighted pick:
```yaml
    ZOMBIE:
        - drop: IRON_INGOT
          weight: 3
        - drop: DIAMOND
          weight: 1
          chance: 50%
```
Half of the time only the iron section is left, so iron always wins. The other half, iron wins 3 in 4. Overall: iron 87.5%, diamond 12.5%.

# UNIQUE
**`flags: UNIQUE`** makes a section "all or nothing": if **any** matching section is UNIQUE, OtherDrops picks **one** UNIQUE section at random (equal odds) and **nothing else runs**. Not even the non-UNIQUE sections.
```yaml
    GRASS_BLOCK:
        - drop: WHEAT_SEEDS
          chance: 20%
        - drop: EMERALD
          chance: 1%
          flags: UNIQUE
          message: "&aJackpot!"
```
Normally this gives seeds 20% of the time. When the 1% emerald hits, only the emerald section runs.

> ⚠️ **Don't combine `UNIQUE` with `weight`.** UNIQUE is applied after the weighted pick and chooses between all matching UNIQUE sections with **equal** odds, so the weights are thrown away.

<!-- REVIEW (CoolLord22): SectionManager.gatherDrops: after the weighted pick replaces matchedDrops with one entry,
     a non-empty uniqueList clears matchedDrops again and picks uniformly from uniqueList (which holds every matched
     UNIQUE drop, not just the weighted winner). So UNIQUE + weight = uniform. If UNIQUE should respect weights
     (e.g. pick the unique from the weighted winner), this section needs updating. -->

# exclusive (removed)
The old **`exclusive:`** parameter is no longer supported. It is ignored, and a warning is logged when the config loads. Use **[`weight`](#weight)** instead. It does the same job ("pick one of these sections"), and unlike **`exclusive`** the result doesn't depend on the order of the sections.

<!-- REVIEW (CoolLord22): assumes the deprecation warning discussed in chat is added in loadConditions and the dead code
     (setExclusiveKey, willDrop, ExclusiveMap, GroupDropEvent.run) is removed. If you decide to keep exclusive,
     delete this subsection instead. Old wiki pages (Basic-Examples, Aliases) still use exclusive and need updating. -->

# Drop groups
A **drop group** bundles several drops under one set of conditions. The group is checked first; if it passes, the drops inside it are checked just like normal sections.
```yaml
    ZOMBIE:
        - dropgroup: zombie_loot
          tool: ANY_SWORD
          chance: 50%
          message: "&7The zombie had some loot..."
          drops:
            - drop: ROTTEN_FLESH/1-3
            - drop: IRON_NUGGET
              chance: 25%
            - drop: GOLD_NUGGET
              chance: 10%
```
- **`dropgroup:`** names the group. Every section with this key becomes a group.
- **`drops:`** holds the list of drops inside it.
- Conditions, **`chance`** and **`weight`** on the group apply to the group as a whole. The drops inside can have their own on top.
- **`trigger`** must be on the group, not on the drops inside it.
- **`message`** on the group is sent to the player when the group passes, before its drops run.
- **`weight`** and **`UNIQUE`** inside a group only compete with other drops in the same group.

See [Drop Groups](https://github.com/CoolLord22/OtherDrops1.13/wiki/Drop-Groups) for more examples.

## Example: fortune cookie
Right-clicking with a saved fortune cookie item uses it up, shows a random fortune, and gives one weighted reward. (Example by Basd007.)
```yaml
    ANY_OBJECT:
      # 1. Fortune message. Checked first, while the player still holds the cookie.
      - trigger: RIGHT_CLICK
        tool: OD_ITEM@fortunecookie
        delay: 1
        message:
          - "&a✎ &7&oGood luck will follow you wherever you go."
          - "&a✎ &7&oFortune favors the brave!"
          - "&a✎ &7&oRiches are coming your way!"
          - "&a✎ &7&oThe stars align in your favor."

      # 2. Reward. itemrequirement removes the cookie, so this goes LAST.
      - trigger: RIGHT_CLICK
        tool: OD_ITEM@fortunecookie
        itemrequirement: OD_ITEM@fortunecookie/q#1
        dropgroup: fortunecookie
        drops:
          - commands: "/!$give %p diamond 8"
            message: "&7You crack open the cookie... and find &e8 Diamonds&7!"
            weight: 40
          - commands: "/!$give %p diamond 4"
            message: "&7You crack open the cookie... and find &e4 Diamonds&7!"
            weight: 20
          - commands: "/!$give %p emerald 2"
            message: "&7You crack open the cookie... and find &e2 Emeralds&7!"
            weight: 10
```
> A list under **`message:`** picks one line at random each time.

> The weighted drops don't use **`flags: UNIQUE`**; the weight already picks exactly one. Adding UNIQUE would make all three equally likely (see [UNIQUE](#unique)).

# Content filter
**`drops.keep`** and **`drops.remove`** filter which items a section drops. They are mostly used with **`drop: CONTENTS`** to control what spills out of a container or mob.

| Key                         | Effect                                                           |
|-----------------------------|------------------------------------------------------------------|
| **`drops.keep: [items]`**   | Only items in this list are dropped. Everything else is deleted. |
| **`drops.remove: [items]`** | Items in this list are deleted. Everything else is dropped.      |

```yaml
    CHEST:
        # breaking a chest only spills its valuables; everything else is lost
        - drop: [DEFAULT, CONTENTS]
          drops.keep: [DIAMOND, EMERALD, GOLD_INGOT, OD_ITEM@treasure_map]
```
- Items use the normal item format, including enchantments/names and [custom items](https://github.com/CoolLord22/OtherDrops1.13/wiki/Custom-Items).
- Use one or the other. If both are set, only **`drops.remove`** is used.
- The filter only applies to items **dropped on the ground**. Items given straight to the player (**`flags: DROP_TO_INVENTORY`** or **`item_falls_on_ground: false`**) aren't filtered.

<!-- REVIEW (CoolLord22): please sanity-check the CHEST example in game. The filter lives in DropType.drop(Location,
     ItemStack, DropFlags), which ContentsDrop uses for container contents. DEFAULT keeps the chest item itself via
     vanilla. Also confirm whether the vanilla contents spill is cancelled when CONTENTS is used, so the filter
     actually has an effect. -->

# Conditions that change things
Most conditions only *look* at something. Two also *change* something while they are being checked:

 | Condition                                                                                                               | Side effect                               |
|-------------------------------------------------------------------------------------------------------------------------|-------------------------------------------|
| **[`itemrequirement`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#itemrequirement)** (with a quantity) | Removes items from the player's inventory |
| **[`cooldown`](https://github.com/CoolLord22/OtherDrops1.13/wiki/Conditions#cooldown)** / **`globalcooldown`**          | Starts the cooldown timer                 |


These two are always checked **last** ([see the order below](#order-conditions-are-checked-in)), so they only take effect once the chance roll and every other condition on the section have passed. A failed **`chance`** roll or a failed condition never costs the player an item or starts a cooldown.

What to keep in mind:

1. **They happen before any section runs.** Every section for the event is checked first, top to bottom. If an early section's **`itemrequirement`** removes the player's last cookie, a later section with **`tool: OD_ITEM@fortunecookie`** no longer matches. Put the section with **`itemrequirement`** **last** among sections that check for the same item.
2. **They count even if the section isn't picked.** [weight](#weight) and [UNIQUE](#unique) are applied after checking. A weighted or UNIQUE section that passed its checks has used its items (and started its cooldown) even if another section wins the pick. Treat it like paying to roll: the item is spent whether or not this particular reward comes up. To spend the item once for the whole pick, put **`itemrequirement`** on a [drop group](#drop-groups) and the weights on the drops inside it (like the [fortune cookie example](#example-fortune-cookie)).
3. **`delay` doesn't change this.** Delay only postpones the drop and its actions, not the checks.
4. **Cooldown is checked just before `itemrequirement`.** A player who is still on cooldown keeps their items. But if the cooldown check passes and the player then turns out not to have the required item, the cooldown has still started.

This is different from actions like **`consumetool`**, which only happen when the section actually runs.

> Leave out **`/q#`** on **`itemrequirement`** (check only) wherever you don't need to take the item, and use **`consumetool`** to take the tool instead.

## Order conditions are checked in
Before any condition, the section's **`chance`** is rolled, its target and trigger are re-checked, then its **`tool`** and **flags** (build permissions, MobArena) are checked. After that, conditions are checked in this order, from broadest to most specific, and the first failure stops the checks:

1. `world`, `region`
2. `biome`, `hookbiome`
3. `height`, `distance`, `faces`
4. `time`, `moonphase`, `weather`
5. `placedby`, `spawnedby`
6. `lightlevel`, `attackrange`
7. `player.sneaking`, `permissions`, `permissiongroups`, `jobs`, `potionrequirement`
8. `lorename`, `loreline`
9. `msir`
10. `cooldown` / `globalcooldown`
11. `itemrequirement`