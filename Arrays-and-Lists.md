## Configuration
Settings for arrays/lists:  
* **ff/fontFamily:** set font family (HTML font family)  
* **fs/fontSize/font:** set font size (integer)  
* **label:** show/hide label (on/off)  
* **ds/display:** change display style (cell/tower for arrray, square/circle for list)
* **cs/cellSize:** change cell size (integer)
* **ind:** index placement relative to cells (above/below)

Settings for cells:
* **bg/background/fill:** set background color (any valid HTML color)
* **=:** set value (float or integer)
* **value/val:** show/hide values (on/off)
* **border:** border thickness (integer)
* **fg:** set foreground (text) color (HTML color)
* **ind:** show/hide indices (on/off)

```
myarr123 ind below    // draw array indices below the cells (better for tower display)
myarr123 ds tower     // set array display style to tower
myarr123[0:5] = 2     // set cell values to 2 for cells [inclusive:exclusive]
myarr123[] bg #f00    // set background to red for entire range of cells
```

## Array Commands

### resize(int newLength):
###### Precondition:  Input is checked and command fails if newLength < 1.
Change array length to newLength. If newLength is smaller than current length, the array is truncated.
Otherwise it is filled to newLength with random values.
```
myarr123.resize 5
```

### swap(int i, int j):
###### Precondition: Input is checked and command fails if either i or j is < 0 or >= array length.
Swap cells at indices i and j. 
Cell objects themselves are swapped, not just values, so colors and other cell-specific settings are retained.
```
myarr123.swap 2 5
```
### arc(int i, int j):
###### Precondition: Input is checked and command fails if either i or j is < 0 or >= array length.
Draws an arc from cell i to cell j anchored at the top middle edge of each of these cells. The arc can be 
removed by clicking on it and clicking the delete button or by executing the same command again.
```
myarr123.arc 0 4
```
Currently arcs only anchor on top of the array, so it doesn't play well with the tower display style.


## List Commands

### insert(string fromIndex, int value):
###### Precondition: Input is checked and command fails if _fromIndex_ is not a valid index in the list.
Creates a new node with provided value with a link from the indexed node to the new node.
```
mylist.insert 0 50
```

### link(string fromIndex, string toIndex):
###### Precondition: Input is checked and command fails if either_fromIndex_ or _toIndex_ is not a valid index in the list.
Creates a new link between indicated nodes.

### cut(string fromIndex, string toIndex:
###### Precondition: Input is checked and command fails if either_fromIndex_ or _toIndex_ is not a valid index in the list.
Removes an existing link between indicated nodes.
