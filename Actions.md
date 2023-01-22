## SimpleImage
Displays an image to the user.
|Field|Purpose|
|-----|-------|
|Path|The game asset path for the texture asset to display|
## Image
Displays an image to the user, with options for animation and more.
|Field|Purpose|
|-----|-------|
|Path|The game asset path for the AnimatedImage asset to display|
## Multi*
Allows combining multiple actions together in one tile. Each action is separated with a `|`. Supports modded actions.
## Repair
TODO
## TextBubble
Displays a speech bubble in the world. Can have multiple "pages" separated by `/`s, and will cycle to the next one each time the action is used.
## LocalWarp*
Warps the player to another position in the same location.
|Field|Purpose|
|-----|-------|
|int x|The x coordinate of the target tile                 |
|int y|The y coordinate of the target tile                 |
|bool fade|If present, fades in and out like a normal warp.|
## PlaySound*
Plays a sound once. the value is the name of the sound to play.
## Quick Warp*
Warp somewhere with no fade transition.
|Field|Purpose|
|-----|-------|
|string name|The name of the target location.              |
|int x|The x coordinate of the target tile                 |
|int y|The y coordinate of the target tile                 |

\*Also available as a `TouchAction`