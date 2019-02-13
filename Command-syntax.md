# Overview
dsDraw provides a language specification and console environment for basic scripting. The language is dynamically typed and uses C-like expressions and control flow. Currently the only primitives are numbers, boolean literals (`true/false`), and string literals (any sequence of characters besides " or \n in double quotes), but list types and dictionary types will be added soon.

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

# Accessors
Elements of iterable data structures can be accessed using the following syntax:
```
myArray[3]     // returns single child element
myArray[1:3]   // returns literal array of child elements with keys 1 to 2
myArray[:3]    // returns literal array with keys from the starting element to 2
myArray[:]     // returns literal array of all children
```
Literal arrays can be indexed in the same fashion.

# Functions and methods
Expressions can also consist of function calls, e.g. `delete(myArray)`, or method calls, e.g. 
`myArray.sort()`. Function calls and method calls take 0 or more expressions as arguments.  
Function/method calls can not currently be chained.

At the bottom level, expression operands are either numbers, callables (function/method), 
string literals, variables, or parenthesized expressions.

# Statements
Statements are simply expressions or assignments where an assignment looks like:  
`varName = expr`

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