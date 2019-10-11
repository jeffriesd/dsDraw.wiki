# Graphs 
Graphs come in two varieties: directed, and undirected. These are specified by the `digraph` and `ugraph` keywords, respectively. Graphs support at most one edge between two nodes and are drawn using a physics simulation. The simulation requires a bounding box, which is displayed when the graph is selected. The drawing properties of the bounding box can be changed. Both types of graphs support the same properties and methods. Their initializer object is an adjacency list. 

Graph nodes are assigned unique indices upon insertion since values may not be unique. Their indices are only used
to uniquely identify the node objects for easy reference in programs (indices have no relation to value, position, etc.)

![graph](https://github.com/danjeffries96/dsDraw/blob/master/wiki/images/graph.png)

## Constructor
### ugraph(initializer, style)
### ugraph(initializer)
### ugraph()
### digraph(initializer, style)
### digraph(initializer)
### digraph()
Graphs can be constructed with an adjacency list, which must be a dictionary with the node values as keys and lists of neighboring node values as (dictionary) values. Default initializer is a complete graph with 15 nodes. 
```
triangle = ugraph({1 : [2], 2: [3], 3: [1] })
complete = ugraph()
linear = digraph({1 : [2], 2 : [3], 3: [4], 4: []})
```

## Configuration
Settings for graphs:
* **ff/fontFamily:** font family (HTML font family)  
* **fs/fontSize/font:** font size (integer)  
* **cs/cellSize:** cell size (integer)
* **indp:** index placement relative to cells (above/below)
* **ind:** hide/show indices of cells (true/false)  
* **val:** hide/show values of cells (true/false)  
* **bboxThickness:** thickness of drawn bounding box  
* **bboxStroke:** color of drawn bounding box  

Settings for nodes:
* **bg/background/fill:** background color (HTML color)
* **showVal:** show/hide value (true/false)
* **fg:** foreground (text) color (HTML color)
* **ind:** show/hide indices (true/false)

## Graph Methods

### addNode(Number value)
Insert a new node into the graph with provided value. 

### delNode(Number index)
Remove a node from the graph or produce error if index is not present.

### addEdge(Number fromIndex, Number toIndex) 
Add an edge from node with fromIndex to node with toIndex. Throws an exception if it already exists.


### delEdge(Number fromIndex, Number toIndex) 
Delete an edge from node with fromIndex to node with toIndex. Throws an exception if it doesn't exist.

### render()
Re-render graph 

## GraphNode Methods

### incoming()
Returns list of graph nodes with edges incoming to this one. 

### outgoing()
Returns list of graph nodes with edges outgoing from this one. 

Note for `ugraph`, `incoming()` and `outgoing()` are equivalent. 

