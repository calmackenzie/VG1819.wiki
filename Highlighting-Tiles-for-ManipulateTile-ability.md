# Highlighting Tiles
The highlighting system for manipulating tiles involves `UseAbilityWhenClicked `component, `ManipulateTile `ability, `AbilityManager`, `ManipulateTileOnClick `component, `BoardCreator`, and `TileInfo `component.

To see how it works, run the project from the AbilityComponent branch and click on the test unit on the screen. The clickable box on the unit is small, along the bottom middle of the unit graphic. Once clicked, the tiles should turn blue, you can then click on any tile to manipulate it, and if done so, the tiles will unhighlight. In the console window, clicking on a tile will display information about who highlighted the tile and who owns the tile.

Read how it works below.

## UseAbilityWhenClicked
Component attached to test unit on board. Used to test functionality of the manipulate tile ability. 

Creates an AbilityInfoPackage and puts a vector of pairs identifying the (x, z) of tiles that are going to be highlighted, as well as adding in the unit as the source to be used as the highlightedBy source in TileInfo.

Then calls the ManipulateTile ability through the AbilityManager, passing in the AbilityInfoPackage

## AbilityInfoPackage
Uses a vector of pairs `std::vector<std::pair<int, int>>` called `m_targetTiles` that can be passed through the EventSystem as a way of identifying a list of tiles.

## AbilityManager
Calls ManipulateTile ability when needed.

Also has a string `m_sLastAbilityUsed` to identify the last ability called through the manager.

## ManipulateTile
Creates Event data, taking in the `m_targetTiles` and `m_source` unit from the AbilityInfoPackage.

Then triggers `Highlight_Tile` event, which calls through to `BoardCreator::highlightTile()`

## BoardCreator
This acts as a pseudo board that originally only setup the Tile objects, but now has functions highlightTile(), unhighlightTiles(), and an update(). These should really be moved to a dedicated class handling the board or be renamed; at the time I didn't know what was going on with the Board stuff so I put them in here.

Also has a static array of `kitten::K_GameObject* m_pTileList[15][15]` that holds references to the board's Tile objects, which all have a TileInfo component.

### BoardCreator::highlightTile()
Takes the vector of tiles to be highlighted and source unit from the Event data and stores them in member variables `m_toBeHighlighted` and `m_sHighlightedBy`

### BoardCreator::update()
There are 3 member variables that are vectors of tiles: `m_toBeHighlighted`, `m_lastHighlighted`, and `m_toBeUnhighlighted`.

update() first checks if there is tiles in `m_toBeHighlighted` and if there is tiles in `m_lastHighlighted`, then move `m_lastHighlighted` to `m_toBeUnhighlighted` so the previously highlighted tiles are cleared, and then clear `m_lastHighlighted`. After this, it goes through `m_toBeHighlighted`, using the vector of pairs to index into `m_pTileList[x][z]`, grabbing the corresponding Tile game object, getting the TileInfo component from the Tile, and setting the `m_bHighlighted` bool to identify it as highlighted and `m_sHighlightedBy` string to identify who highlighted the tile.

## TileInfo
Has: 
* `m_bHighlighted`: a flag to determine if the Tile has been highlighted
* `m_iPosX`, `m_iPosY`: holds the Tile position
* `m_sOwnerId`: string to identify who owns the tile (i.e. who has manipulated the tile). Subject to change according to how Commanders are identified.
* `m_sHighlightedBy`: string to identify who highlighted the tile (most likely from the result of an ability).

## ManipulateTileOnClick
This is a clickable component attached to Tile game objects.

When clicked, it first checks from the AbilityManager if the last ability used was the ManipulateTile ability. If so, it checkss from the TileInfo component if the tile was highlighted and if there is no owner for the tile, and if so, set the owner of the tile to whoever highlighted the tile (as the last ability called should be ManipulateTile and the Commander who called it should also be the Commander who highlighted it), thus "manipulating" the tile and unhighlighting the rest of the tiles. 

This class could be renamed to TileOnClick and be used to handle all behaviours that concern a Tile being clicked, filtering the actions using AbilityManager's lastAbilityUsed()