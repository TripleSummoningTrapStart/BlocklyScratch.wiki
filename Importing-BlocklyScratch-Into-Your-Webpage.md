# Importing Workspace and Toolbox
Add: 		
``` Javascript
    <script src="dependencies/d3/d3.js"></script>
    <script src="dependencies/JS-Interpreter/acorn_interpreter.js"></script>
    <script src="dependencies/string.min.js"></script>
    <script src="resources/assets/js/loop_functions.js"></script>
    <script src="resources/assets/js/workspace.js"></script>
    <script src="resources/assets/js/interpreter_init.js"></script>
    <script src="resources/assets/js/interpreter_functions.js"></script>
    <script src="resources/assets/js/stage.js"></script>
```

to your HTML file, these are all the required dependencies of blockly scratch as well as the needed libraries.

You will need to create a div to contain the workspace and toolbox:
```HTML
    <div id="blocklyArea">
        <p>Blockly goes here</p>
    </div>
    <xml id="toolbox" style="display: none"></xml>
    <div id="blocklyDiv"  style="position: absolute"></div>
```
The id's need to match in order for the code to properly inject blockly into the webpage. and the Style on the blocklyDiv needs to be the same in order for blockly to properly resize.

From here the workspace can be added through the Blockspace object to add the workspace and toolbox use:

``` Javascript
   Blockspace.loadAllBlocks();
   Blockspace.injectBlockly();
```

This will add the block workspace and the toolbox to the divs defined above.

## Adding the Run, Step, and Stop buttons to your webpage
If you want to run the block you have added to the workspace, you will need to add the Run, Step and Stop buttons to your webpage. This can be done through the CreateRunButton, CreateStepButton, and CreateStopButton functions of Blockspace. These functions require the div tag they will be added to.

Example:
``` Javascript
    Blockspace.createRunButton("buttonDiv");
    Blockspace.createStepButton("buttonDiv")
    Blockspace.createStopButton("buttonDiv");
```

Note: all three buttons do not need to be added

# Importing SVG Areas
This is very similar to importing the workspace and toolbox.

Add:
``` Javascript
    <script src="dependencies/d3/d3.js"></script>
    <script src="resources/assets/js/stage.js"></script>
````
to your HTML webpage. (These are already included above)

You will need to create a div for the stage, small sprite area, and/or console.
```HTML
   <div id="stage">
   </div>
```

## Inserting SVG Area
To insert the SVG stage, give it the div id where it should be inserted:
```JavaScript
   SVGAreas.createSVGStage("stage");
```

## Inserting both SVG sprite area and console as tabbed areas
To insert these two sections together as tabbed sections include the following and the div id:
```JavaScript
   SVGAreas.createTabSVGConsole("stage");
```
in your HTML file.

## Inserting only SVG sprite area
To only insert the SVG sprite area include:
```JavaScript
   SVGAreas.createSVGSprite("stage");
```
in your HTML file.

## Inserting only console
To only insert the console include:
```JavaScript
   SVGAreas.createConsole("stage");
```
in your HTML file.