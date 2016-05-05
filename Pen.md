# Pen Blocks

Pen blocks, here, are used to mimic the pen blocks in [Scratch](scratch.mit.edu). These are used to draw on the sprite area.  When the pen is down, any movement to the sprite (who has it's pen down), will cause a line to be drawn on the screen.  The default values for the line include the color being 196, the thickness of pen being 4, and the shade being 0.937.  

Values for the color and shade of the block are done using HSV values (hue, saturation, and value).  Change Color, or set Color changes the value of Hue.  Change/set Shade changes the value of Value.  Hue can have any value between 0 and 360.  Saturation and Value each have a valid range of 0 to 1 (decimal).  For the shade blocks, the valid range of values is 0 to 100, as the code transfers these values to decimal, by dividing the input by 100.  The code for changing (or setting) color/shade have built in checks to see if the values of Hue, Saturation, or Value are out of the valid range, and if they are, it adjusts the value appropriately to be within the valid range.

The code to generate and call functions for pen blocks can be found at [blocks/pen.js](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/blockly/blocks/pen.js) and [generators/javascript/pen.js](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/blockly/generators/javascript/pen.js).


##General Pen Blocks
### Clear Block
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Pen/Clear.PNG)

The Clear Block will remove all SVG images added by any of the penblocks when the block is ran
### Stamp Block
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Pen/Stamp.PNG)

The Stamp Block will copy the sprite at its current location. This copy will not be able to be interactied with

##Blocks to Activate/Deactivate Pen
### Pen Down Block
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Pen/Down.PNG)

The Pen Down block sets the pen down on the canvas, and allows for the ability to draw lines.  Any motion of the sprite following a Pen Down block will cause a line to be drawn, unless a Pen Up block is present.
### Pen Up Block
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Pen/Up.PNG)

The Pen Up Block takes the pen off of the canvas, any movement of the sprite following a Pen Up block will not be implemented unless there is another Pen Down block somewhere following the Pen Up block.
##Pen Color Blocks
### Change Pen Colour Block
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Pen/Change%20Colour.PNG)

The change pen colour block will change the pen color by a set amount.  Valid ranges for the Pen colour range are from 0 to 360.  If the pen color goes below 0, the direction of color change will become positive, and the pen colour will be multiplied by -1.  If the pen color goes above 360, the direction of color change will become negative and the pen colour will be set to pencoloour -2*(pen colour - 360).
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Pen/Set%20Colour%20-%20Options.PNG)

### Set Pen Colour Block - With Number
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Pen/Set%20Colour.PNG)u

The set pen colour block sets the color of the pen to a given numeric value, much like the change colour by block, the program will update the number accordingly if it is above or below the valid range (0 to 360).
##Pen Shade Blocks
### Change Pen Shade Block
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Pen/Change%20Shade.PNG)

The change pen shade block will change the pen color by a set amount.  Valid ranges for the Pen shade range are from 0 to 1. Valid values for entering into pen shade block are 0 to 100, the program then trasnlates that to true shade color by dividing it by 100 beofre updating shade value similar to how color is updated.  If the pen color goes below 0, the direction of color change will become positive, and the pen shade will be multiplied by -1.  If the pen color goes above 1, the direction of color change will become negative and the pen shade will be set to penshade -2*(penshade - 1).
### Set Pen Shade Block
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Pen/Set%20Shade.PNG)

The set pen shade block sets the shade of the pen to a certian value, much like the change shade block, the program will update the number accordingly if it is above or below the valid range (0 to 1 value,  0 to 100 inputed into block).
##Pen Size Blocks
### Change Pen Size Block
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Pen/Change%20Size.PNG)

The change pen size block will change the size (thickness) of the pen as it draws lines accross the stage area.
### Set Pen Size Block
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Pen/Set%20Size.PNG)

The set pen size blocks sets the size(thickness) of to the given value provided.  