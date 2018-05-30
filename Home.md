Welcome to the **DefAdvSDK** wiki!

### DefAdvSDK Main concepts
In DefAdvSDK you have three main elements: 

**actors** (one is the player the user can deal with, and it can be the only one present in the game)

Actors need animation sprites in actors.atlas (this is not done by acompiler in an automatic way at the moment)

**objects** (that can be put in the inventory, and used to "use with" commands) 

Objects need inventory icon in hud.atlas (this is not done by acompiler in an automatic way at the moment)

**locations/rooms** (that can contains other objects, to deal with)

The easiest way to create rooms in DefAdvSDK is to use Tiled (https://www.mapeditor.org/) to generate .tmx files that can be compiled with acompiler (that will generate loc.json, atlas and go for Defold projects) - but you can also edit directly loc.json and modify the Defold project by hand.

If you use Tiled/acompiler remember that the used layers for the engine are the "bkg" layer (for background image), "objects" layer (for hotspots and elements in the room), "actors" layer (to position actors) and "movearea" layer (to set the walking area for that room). You can use other layers but they will be ignored by acompiler.

Note: at the moment the movearea is handled just as x limit, but the engine is meant to use polygonal areas and a free x,y movement on screen (disabled for now)