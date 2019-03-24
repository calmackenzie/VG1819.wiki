# Points

Other than killing opponent's commander, there's another way to win the game.

It's getting enough point. When one player reach the points cap( often 100), he wins the game. 
How to get points is explained below in each mode.
Since the game check points from player 0 to player 1, if they reach point at same time, player 0 will always win. It's possible because players may gain points at same time.

# Tile

Mode is associated with tiles. So the mode is defined by map, and it's possible to combined different mode by putting different special tiles on the same map.
All modes have same goal, gain points. If you want various way to gain points, just assign different modes' tiles.
This is technically allowed and it's feature.

# Mode

There are currently 3 modes. And all modes check condition and gain points at end of the entire game turn. If player can destroy enemy units at same turn, the other player will not gain points even it reaches target.

## Control Area

There are a few tiles are assigned as control area. They are labelled by white flags. 
If on the end of one turn, there's only one player's unit on the area, this player will gain points based on how many units are on the tiles.
Default setting is based on level. 1 Lv1 unit gain 1 point and 1 Lv3 unit gain 3 points. No level unit, such as commander or structure will gain 1 point only.

At the end of turn, only one player will gain points, so with only this mode, reaching point cap at same point is impossible.

## Attack/Defend

Player 0 will be attacker and player 1 will be defender. This is constant (stated at "DefendArea.cpp"), so it must be careful to place spawn point for each player when create new map. Otherwise, things like attacker is in the defend area at beginning may happen.

In this mode, there are tiles that's labelled by blue flags. These tiles are defend area.
At end of the turn, if attacker has units on the area, attacker will gain points. It's same as control area mode. Player gains points based on number of units.
Default setting is based on unit level as well.
And at every end of turn, defender will automatically gain a constant amount of points.
Default setting is 4 points per turn, so it means defender has to defend for 25 turns.

Both players gain points at end of turn, reaching point cap at same point is possible.

## Capture

In this mode, there are 3 types of special tiles. Two of them are drop item area, one for each player. And the other one is item spawn area.

Default item is shinning dark crystal. (it's sprites, 3d model take too much memory and spawn too slow )

After delay several turns, items may spawn randomly on item spawn area at constant rate.
Units can go to the tile and pick up items. And if a unit with item is stand on drop item area and end of turn, the unit will drop the item and player gain points.
Player may have multiple drop area tiles based on map design, but player must drop items on its own area. Drop area is labelled by chest with different color. While item spawn area has no label.

Default setting is 10 points per item.

Both players gain points at end of turn, reaching point cap at same point is possible.