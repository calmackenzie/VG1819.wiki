# Making Sprite Sheets
## Part 1
1. Find a sprite sheet you want to use, such as:![](https://www.spriters-resource.com/resources/sheets/39/41785.png)

I find: https://www.spriters-resource.com/  to be a good website to find sprites

If the sprite sheet is already laid out in a manner similar to above (uniform), then you can move on to part 2, otherwise, keep reading.

You might find a sheet that you want to use like the following:
![](https://www.spriters-resource.com/resources/sheets/13/13979.png)

Where the sprites are not uniform.  In this case, download ShoeBox: https://renderhjs.net/shoebox/ (make sure to follow it's installation instructions on that link!)
And open open it up.
Click on the "Animation" tab located at the bottom.
![](https://i.imgur.com/6xvTliv.png)

Then drag your sheet onto "Frame Sheet" like so:
![](https://i.imgur.com/tSl7qGT.png)

You will see something like this:
![](https://i.imgur.com/9uUHCMB.png)

If your sprites are really close together you need to add padding in the advanced settings menu.
![](https://i.imgur.com/9MjouQX.png)

In the above image you can see the bounding boxes for the sprites. It is easy to see the problem where the character will look like they are moving because the width of the sprite changes in this picture.  I am not sure how to solve this; there may be another tool online to auto-generate better sheets than ShoeBox (ShoeBox may even have an option to fix this, I am not sure). It may even be possible to combine two tools to fix this problem -- ShoeBox has a tool to extract the individual images, if another tool exists to construct from individual images then this problem would be solved. Native uniform sheets ( like the dwarf sheet ) are laid out to not have this problem.

Finally click apply, and then save. It will save your new sheet in the same folder you dragged it in from.

## Part 2

Convert your image to .tga; this website: https://image.online-convert.com/convert-to-tga  works for me.

## Part 3 - JSON
In _Project\data\sprites\ there are some already made json files of sprite sheets as examples. I will go through the WizardSheet, but first, MasterSpriteSheet.json.
MasterSpriteSheet.json loads the other sprite sheets into the game, just put the name of the json file like the others to have your sheet loaded.

WizardSheet.json:
```
{
	"name" : "wizard",
	"texture" : "textures/sprites/units/humans/wizard_sheet.tga",
	
	"sheetwidth" : 1024,
	"sheetheight" : 1024,
	
	"characterwidth" : 84,
	"characterheight" : 95,
	
	"padding" : 10,
	
	"animations" : [
		{
			"name" : "idle",
			"startpos" : [3,0],
			"endpos" : [5,0],
			"time" : 1.5
		}	
	],
	
	"defaultanimation" : "idle"
}
```
name : The name of the character. This is the string used to assign a spritesheet to a sprite animator.

texture: The path to the sprite sheet texture

sheetwidth: The width of the texture in pixels

sheetheight: The height of the texture in pixels

characterwidth: The width of each block of animation. This would be the width of the black box you saw in ShoeBox. This requires some guess work, but if you have an image editing tool with a selection tool that shows you the width and height of what you have selected then you can just select a box around the widest frame of animation to get your width.

characterheight: The height of each block of animation. 

padding: Any padding between frames (applied to X and Y)

animations: An array of animations:
`name`: The name of the animation, used to change animation in code
`startpos`: The starting frame (x,y) on your sprite sheet of the animation
`endpos`: The ending frame (x,y) on your sprite sheet of the animation. Animations are played left to right, going to the next row when needed. For the WizardSheet, he has one animation, "idle". Its first frame is [3,0] -> the third frame of the top row, and its last frame is [5,0] -> the fifth frame of the top row.
`time`: How long (in seconds) the animation should take

default animation: The name of the default animation

## Part 4 - Attaching to GameObject
Each GameObject that wants a sprite needs a SpriteRenderable, and a SpriteAnimator.  SpriteRenderable takes no parameters.  SpriteAnimator takes one parameter, "spritename", which is the name of a character in a sprite sheet (e.g. "wizard")
  