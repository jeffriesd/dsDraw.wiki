# Overview
dsDraw provides a language specification and console environment for basic scripting. The language is dynamically typed and uses C-like expressions and control flow. Currently the only primitives are numbers, boolean literals (`true/false`), and string literals (any sequence of characters besides " or \n in double quotes). There is also a pseudo-primitive list type (arrays in dsDraw are canvas objects, whereas lists are  not). Dictionary types will be added soon.

# Variables
Variables (note: canvas object labels are variable names) are matched using the following 
regex:   
`[a-zA-Z][a-zA-Z0-9]*` , meaning they must start with a letter and can be followed by 0 or more letters or numbers.

# Arithmetic and Boolean Expressions
The language supports C-like expressions using familiar operators (ranked from lowest precedence to highest)  
## Arithmetic
* Addition (+)  
* Subtraction (-)  
* Multiplication (*)   
* Division (float or int) (/) 
* Exponentiation (right associative) (^)   
* Unary negation (-)  
## Boolean  
* Logical or (||)  
* Logical and (&&)  
* Logical not (!)  
## Comparison  
* Equivalence (==)  
* Non-equivalence (!=)  
* Less than, etc. (<, >, <=, >=)  

Arithmetic expressions are a subset of boolean expressions in this language, so expressions like `(3 + 5*^(9-1)) || true` are valid.

# Lists
Lists are the non-canvas version of arrays; they cannot be drawn on the screen. They can hold heterogeneous elements. They can be accessed by index. The syntax is as follows:
```
list = [5, 6, 7, 8]    // list constructor
list[0]                // prints '5'
list[0] = 9            // list now = [9, 6, 7, 8]
list = [1, 2] * 3      // lists can be expanded using * (returns [1, 2, 1, 2, 1, 2] )
list = [1, 2] + [3, 4] // lists can be concatenated using + (returns [1, 2, 3, 4])
```

# Accessors
Elements of lists can be accessed using the following syntax:
```
l = [4, 5, 6, 7, 8]
l[0]             // returns 4
l[l.length - 1]  // returns 8
l[3:]            // returns [7, 8]
l[:2]            // returns [4, 5]
l[:]             // returns [4, 5, 6 7, 8]
l[1:][3]         // returns 8 (result of [5, 6, 7, 8][3])
```
Iterable data structures such as arrays and BSTs can also be accessed using this syntax:
```
myArray[3]     // returns single child object
myArray[:3]    // returns list of child objects with indices [0, 1, 2]
myArray[:]     // returns list of all children
myBST[5:21]    // returns list of children with values between 5 (inclusive) and 21 (exclusive)
myBST[5:21][0] // return first child in the range
```

# Properties 
Canvas objects have properties that can be accessed with a "." operator. For instance,
```
myArray.cs     // returns cell size of array
myArray[0].bg  // returns background color of array cell 0
```
Lists also have a single property: 'length'
```
lst = [1, 2, 3, 4]
lst.length     // returns 4
```

# Functions and methods
Expressions can also consist of function calls, e.g. `delete(myArray)`, or method calls, e.g. 
`myArray.sort()`. Function calls and method calls take 0 or more expressions as arguments.  

Expression operands can be any of the following: numbers, callables (function/method), string literals, variables, lists, accessor expressions, properties, or parenthesized expressions.

# Statements
Statements are simply expressions or assignments, where an assignment has one of the following forms:
```
myVar = expr
myVar.property = expr      
myObj[0].property = expr     
myList[0] = listValue        
```

# Control flow
The control flow of the language should also be very familiar to most programmers. For loops
use C-like syntax:
```
for ([statement [, statement]*] ; [condition] ; [statement [, statement]*] ) {
    [statement ;]*
}
```
In words, for loops consist of 0 or more comma-separated initializing statements, 0 (default is true) or 1 terminating condition, and 0 or more comma-separated increment statements. The body of the loop consists of 0 or more statements separated by semicolon.  

While loops also use C-like syntax:
```
while (condition) {
    [statement ;]*
}
```
In words, while loops consist of a single condition and 0 or more semicolon-separated statements.

There is a maximum number of steps a loop can execute (currently 1 million) to limit the resources consumed by infinite loops.