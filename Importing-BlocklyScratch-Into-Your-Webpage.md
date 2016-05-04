# Importing Workspace and Toolbox
Add: 		
    <script src="dependencies/d3/d3.js"></script>
    <script src="dependencies/JS-Interpreter/acorn_interpreter.js"></script>
    <script src="dependencies/string.min.js"></script>
    <script src="resources/assets/js/loop_functions.js"></script>
    <script src="resources/assets/js/workspace.js"></script>
    <script src="resources/assets/js/interpreter_init.js"></script>
    <script src="resources/assets/js/interpreter_functions.js"></script>
    <script src="resources/assets/js/stage.js"></script>

to your HTML file, these are all the required dependencies of blockly scratch as well as the needed libraries.

You will need to create a div to contain the workspace and toolbox:
               	<div id="blocklyArea">
			<p>Blockly goes here</p>
		</div>
                <xml id="toolbox" style="display: none"></xml>
               <div id="blocklyDiv"  style="position: absolute"></div>
The id's need to match in order for the code to properly inject blockly into the webpage. and the Style on the blocklyDiv needs to be the same in order for blockly to properly resize.
# Importing SVG Areas