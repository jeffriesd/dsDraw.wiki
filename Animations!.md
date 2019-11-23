# Animations in dsDraw
dsDraw supports timed drawings and animations in a synchronous way. Animations can be created by the user via the wait() command. 

## wait
```
wait(ms) where ms is a number of millseconds
```
The wait command causes program execution to halt for a moment. This is useful for creating simple animations. For example to show the breadth first search of a graph, one could define a function that colors all unvisited nodes in the queue and then pauses before the next iteration. This would allow the user to see the algorithm work over time. 

The canvas is locked for the duration of a wait command.
```
define bfsAnimation(graph, n) {
  visited = [false] * n;
  startNode = graph[0];
  visited[0] = true;
  q = [startNode];
  
  while (! q.empty()) { 
    v = q.pop();
    nb = v.neighbors();
    for (i = 0; i < nb.length; i = i + 1) { 
      if (! visited[nb[i].id]) {
        q.push(nb[i]);
        q.bg = "red";
      }
    }
    wait(1000);
}
```

## repaint()
Repaint is used to manually redraw the canvas in the middle of some function that does animation. By default, 
the canvas is redrawn at the end of every loop or function, but some animations will require explicit calls to repaint. This may be because the animation is better expressed as a couple of statements instead of a loop.

# Atomic animation commands

## translate(CanvasObject obj, Number dx, Number dy) 
Translate `obj` by `(dx, dy)`. Exception is thrown if `obj` is not a canvas object, `dx` is not a number, 
or `dy` is not a number. 
```
a = array()
translate(a, 100, 0)
tr(a, 100, 0)       // 'tr' is an alias of translate
```

## moveTo(CanvasObject obj, Number x, Number y)
Move `obj` to coordinates `(x, y)`. Exception is thrown if `obj` is not a canvas object, `x` is not a number, 
or `y` is not a number. 
```
a = array();
moveTo(a, 100, 10);
mt(a, 100, 10);     // 'mt' is an alias of moveTo
```

## resize(CanvasObject obj, Number w, Number h)
Resize `obj` to have width `w` and height `h`. Exception is thrown if `obj` is not a canvas object, `w` is not a number, or `h` is not a number. 
```
r = rbox();
resize(r, 400, 100); 
```

# Macro animation commands

## interpolate
```
interpolate(pathDict, [ms]) 

The ms argument is an optional numeric argument for number of milliseconds per frame.
The default value for ms is 100 and the minimum is 20. 

The pathDict argument is a dictionary of the following form:
{
  obj1 : { startPos : { x : 100, y : 200 } , 
           endPos: { x : 200, y: 300 }, 
           startTime : 0, endTime : 3 }, 
  obj2 : { ... },
  ...,
}

The keys must be labels of canvas objects and the entry for each object 
must be a dictionary with the following restrictions:
- required keys: endPos, endTime (startPos and startTime can be inferred as the objects 
  prior position and 0, respectively)
  - startPos and endPos are dictionaries with the form { x : _ , y : _ } with numeric entries
  - startTime and endTime are numbers and startTime < endTime
- possible keys: startPos, endPos, ctrl1, ctrl2, startTime, endTime
  - ctrl1 and ctrl2 are { x : _, y : _ } dicts like startPos and endPos. 
    they specify the control points of a bezier curve
  - if either control point is left unspecified, it will default to the midpoint 
    of startPos and endPos
```
The interpolate command takes takes a dictionary with canvas object labels as keys and 
point data dictionaries as values. Each entry describes a starting time and end time
(with 0s = the start of this animation) as well as a bezier curve describing the path.
The number of frames can be changed by changing the number of milliseconds per frame. 

The canvas is locked for the duration of an interpolate command.
```

interpolate({
  obj1 : { startPos : { x : 100, y : 200 } , 
           endPos: { x : 200, y: 300 }, 
           startTime : 0, endTime : 3 }, 
  obj2 : { ... },
  ...
}, msPerFrame)
