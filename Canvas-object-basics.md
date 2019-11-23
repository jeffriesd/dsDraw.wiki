# Tracking canvas state
All of the drawing in the application is done using an HTML5 `<canvas>` element. However, the canvas does not maintain
any state beyond the pixels that are drawn to it, so each object that gets drawn to the canvas must maintain its own state and be responsible for drawing itself to the canvas. The CanvasState (singleton) class wraps the `<canvas>` element, maintains an ordered list (later entries drawn on top of previous entries) of canvas objects, and implements the repaint method by calling draw() on each canvas object in the list. For more details see the technical documentation.

Everything the user can create, from text boxes to Latex equations to graphs, is a canvas object. This classification is broken into two subclasses: parent objects and child objects. Only parent objects are tracked by the CanvasState class, as parent objects are responsible for calling draw() on their children. 

# How objects get created
Parent objects are created with constructors and have 'labels' which correspond to variable mappings in the console environment. Parent objects can be created with click and drag or by invoking a command in the console. For example:
```
myArray = array()     // create new array with label 'myArray'
array()               // create new array with automatically assigned label
```
Invoking the array constructor creates a new array object, registers it with the canvas, and creates array-node (child) objects.

# Parent vs. child
The parent/child distinction is important to make for several reasons. First, child objects should be configurable as individuals and as a family of individuals. For instance, the user can hide array indices for the entire array, or 
only for selected elements. Another reason for this hierarchy is that actions on a child can affect their siblings, like when a user moves an array cell or linked list node, the entire structure gets moved with it. 


# Methods
All canvas objects support the following  methods:

### x()
Return (top-left) x coordinate of canvas object.
```
x = myArray.x();
```
### y()
Return (top-left) y coordinate of canvas object.
```
y = myArray.y();
```

### width()
Return width of canvas object.
```
w = myArray.width();
```

### height()
Return height of canvas object.
```
h = myArray.height();
```