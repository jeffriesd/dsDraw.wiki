# Overview
dsDraw provides a language specification and console environment for basic scripting. The language is dynamically typed and uses C-like expressions and control flow. The types in the language are split into two classes: canvas objects such as flowcharts and data structures, and language (non-canvas) objects such as lists, dictionaries, and functions. 

Currently the only primitives are numbers, boolean literals (`true/false`), and string literals (any sequence of characters besides " or \n in double quotes). 

There is also a list type denoted with square brackets (`array` in dsDraw is a canvas object, whereas list is  not. also not to be confused with the linked list canvas object denoted by `linked`) 

`xs = [1, 2, 3]`

and a dictionary type denoted by curly braces. Dictionaries only support string (quotes may be omitted) and numeric keys. 

`d = { "a" : 5, b : 6, 7 : 8 }`

Users can also define their own functions using the `define` keyword

```
define f(x) { 
  return x * x + 1;
}
```

# Variables
Variable names must start with a letter and can be followed by 0 or more letters, numbers, or underscores.
Variables can be assigned any value, including references to canvas objects, user-defined functions, etc.

# Canvas Object Labels
Canvas object labels are like normal variables but they are global in scope and exist in a different namespace. This is motivated by the fact that they all share a single canvas, so they can't be split into different namespace at different levels of a call stack like normal variables. They are unique and are automatically generated starting with the first letter of the object's type. To avoid duplicate names, increasing integers are appended to the name until a unique one is found. For example:     

```
bst()         // assigned label 'b'
bst()         // assigned label 'b1'
mybst = bst() // despite being assigned to a variable 'mybst', the bst's label is 'b2' 
```

## Get canvas object by label 
To access a canvas object by its label, the `$` operator is used. 

```
array()      // assigned label 'a'
$a.sort()
```
If no such canvas object exists, `null` is returned.

Note the exact label must be used; a string variable with the label as its value will not work:

```
str = "a"
array()
$str.sort()     // this will cause a runtime exception because there is no object with label 'str'
```

## Set canvas object label
A canvas object's label can be changed using the `$` operator with the following syntax:
```
$("myArray", array())    // sets array object's label to "myArray"
``` 

Any expressions that evaluate to strings and canvas objects can be substituted. 
For example:
```
a_1 = array()
s = "myArray"
$(s, a_1)       // sets array object's label to "myArray"
``` 

A more convenient syntax is also allowed:

```
$a = array()   // sets array's label to 'a'
```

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

Arithmetic expressions are a subset of boolean expressions in this language, so expressions like `(3 + 5*^(9-1)) || true` are valid. Logical operators are interpreted using their JavaScript counterparts. 

# Lists
Lists are the non-canvas version of arrays; they cannot be drawn on the screen. They can hold heterogeneous elements. They can be accessed by 0-based index. The syntax is as follows:
```
list = [5, 6, 7, 8]    // list constructor
list[0]                // prints '5'
list[0] = 9            // list now = [9, 6, 7, 8]
list = [1, 2] * 3      // lists can be expanded using * (returns [1, 2, 1, 2, 1, 2] )
list = [1, 2] + [3, 4] // lists can be concatenated using + (returns [1, 2, 3, 4])
```

Elements of lists can be accessed using the following syntax:
```
l = [4, 5, 6, 7, 8]
l[0]               // returns 4
l[l.length() - 1]  // returns 8
l[3:]              // returns [7, 8]
l[:2]              // returns [4, 5]
l[:]               // returns [4, 5, 6 7, 8]
l[1:][3]           // returns 8 (result of [5, 6, 7, 8][3])
```

Lists also support the following methods: `l.pop()`, `l.push(x)`, and `l.empty()`:  

`pop()` - remove one element from the end of the list and return it   
`push(x)` - add `x` onto the end of the list  
`empty()` - return whether the length == 0.   

# Dictionary
Dictionaries are key, value mappings, and the keys are restricted to strings and numbers.  
Dictionary objects are used to specify the style of canvas objects, as well as the paths
for animations for the `interpolate` command. 

```
d = { "a" : 5, b : 6, 7 : 8 }
```

Dictionaries also support get and set with square bracket syntax:

```
d["a"]        // prints 5
d["c"] = 9    // prints '{ "a" : 5, b : 6, 7 : 8, "c": 9 }'
```

Dictionaries currently support three methods: `d.keys()`, `d.values()`, and `d.delete(k)`.

`keys()` - returns a list of the current keys  
`values()` - returns a list of the current values (in the same order as the corresponding keys)  
`delete(k)` - delete entry with key `k` if exists else throw runtime exception.  
 

## Data structures: unique index
Canvas object data structures with child components (e.g. array(), bst(), etc.)
use the same square bracket syntax for accessing the children. Every 
child component has a unique index which can be shown by toggling the
`showIndices` (alias `ind`) property. 



```
myArray[3]     // returns single child object
myArray[:3]    // returns list of child objects with indices [0, 1, 2]
myArray[:]     // returns list of all children
myBST[5:21]    // returns list of children with indices between 5 (inclusive) and 21 (exclusive)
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

# Function definition
Users can define their own functions using the `define` keyword. Functions can call other functions (including themselves), and a separate namespace is used for level of nested call. The language is dynamically scoped with respect to nested function calls, so if a variable is undefined in the current context, the interpreter will look in the calling environment. Function names are unique and cannot be reassigned except by first undoing the function definition command (with `ctrl-Z` or by rewinding). Functions are also first class so they can be passed to or returned from other functions. 


Example: fibonacci function
```
define f(x) {
  if (x < 0) { return "invalid input"; }
  if (x < 2) { return x; }
  return f(x-1) + f(x-2);
}

f(5)      // prints 5
f(8)      // prints 21
f(-1)     // prints 'invalid input' 
```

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
For loops consist of 0 or more comma-separated initializing statements, 0 (default is true) or 1 terminating condition, and 0 or more comma-separated increment statements. The body of the loop consists of 0 or more statements separated by semicolon.  

While loops also use C-like syntax:
```
while (condition) {
    [statement ;]*
}
```
While loops consist of a single condition and 0 or more semicolon-separated statements.

There is a maximum number of steps a loop can execute (currently 1 million) to limit the resources consumed by infinite loops.