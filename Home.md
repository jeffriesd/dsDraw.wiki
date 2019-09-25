# Overview
To create content with dsDraw, the user will enter commands to draw data structures and other canvas objects (e.g. text boxes, equations) on the canvas. There is an interactive console running a basic REPL (read-evaluate-print-loop) that parses and evaluates code from the user. 

dsDraw uses a (currently unnamed) basic C-like language with familiar syntax for expressions, assignments, and control flow. Note constructors for canvas objects do not require a "new" keyword, and the created objects are automatically drawn to the canvas.

Some useful functions:  
__delete(objName)__ - remove an object with label objName from the canvas   
__rand()__ - returns a floating point number from 0 (inclusive) to 1 (exclusive)  
__randn(lo, hi)__ - returns an integer from lo (inclusive) to hi (exclusive)  
__randn(hi)__ - returns an integer from 0 (inclusive) to hi (exclusive)  
__randn()__ - returns an integer from 0 (inclusive) to 100 (exclusive)  

The remaining functions are canvas object constructors and methods. 

Editor hotkeys:
* T - open terminal
* Esc - closeose terminal
* R - start recording
* P - pause/play
* Ctrl + Z - undo command
* Ctrl + Y - redo command
* Ctrl + Alt + y -  redo command but fast-forwarding animation
