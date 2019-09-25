# Animations in dsDraw
dsDraw supports timed drawings and animations in a synchronous way. Animations can be created by the user via the wait() command. 

## wait(ms) 
The wait command takes a numeric argument that specifies a number of seconds to halt program execution. This is useful for creating simple animations. For example to show the breadth first search of a graph, one could define a function that colors all unvisited nodes in the queue and then pauses before the next iteration. This would allow the user to see the algorithm work over time. 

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

## move


# Macro animation commands

## animate
Path is always a bezier curve but if control points are unspecified they are set to the midpoint.

animate(
  obj1 : { startPos : { x : 100, y : 200 } , endPos: { x : 200, y: 300 }, startTime : 0, endTime : 3 }, 
  obj2 : { ... },
  ...,
)
