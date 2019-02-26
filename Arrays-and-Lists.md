# Arrays
Arrays are created using the __array__ keyword. They are represented as series of cells with indices and values. Their values can be floats or integers (mixed types is ok). Arrays can be extended or contracted, and their contents can be copied to other arrays.

## Constructor
### array(initializer, style)
### array(initializer)
### array()
Arrays can be constructed with an initializer, which is either the string "random" or a list
of integer values.
It can also be constructed with a style dict object with property names as keys and the desired settings as values.

## Array Accessor
Arrays support single element and range access just like lists. Array cells are selected by positional index.
```
myArr = array([5, 6, 7, 8])
myArr[0]    // returns ArrayNode(5)
myArr[1:3]  // returns [ArrayNode(6), ArrayNode(7), ArrayNode(8)]
myArray[:]  // returns [ArrayNode(5), ArrayNode(6), ArrayNode(7), ArrayNode(8)]
```

# Linked Lists
Linked lists are created using the __linked__ keyword. Like arrays, linked lists consist of cells or nodes. Linked list nodes also have indices which are assigned increasing numerically by default.

## Configuration
Settings for arrays/linked lists:  
* **ff/fontFamily:** set font family (HTML font family)  
* **fs/fontSize/font:** set font size (integer)  
* **ds/display:** change display style (cell/tower for arrray, square/circle for linked lists)
* **cs/cellSize:** change cell size (integer)
* **indp:** index placement relative to cells (above/below)
* **ind:** hide/show indices of cells (true/false)
* **val:** hide/show values of cells (true/false)

Settings for cells/nodes:
* **bg/background/fill:** set background color (any valid HTML color)
* **value:** set value (float or integer)
* **showVal:** show/hide value (true/false)
* **border:** border thickness (integer)
* **fg:** set foreground (text) color (HTML color)
* **ind:** show/hide indices (true/false)

```
myarr123.ind = "below"    // draw array indices below the cells (better for tower display)
myarr123.ds = "tower"     // set array display style to tower
myarr123[:].bg #f00       // set background to red for entire range of cells
```

## Array Methods

### resize(int newLength):
###### Precondition:  Input is checked and command fails if newLength < 1.
Change array length to newLength. If newLength is smaller than current length, the array is truncated.
Otherwise it is filled to newLength with random values.
```
myarr123.resize(5)
```

### copy(Array1D destArr, [int numCopy], [int srcIndex], [int destIndex]):
###### Precondition: Input is checked and command fails if _destArr_ is undefined or doesn't reference an array. Indices are also checked.

###### Defaults: _numCopy_: length of this array, _srcIndex_: 0, _destIndex_: 0

Copies the contents from this array to the array referred to by _destLabel_. Copying begins at _srcIndex_ at ends at __min__(_srcIndex_ + _numCopy_, _this.length_). Copied values replace the contents of the destination array starting at _destIndex_ and ending at __min__(_destIndex_ + _numCopy_, _this.length_)

### swap(int i, int j):
###### Precondition: Input is checked and command fails if either i or j is < 0 or >= array length.
Swap cells at indices i and j. 
Cell objects themselves are swapped, not just values, so colors and other cell-specific settings are retained.
```
myarr123.swap(2, 5)
```
### arc(int i, int j):
###### Precondition: Input is checked and command fails if either i or j is < 0 or >= array length.
Draws an arc from cell i to cell j anchored at the top middle edge of each of these cells. The arc can be 
removed by clicking on it and clicking the delete button or by executing the same command again.
```
myarr123.arc(0, 4)
```
Currently arcs only anchor on top of the array, so it doesn't play well with the tower display style.

### sort():
Sorts array using stable sort.
```
myarr123.sort()
```

## Linked List Methods

### insert(int fromIndex, int value):
###### Precondition: Input is checked and command fails if _fromIndex_ is not a valid index in the list.
Creates a new node with provided value with a link from the indexed node to the new node.
```
mylist.insert(0, 50)
```

### link(int fromIndex, int toIndex):
###### Precondition: Input is checked and command fails if either _fromIndex_ or _toIndex_ is not a valid index in the list.
Creates a new link between indicated nodes.

### cut(int fromIndex, int toIndex):
###### Precondition: Input is checked and command fails if either _fromIndex_ or _toIndex_ is not a valid index in the list.
Removes an existing link between indicated nodes.

### remove(int index)
Remove a node and any arcs connected to it.
