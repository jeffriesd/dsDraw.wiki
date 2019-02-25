# Binary Heaps
Binary heaps are created using the __bheap__ keyword. They are stored as arrays but represented
as binary trees. Binary heaps maintain the (min) heap property, 
meaning the value of a node is always less than or equal to the values of its child nodes.

Currently binary heaps only
support numeric values.

## Constructor
### bheap(initializer, style)
### bheap(initializer)
### bheap()
Binary heaps can be constructed with an initializer, which is either the string "random" or a list
of integer values. Elements from the initializer are inserted in the order in which they appear.
Binary heaps can also be constructed with a style dict object with property names as keys and the desired settings as values.

## Configuration
Settings for binary heaps:
* **ff/fontFamily:** font family (HTML font family)  
* **fs/fontSize/font:** font size (integer)  
* **cs/cellSize:** cell size (integer)
* **indp:** index placement relative to cells (above/below)
* **ind:** hide/show indices of cells (true/false)
* **val:** hide/show values of cells (true/false)
* **hs:** horizontal (between siblings) separation parameter for rendering algorithm (integer)
* **vs:** vertical (between levels) separation parameter for rendering algorithm (integer)

Settings for nodes:
* **bg/background/fill:** background color (HTML color)
* **showVal:** show/hide value (true/false)
* **fg:** foreground (text) color (HTML color)
* **ind:** show/hide indices (true/false)

## Binary heap Accessor
Binary heaps support single element and range access just like arrays/BSTs. Heap nodes are selected by
value (as opposed to index) so `myHeap[3:15]` selects nodes with values between 3 (inclusive) and 15 (exclusive).

## Binary Heap Methods

### insert(Number value)
Insert a new node into the heap with provided value
```
myHeap.insert(3)
```

### pop()
Remove root of heap and return the BinaryHeapNode object
```
min = myHeap.pop()
```

### find(Number value)
Returns BinaryHeapNode object with provided value or null if no such node exists.

### decr(BinaryHeapNode node, Number newKey)
Decrease key of provided BinaryHeapNode and perform sift up/down to restore heap property.

## BinaryHeapNode Methods

### value()
###### Note: BinaryHeapNode 'value' is method and not property because 'value' is not directly modifiable
Returns value of node 