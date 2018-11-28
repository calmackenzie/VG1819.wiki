# Map

Map is a list of number. First two number represent the dimension, x and z. 

Then it's the 2d array for map. 

Number represents the land type. Start at 1.

-1 represents the spawn point for commander. Its land type is grass type. I set it to default because grass land has no effect.

There must be exact 2 commander spawn points

When set tile to (-1,-1) or any other combination with negative number, the unit move will set its tile to spawn point. But it's random for which spawn point.

# Map Editor

This is a html page. I use javascript to program. It's small and light weight.

1. Set the dimension of map.

2. Click any button then click any button in the map to "paint". 

3. Click output.

4. Copy and paste all numbers to the file "map"

5. Remove space that's in the negative number