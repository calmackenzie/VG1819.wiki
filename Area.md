# Flow

After request an ability, unit interaction manager will create and trigger Set_Area_Pattern event.
Then when you move mouse on to a new tile. It will be pivot tile and display the area.
When you clicked the tile, it will send all tiles in the area.

# Data Structure 

Data has "area_mode", "area_fix", "area_min","area_max","area_len".

"area_mode" and "area_fix" are necessary for area. If there's no "area_mode", it will set to default mode which is point pattern. 

"area_fix" should be either 0 or 1. 0 means false, 1 means true. When "area_fix" is true, origin will be pivot and it will not accept new pivot. 

### "area_mode"
Possible value: "point","span","lineV","lineH","square","triangle"

"point" is default. It's same as no area. Can be fixed.

"span" is same as range. It spans from center to edge. It requires "area_min" and "area_max". Can be fixed.

"lineV" is a line from origin point go through pivot. It has direction. It requires "area_len".

"lineH" is a line go through pivot and pass by origin. It's perpendicular to line of pivot-origin. It has direction. It requires "area_len". It uses half of length to extends to two sides of pivot, so length 2 and 3 will result same.

"square" is a square which has pivot as center. It requires "area_min" and "area_max". It also uses half of length, so "area_max" 2 and 3 will result same. Can be fixed.

"triangle" is a combination of "lineV" and "span". It has direction. It will span its area as it goes farther. It requires "area_len".

### "area_filter"

There can be filter of area as well. Just use "area_filter" for number of filter and then actual filters you want in "area_filter0","area_filter1"...