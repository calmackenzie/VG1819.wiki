# Austin's Texture Cleaner

## HOW TO

### Open the tool
The tool can be found in the "texture cleaner" folder in the base project directory.

Open and build it in Visual Studio. The tool uses WPF to alter and display the image.

### CHOOSE A FILE
In order to load a file into the script, it MUST be in the bin/debug folder in the tool and it MUST be a .png.

This means that if you want to clean up a .tga you will need to first import it into a program like GIMP2 and export it as a png. 

### LET IT RUN
The tool will do the work for you. You can use the console to debug and see what pixel values are as they are altered.

### NAME THE FILE
Enter a filename for the new .png. Note that you do not need to add the .png extension on the end, the script will do that for you.

That's it!

## WHAT NEXT?

### ADDING TO GAME
You must first import the new png into a program such as GIMP2 and then export as .tga to be used in the game.
If you were prefer using .png in some case, that's fine too. 
Import the .png from the /bin/debug folder of the script, export as .tga to where you want it.

# FOOTNOTES

I realize this script is a bit lazy. There is no error catching so you will have to use it the way I guided above. The most important thing is that you place the files into the /debug folder. I did not build it as a "release" or fuck with additional folders. It works like this just for us.
