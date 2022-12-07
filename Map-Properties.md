## Fishing Areas
Together, the `FishingAreaCorners` and `DefaultFishingArea` properties allows maps to have different fish available in different parts of it. `FishingAreaCorners` Defines specific regions, and `DefaultFishingArea` covers anywhere not inside one of those regions. You can use any combination of the two.

### FishingAreaCorners
|Field|Purpose|
|-----|-------|
|`int` x1|The left side of the region, in tiles. Inclusive.|
|`int` y1|The top side of the region, in tiles. Inclusive.|
|`int` x2|The right side of the region, in tiles. Inclusive.|
|`int` y2|The bottom side of the region, in tiles. Inclusive.|
|`string` id|The location id to use. (ex. `Town`)|
|`int` area|The area #. Used for some locations, <br> like the cindersap forest. Use -1 to ignore.|

These are repeated for each region

### DefaultFishingArea
|Field|Purpose|
|-----|-------|
|`string` id|The location id to use. (ex. `Town`)|
|`int` area|(Optional) The area #. Used for some locations,<br> like the cindersap forest. Use -1 to ignore.|

## Crab Pot Areas
Together, the `CrabPotAreaCorners` and `DefaultCrabPotArea` properties allows maps to have different fish available in different parts of it. `CrabPotAreaCorners` Defines specific regions, and `DefaultCrabPotArea` covers anywhere not inside one of those regions. You can use any combination of the two.

### CrabPotAreaCorners
|Field|Purpose|
|-----|-------|
|`int` x1|The left side of the region, in tiles. Inclusive.|
|`int` y1|The top side of the region, in tiles. Inclusive.|
|`int` x2|The right side of the region, in tiles. Inclusive.|
|`int` y2|The bottom side of the region, in tiles. Inclusive.|
|`string`+ type|A type of pot catch that can be caught in this region. <br> Repeat for each type catchable in this region.|

These are repeated for each region.

### DefaultCrabPotArea
|Field|Purpose|
|-----|-------|
|`string`+ type|A type of pot catch that can be caught in the default region. <br> Repeat for each type catchable in the default region.

## Music Areas

## Camera Areas

## Fog

## Butterflies

## Birds

## Move Warps

## Seasonal Tiles

## Lighting Override

## Giant Crops

## Entry Mail

## Map Border