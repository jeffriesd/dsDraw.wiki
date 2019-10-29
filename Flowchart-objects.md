# Flowchart tools

## Flowchart box commands: 
```
rectbox()   // rectangle
roundbox()   // rounded rectangle
dbox()      // diamond
pbox()      // parallelogram 
conn()      // connector
text()      // textbox
math()      // latex 
image()     // image (must provide url)
```

Flowchart objects `rectbox`, `roundbox`, `dbox`, `pbox`, `conn` have the following properties:
* fontFamily  
* fontSize   
* verticalAlign  
* horizontalAlign  
* fill   
* fg  

`text` and `math` objects have the following properties:  
* fontFamily  
* fontSize   
* verticalAlign  
* horizontalAlign  

while `image` has only a single property: 
* url 

### Arrows
Select the curved arrow tool and click and drag to create a new arrow.
To change the curvature, click anywhere on the arrow so it becomes highlighted. 
Drag the blue points to change the curvature. Click and drag either end of the arrow
to change its endpoints.

![gif cannot be loaded](https://github.com/danjeffries96/dsDraw/blob/master/docs/screenshots/arrow.gif)

Arrows can also be created with the `arrow` command:

```
arrow(CanvasObj from, CanvasObj to)
- creates a new CurvedArrow object anchored between from and to. 
- from and to must be canvas objects or null (no anchor at that endpoint) 
```
For example:
```
arrow();      // creates an arrow with no anchors

$a = array(); 
arrow($a[0], $a[5]);    // creates an arrow anchored between array cells
arrow($a[0], null);     // creates an arrow that is only anchored at its starting point
```

### Flowchart boxes
There are five types of flowchart boxes currently: rectangle, rounded rectangle,
diamond, parallelogram, and connector (circle). 
The functionality is the same for each. To create a new
flowchart text box, click where the upper left corner should appear and drag
to where the bottom right corner should appear. 
![gif cannot be loaded](https://github.com/danjeffries96/dsDraw/blob/master/docs/screenshots/flowchart-para.gif)

Click on the flowchart box to edit the text. Current supported options are font family, font size, and alignment (left, center, right, or top, center). Flowchart boxes can also be resized
by clicking and dragging from the bottom right corner.

# Plain (no background) text boxes
'Plain' text boxes are the same as flowchart text boxes, but they have no visible border or background. A dotted-outline of the border is shown in the editor for usability purposes,
but only the text is recorded to the video product. Text boxes support the same alignments as flowchart boxes.
![gif cannot be loaded](https://github.com/danjeffries96/dsDraw/blob/master/docs/screenshots/plain-text-box.gif)

# Latex equations
Vanilla Latex equations can also be rendered on the canvas (using the MathJax library under the Apache-2.0 license). To do so, create a new MathBox object and enter the equation latex without
as it would appear between '$' symbols in a latex document. The rendered image automatically fills the space of the MathBox object and is resizable.
![gif cannot be loaded](https://github.com/danjeffries96/dsDraw/blob/master/docs/screenshots/math.gif)

# Images 
Images are currently supported through URL only. This may not work for all sources due to Cross-Site-Origin policy. Image upload is coming in the future. 
Currently ImageBox only has a single property: url. 

![gif cannot be loaded](https://github.com/danjeffries96/dsDraw/blob/master/wiki/images/imagebox.gif)
