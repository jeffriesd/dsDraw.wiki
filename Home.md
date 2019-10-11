# Overview

![oops](https://github.com/danjeffries96/dsDraw/blob/master/tutorial/tutorial.mp4)

> NOTE: dsDraw is most compatible with Firefox

To create content with dsDraw, the user will enter commands to draw data structures and other canvas objects (e.g. text boxes, equations) on the canvas. There is an interactive console running a basic REPL (read-evaluate-print-loop) that parses and evaluates code from the user. 

dsDraw uses a basic C-like language with familiar syntax for expressions, assignments, and control flow. Note constructors for canvas objects do not require a "new" keyword, and the created objects are automatically drawn to the canvas.

## Editor hotkeys:
* __T__ - open terminal
* __Esc__ - close terminal
* __R__ - start recording
* __P__ - pause/play
* __Ctrl + Z__ - undo command
* __Ctrl + Y__ - redo command
* __Ctrl + Alt + Y__ -  redo command but fast-forwarding animation

* __Ctrl + Drag__ - move selection
* __Alt + Drag__ - clone selection
* __Shift + Drag__ - enforces mouse path to follow X or Y axis (good for moving an object perfectly horizontally/vertically)
