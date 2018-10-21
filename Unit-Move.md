Unit move starts with click on Unit.

Then it will register an event for getting target tile. And then it will trigger highlight tile event with range information.

Then the board creator will highlight tiles that are in the range(it won't check anything such as obstacle). So the unit must be set on the board, otherwise it will cause error. If one highlighted tile is clicked, it will trigger the unit move event and send the tile self to unit move. If other tiles are clicked, the unit move will cancel.

After unit move listen to the event, it will set its current tile to that tile. Unit move will deregister the event. Then it will let unit knows it already moved. It cannot move again this turn.

And in unit move's Update function, the unit will move itself to target tile in some frames. It will move horizontally first then vertically. 

### setTile

Units have to set on the board using `setTile` function. It has two overloaded function.
One takes a tile game object. The other one takes coordinates of tile.
First function set position immediately. Second function will look for the tile and set position in `Update()`.
Should always use second function when board isn't created. 
