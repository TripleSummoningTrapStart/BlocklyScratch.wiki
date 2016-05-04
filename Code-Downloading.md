# Download Code

Downloading code currently downloads a JavaScript file that contains all outside functions, such as motion functions that must be called outside the interpreter, and the execution code.

In order to get all necessary functions downloaded, the page converts the workspace to code, but with the flag that it's downloading code. In each block code generator, it checks to see if it's downloading the code and, if necessary, using String.js, it gives the outside function declaration rather than the code to be run. Then, the page removes duplicate functions from the string, and converts the workspace to code, again. However, this time, all blocks generate their executed code. 

If you want this functionality on your webpage add the following code:

```Javascript
    Blockspace.createDownloadCodeButton("buttonDiv");
```
ButtonDiv will be the specific id for the div you wish to have the button added to