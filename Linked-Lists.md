# Linked Lists
Linked lists are created using the __linked__ keyword. Linked lists consist of nodes with values and arcs between them. Linked list nodes also have indices which are assigned when new nodes are inserted.

## Configuration
Settings for arrays/linked lists:  
* **ff/fontFamily:** set font family (HTML font family)  
* **fs/fontSize/font:** set font size (integer)  
* **ds/display:** change display style (cell/tower for arrray, square/circle for linked lists)
* **cs/cellSize:** change cell size (integer)
* **indp:** index placement relative to cells (above/below)
* **ind:** hide/show indices of cells (true/false)
* **val:** hide/show values of cells (true/false)

Settings for nodes:
* **bg/background/fill:** set background color (any valid HTML color)
* **value:** set value (float or integer)
* **showVal:** show/hide value (true/false)
* **border:** border thickness (integer)
* **fg:** set foreground (text) color (HTML color)
* **ind:** show/hide indices (true/false)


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