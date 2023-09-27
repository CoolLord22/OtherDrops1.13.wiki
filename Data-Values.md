There are two places you can specify an additional data value:

1. In the drop:
```
otherdrops:
    SAND:
        - tool: ALL
          drop: WOOL@RED
```

2. In the original block specifier:
```
otherdrops:
    WOOL@RED:
        - tool: ALL
          drop: DIRT
```

The data values you are allowed to use depends on which block you are tying the data value to. Note that, if not listed here, you can always use the raw data values as given in the Minecraft wiki (e.g. WOOL@14 and WOOL@RED give the same result).

## WOOL, DYE, INK_SACK & CREATURE_SHEEP
* WHITE
* ORANGE
* MAGENTA
* LIGHT_BLUE
* YELLOW
* LIME
* PINK
* GRAY
* SILVER
* CYAN
* PURPLE
* BLUE
* BROWN
* GREEN
* RED
* BLACK

## LOG, LEAVES, WOOD_STEP, and WOOD_DOUBLE_STEP
* GENERIC - Represents the common (Oak) tree
* ACACIA - Represents the Acacia tree
* BIRCH	- Represents the Birch tree
* DARK_OAK - Represents the Dark Oak tree
* JUNGLE - Represents the Jungle tree
* REDWOOD - Represents the Darker Barked tree

## COAL
* COAL
* CHARCOAL

## CROPS
* SEEDED
* GERMINATED
* VERY_SMALL
* SMALL
* MEDIUM
* TALL
* VERY_TALL
* RIPE

## SWEET_BEERY_BUSH
* **`SWEET_BERRY_BUSH@0`** determine stage 0 of the bush
* **`SWEET_BERRY_BUSH@2`** determine stage 1 of the bush
* **`SWEET_BERRY_BUSH@2`** determine stage 2 of the bush
* **`SWEET_BERRY_BUSH@3`** determine stage 3 of the bush

## STEP and DOUBLE_STEP
* STONE
* SANDSTONE
* COBBLESTONE
* BRICK
* SMOOTH_BRICK
* NETHER_BRICK
* QUARTZ (Implemented in 3.2.6)

## STONE_SLAB2 and DOUBLE_STONE_SLAB2
* RED_SANDSTONE (Implemented in 3.2.6)

## CAULDRON
Actually we have 4 types of CAULDRON (**CAULDRON/WATER_CAULDRON/LAVA_CAULDRON/POWDER_SNOW_CAULDRON**)  
To determinate which state of cauldron you need to use, use the following example:
```yaml
    **CAULDRON**:  
        - trigger: RIGHT_CLICK  
          message: Empty cauldron  
    **WATER_CAULDRON@1**:  
        - trigger: RIGHT_CLICK  
          message: Level 1 water  
    **WATER_CAULDRON@2**:  
        - trigger: RIGHT_CLICK  
          message: Level 2 water  
    **WATER_CAULDRON@3**:  
        - trigger: RIGHT_CLICK  
          message: Full water  
```

## MAP
Just use the number of the map required.  Map number is shown in the name (eg. Map #9).

## CREATURES
* Refer to [Creatures](https://github.com/CoolLord22/OtherDrops1.13/wiki/Creatures)