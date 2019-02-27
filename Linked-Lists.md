Linked lists are created using the __linked__ keyword. Linked lists consist of nodes with values and arcs between them. Linked list nodes also have indices which are assigned when new nodes are inserted.

## Constructor
### linked(initializer, style)
### linked(initializer)
### linked()
Linked lists can be constructed with an initializer, which is either the string "random" or a list
of numeric values. These constructors all result in a linear list (no bifurcations or loops), but the user can add any arcs they want. Default linked list size is 4.
It can also be constructed with a style dict object with property names as keys and the desired settings as values.

## Linked List Accessor
Linked lists support single element and range access like arrays, except that the linked lists indices aren't positional. The indices are assigned when nodes are created and act only as unique identifiers.
```
ll[0]     // return LinkedListNode with index 0
ll[3:5]   // return list of nodes with indices [3, 5)
ll[:]     // return list of all nodes
```

## Configuration
Properties for linked lists:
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