# Loop Functions

## Lapply

* Apply a function to every element of a list. 

* Always returns a list regardless of the class of the input. 

* Preserves the names of the elements

* Three arguments:
    * A list `x`.
    * A function `FUN`
    * `...` passes other arguments to the function. 

* If `x` is not a list, it will be coerced to a list. 

* Makes use of *anonymous* functions.
    * A function that is not defined by a symbol.
    * Can use these functions in the `FUN` argument. 
    * Used if a function does not exist to do what you want to do.




