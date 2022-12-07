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
Together, the `CrabPotAreaCorners` and `DefaultCrabPotArea` properties allows maps to have different crab pot catches available in different parts of it. `CrabPotAreaCorners` Defines specific regions, and `DefaultCrabPotArea` covers anywhere not inside one of those regions. You can use any combination of the two.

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
Together, the `MusicRegionCorners` and `DefaultMusicRegion` properties allows maps to have different background music in different parts of it. `MusicRegionCorners` Defines specific regions, and `DefaultMusicRegion` covers anywhere not inside one of those regions. You can use any combination of the two.

### MusicRegionCorners
|Field|Purpose|
|-----|-------|
|`int` x1|The left side of the region, in tiles. Inclusive.|
|`int` y1|The top side of the region, in tiles. Inclusive.|
|`int` x2|The right side of the region, in tiles. Inclusive.|
|`int` y2|The bottom side of the region, in tiles. Inclusive.|
|`string` id|The music cue to use for this region.|

These are repeated for each region

### DefaultMusicRegion
|Field|Purpose|
|-----|-------|
|`string` id|The music cue to use in the default region.|

## Camera Areas
The `CamRegionCorners` property allows you to lock camera motion to specific map bounds while the player is within those bounds. Please note that it only applies to standard camera movement (following the player) and does not clip out-of-bounds content (ie. it may still be visible on some resolutions.) If the region is smaller than the camera, the camera will be stationary, centered on the center of the region.

|Field|Purpose|
|-----|-------|
|`int` x1|The left side of the region, in tiles. Inclusive.|
|`int` y1|The top side of the region, in tiles. Inclusive.|
|`int` x2|The right side of the region, in tiles. Inclusive.|
|`int` y2|The bottom side of the region, in tiles. Inclusive.|

## Fog

## Butterflies
`Butterflies` is a very simple map that adds butterflies to a map. Like the butteryfly hutch, butterflies spawned with this property will not leave the map, and will stick around.

|Field|Purpose|
|-----|-------|
|`int` count|How many butterflies to spawn|

## Birds

## Move Warps

## Seasonal Tiles
The `UseSeasonalTiles` property can be used to force the use of seasonal tilesheets, or restrict which tilesheets are changed with the seasons.

|Field|Purpose|
|-----|-------|
|`string`+ id|(Optional) If included, a list of sheets which will be changed <br>with the seasons. If omitted, all sheets will be changed.|

## Lighting Override
When the `IgnoreOutdoorLighting` property is present in an outdoors location, the map will ignore outdoor lighting and instead use its `AmbientLight` value.

## Giant Crops
When the `AllowGiantCrops` property is present, giant crops can grow on that map.

## Entry Mail
The `EntryMail` property will send mail when the player enters the map for the first time.
|Field|Purpose|
|-----|-------|
|`string` id|The ID of the mail to send|
|`bool` letter|(Optional) Whether or not to send the as a letter.|
|`bool` all|(Optional) Whether or not to send it to all players, instead of only the current player.|

## Map Border
When present, the `DrawBorders` property will draw black borders around the outside of the map.