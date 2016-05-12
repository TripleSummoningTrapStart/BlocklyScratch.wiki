# Blocks
##Added Files
###Blockly/Blocks
BlocklyScratch adds the following blocks to the blockly/blocks folder:
events.js
pen.js
motion.js

##3Blockly/Generators
BlocklyScratch add the following blocks to the blockly/generators folder:
events.js
pen.js
motion.js

##Changed Files:

# Generators


# Color (Setting HSV in Blocks)
Color has been changed to allow each category of blocks to have its own set of HSV values, and really, each block could, but currently colors are set by category. The main changes to this are in [blockly/core/block.js](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/blockly/core/block.js) in the setColour function. Instead of only taking the hue, it takes the hue, saturation, and value values of the block. In addition to this, each block category contains a category hue, category saturation, and category value. 

# Workspace to Code
The workspaceToCode function in [blockly/core/generator.js](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/blockly/core/generator.js) has been modified to only convert code under an 'event_hat' block, which are located in [blockly/blocks/events.js](https://github.com/TripleSummoningTrapStart/BlocklyScratch/blob/master/blockly/blocks/events.js).