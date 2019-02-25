# Binary Search Trees
Binary search trees (BSTs) are created using the __bst__ keyword. BSTs maintain the search
tree property, meaning the values in a left subtree are always less than or equal to the root,
and the values in a right subtree are always strictly greater than the root. Currently BSTs only
support numeric values.

## Constructor
### bst(initializer, style)
### bst(initializer)
### bst()
BSTs can be constructed with an initializer, which is either the string "random", "complete" or a list
of integer values. Elements from the initializer are inserted in the order in which they appear.
BSTs can also be constructed with a style dict object with property names as keys and the desired settings as values.

## Configuration
Settings for BSTs:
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

## BST Accessor
BSTs support single element and range access just like arrays. BST nodes are selected by
value (as opposed to index) so `myBST[3:15]` selects nodes with values between 3 (inclusive) and 15 (exclusive).

## BST Methods

### insert(Number value)
Insert a new node into the BST with provided value
```
myBST.insert(3)
```

### remove(Number value)
Remove a node from the BST or produce error if value is not present.
```
myBST.remove(3)
```

### find(Number value)
Returns BSTNode object

### inorder()
Returns a list of BSTNodes in sorted order

### preorder()
Returns a list of BSTNodes in preorder

### postorder()
Returns a list of BSTNodes in postorder

## BSTNode Methods
### pred()
Returns predecessor (BSTNode or null)

### succ()
Returns successor (BSTNode or null)

### value()
###### Note: BSTNode 'value' is method and not property because it is not directly modifiable
Returns value of BSTNode 