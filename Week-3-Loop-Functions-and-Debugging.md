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

## Sapply

Will try to simplify the result of `lapply` if possible.

* If the result is a list of length 1 elements, a vector is returned.

* If the result is a list with vectors of the same length, a matrix is returned.

* Else, return a list.

## Apply

Used to evaluate a function over the margins of an array.

* Most often used to apply a function to the rows or columns of a matrix.

* Not necessarily faster than a for loop but much more concise.
    * Useful on the command line

* `apply <- function (x, MARGIN, FUN, ...)`
    * `x` is a vector with dimensions.
    * `MARGIN` is a vector indicating which margins to retain.
        * `MARGIN = 1` is for the rows (preserve the rows, collapse the columns)
        * `MARGIN = 2` is for the columns
        * For a 3d array `MARGIN = c(1,2) to preserve the rows and columns and collapse the 3rd dimension.
    * `FUN` is the function to be applied.
    * `...` is for other parameters.

* May use other functions that are more optimised than `apply`
    * `rowSums`
    * `rowMeans`
    * `colSums`
    * `colMeans`




   