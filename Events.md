#Events
The event blocks on BlocklyScratch mimic those found in [Scratch](https://scratch.mit.edu/).  An event block with no top connection and a curved top is considered to be a "hat" block.  Only blocks that are connected underneath a "hat" block in a program will be executed.   When they are executed depends on the particular event block and when it is activated.

The code to generate and call functions for event blocks can be found at [blocks/events.js](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/blockly/blocks/events.js) and [generators/jvascript/blocks/events.js](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/blockly/generators/javascript/events.js).
##When Clicked/Pressed Blocks
###When Run Clicked
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Events/whenRunClicked.png)

The "when run clicked" block is only activated when the run button is pushed.  Code that is underneath of the the run block is not ran until the program has begun to run (when run clicked), none of the other "hat" blocks in the program will work until the program is running.
###When This Sprite Clicked
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Events/whenSpriteClicked.png)

The "when this sprite clicked" blocked is only activated when that particular sprite is clicked.  Code underneath of this block executes after the sprite is clicked.
###When Key Pressed
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Events/whenKeyClicked.png)

The code underneath the "When key pressed" block executes after a particular button on the keyboard is pushed.  Valid possible key presses for this "hat" block to be activated is any letter a through z, number 0 to 9, the space bar, up arrow, down arrow, left arrow or right arrow.  One special case is to have the code under this block to execute whenever any key is pushed on the keyboard with the "any" option in the drop-down menu.

##When Value is Blocks
###When *Value* Greater Than *Numeric Value*
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Events/whenXGreaterThan.png)

The "When *Value* Greater Than *Numeric Value*" is a "hat" block which is only activated once a certain value (loudness, time, or video motion) is above a certain numerical value.  Once activated the code below this block will execute.
###When Backdrop Switches to *Backdrop*
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Events/whenBackdropSwitches.png)

The "when backdrop switches to *backdrop*" block is a "hat" block that activates when the backdrop for a program changes to a particular backdrop, as set by user using the drop down menu on the block.   Once activated the code below this block will execute.
##When message Received or Broadcast Blocks
###When I Receive *Message*
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Events/whenMessageRecieved.png)

The "when i receive *message*" is a "hat" block that waits for a certain message to be broadcast, and then once the message has been broadcast the code attached to this block will then execute.
###Broadcast Message
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Events/brodcastMessage.png)

The "broadcast message" blocks sends out a particulur message to be recieved by a "When i recive *message*" block.  Unlike most of the event blocks, this block is not a "hat" block, and thus to be executed it must be attached below a "hat" block, or attached to below a set of blocks that are then attached to a "hat" block.
###Broadcast Message and wait
![](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/resources/block-images/Events/brodcastMessageAndWait.png)

The "broadcast message and wait" block is very similar to the "broadcast message" block, but instead of going to any blocks attached below it, it waits for the "when i recive *message*" block to finish before executing the blocks attached below the "broadcast message and wait" block.