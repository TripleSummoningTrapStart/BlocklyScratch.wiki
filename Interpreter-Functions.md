# Interpreter Init
    The interpreter_init file contains wrapper function creation for all functions in the interpreter_functions file. This is needed for the interpreter to run functions that deal with the SVG Areas, including SVG stage, SVG small area, and the console.

# Interpreter Functions
    The interpreter_functions file contains all functions that interact with objects outside the workspace, most specifically, the SVG Areas. In order for the interpreter to call these functions, there must be a wrapper for each function in the interpreter_init file. 