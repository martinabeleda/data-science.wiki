# Control Structures
## If-Else
Similar to C syntax

```R
if (<condition>) {
  # Expression
}
else if (<condition2>) {
  # Expression 2
}
else {
  # Expression 3
}
```

## For Loop

All of the expressions below are equivalent
```R
x <- c("a", "b", "c", "d")

for (i in 1:4) {              # Vector indexing
    print(x[i])
}

for (i in seq_along(x)) {     # Create a vector using seq_along
    print(x[i])
}

for (letter in x) {           # Indexing each element  
    print(letter)
}
```
### Nested For loops
Useful for indexing into matrices

```R
x <- matrix(1:6, 2, 3)

for(i in seq_len(nrow(x))) {         # Index along the rows
    for(j in seq_len(ncol(x))) {     # Index along the columns
        print(x[i, j])               # Print each element
    }
}
```
## While Loop

```R
x <- 0

while(x < 10) {
    print(x)
    x <- x + 1
}
```
## Repeat, Next and Break
### Repeat
Initialises an infinite loop. The only way to exit the loop is by using `break`.

* Can be dangerous because we are unsure if it will stop.

* A better method is to set a hard limit on the number of loops by using a for loop then reporting whether convergence was achieved.

### Next
`next` is used to skip an iteration of a loop.

`return` is used to exit the function, returning a certain value.

# Functions

* R functions return whatever the last expression was.

* May specify a default value

* Functions may be defined within another function.

* Functions are objects of the `function` class.

## Arguments

* Function arguments may be missing or have default values.

* Arguments may be matched by position or by name.

* If an argument has no default, this **must** be supplied by the user.

* Matching procedure:
  1. Check for exact matched for named arguments
  2. Check for partial match (must be unique)
  3. Check for positional match

## Defining a function

* Must specify the names of arguments and whether or not they have default values.

* R uses lazy evaluation, so they are only evaluated as needed. If an argument is missing and is not used, there will be no error.

* The `...` argument is often used when extending existing functions without writing out all the arguments.
  * May also be used when the number of arguments cannot be known in advace. Such as the `paste` funciton which pastes together a number of strings.
  * Arguments coming after the `...` must be explicitly named.

# Scoping Rules
## Symbol Binding

* When searching for a symbol, R searches through **environments** to find a symbol. Use the `search()` function to see the search list.
  1. Search the global environment
  2. Search the namespaces of the packages in the search list
  3. The base package is always at the end of the search list

* There are separate namespaces for functions and objects.

* Scoping rules determine how a value is bound to a free variable in a function.

* R uses *lexical scoping*.

## Lexical Scoping

* A *free variable* is one that was not formally declared in the function header.

* The rules for lexical scoping in R:

   > The values of free variables are searched for in the environment in which the function was defined.

* What is an environment?
   * A collection of symbol and value pairs.
       * Each symbol has a value bound to it.
   * Each environment has a *parent* environment and may have multiple *children* environments.
   * The **Empty** environment is at the top of the hierarchy (does not have a parent).
   * The **Global** environment is the workspace.
   * A function may be associated with an environment to create a *closure*.

* How does R search for the value of a free variable?
   1. Value is searched for in the environment where the function was defined.
   2. Search continued in the parent environment.
   3. Search continues to parent environments until the global environment of the package is reached.
   4. Then the search continues down the search list.
   5. If the symbol is still missing after the empty environment, an error is thrown.

## Defining functions within functions

* The environment in which a function is defined may be the body of another function (constructor function).

```R
make.power <- function(n) {
   pow <- function(x) {
   x^n
   }
   pow                        ## Return the pow function
}
```
This function returns a function to the object.

```R
> cube <- make.power(3)     # Return a function with n = 3
> square <- make.power(2)   # Return a function with n = 2
> cube(3)
[1] 27
> square(3)
[1] 9
```

* How to see what's in a function's environment.

```R
> ls(environment(cube))
[1] "n"   "pow"
> get("n", environment(cube))
[1] 3
```

* In R, the value of an object is looked up in the environment in which the function is defined.

* All objects must be stored in memory.

* All functions contain a pointer to the environment in which it was defined. 


## Lexical Scoping Summary

* Objective functions can be built into the environment of the function
  * These can contain required parameters for the function.
  * Reduces the need for long parameter lists.

# Coding Standards

1. Use text files

2. Use indenting

3. Use a width limit

4. Limit function length

# Dates and Time

* Dates are represented by the `dates` class.
   * Stored as the number of days since 1970-01-01
   * Must be coerced from a  character string using `unclass(as.date("1970-01-01"))`

* Time is represented by `POSIXct` or `POSIXlt` classes.
   * Stored as the number of seconds since 1970-01-01
   * In `POSIXct`, times are represented as a large integer
   * `POSIXlt` is a list storing other useful information such as the day of the week, year or month.

* Useful functions 
   * `weekdays`
   * `months`
   * `quarters`

* `sys.time()` gives the current time

* `strptime(string, format string)` can be used if time is represented in different formats.

* You can perform operations on dates.
   * Objects must be in the same format

* R keeps track of time zones, daylight savings, leap years etc.

