# Overview
To create content with dsDraw, the user will use commands to draw data structures and other canvas objects (e.g. text boxes, equations) on the canvas. There is an interactive console running a basic REPL (read-evaluate-print-loop) that parses and evaluates code from the user. 

dsDraw uses a (currently unnamed) basic C-like language with familiar syntax for expressions, assignments, and control flow. Note constructors for canvas objects do not require a "new" keyword, and the created objects are automatically drawn to the canvas.

