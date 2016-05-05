#Motion Blocks
Motion blocks are created to mimic those used in [Scratch](https://scratch.mit.edu/).  To implement the motion blocks the underlying program using matrix transforms on the spriteSVG to make it move to the appropriate locations in the sprite area (or outside it).  It also uses matrix transformations, to rotate, turn and point the sprite in the appropriate direction.

The code to generate and call functions for event blocks can be found at [blocks/motion.js](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/blockly/blocks/motion.js) and [generators/jvascript/blocks/motion.js](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/blockly/generators/javascript/motion.js).
##Move Steps Block
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Motion/MoveXSteps.png)

The "Move Steps Block" makes the sprite move a set number steps forward in whatever direction it is facing.
##If on edge bounce
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Motion/OnEdgeBounce.png)

The "If on edge bounce" block determines if the sprite is on the edge, and if it is, uses physics calculations to bounce it off the edge and head back into the sprite area.
##Go-To Blocks
###Go-To Mouse Block
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Motion/GoToMouse.png)

the "go-to mouse" block moves the sprite to where the mouse is located.
###Go-To X and Y Block
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Motion/GoToXY.png)

The "Go-To X and Y" block takes in a x and y value, and sets the x and y value of the sprite to match the input x and y, and moves the sprite to the new location.
###Glide-To Block
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Motion/Glide.png)

The "Glide-To" block takes in 3 inputs, the first is a time (t) in seconds, the last 2 are new x and y values in which to travel to.  Over the course of t seconds, the sprite will glide to the new location (x,y), stopping at the new location as the set amount of time expires.
##Point Blocks
###Point in Direction Block
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Motion/PointInDirection.png)

The "Point in Direction" block takes the sprite and makes it face a specified number of degrees from the origin(straight out to the right).
###Point Towards Mouse Block
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Motion/PointTowardMouse.png)

The "point towards mouse" block takes the sprite and causes it to point in the direction of where the mouse is.
##Rotation Blocks
###Turn Clockwise Block
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Motion/TurnClockwise.png)

The "turn clockwise" block turns the sprite a specified number of degrees in a clockwise direction.
###Turn Counter-Clockwise Block
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Motion/TurnCounterClockwise.png)

The "turn counter-clockwise" block turns the sprite a specified number of degrees in a counter-clockwise direction.
###Set rotation-style Block
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Motion/SetRotation.png)

The "set rotation-style" block allows for the object to either rotate left-right, all the way around, or not rotate at all.  By setting the rotating-style you allow the sprite to start rotating (unless "don't-rotate") is selected from drop down menu.
##Changing x and y Values Blocks
###Change x By Block
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Motion/ChangeX.png)

The "change x by" block changes the value of x by a set amount, and moves sprite to its new position.
###Change y By Block 
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Motion/changeY.png)

Similar to the "change x by" block, the "change y by" block changes the value of y by a set amount, and moves sprite to its new position.
###Set x To Block
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Motion/SetX.png)

The "set x to" block sets the x value of a sprite to a certain value(inside input) and moves sprite to its new position.
###Set y To Block
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Motion/setY.png)

Similar to the "set x to" block, the "set y to" block sets the y value of a sprite to a certain value(inside input) and moves sprite to its new position.