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

## Mapply

A multivariate version of the previous functions.

* `...` contains arguments to apply over

* The function `FUN` has to take at least as many arguments as the number of lists passed. 

* Applies the arguments `...` to the function `FUN`.

* Used to allow functions to take vectorised inputs.

## Tapply

Used to apply functions to a subset of a vector.

* A vector `x`

* `INDEX` is a factor or a list of factors. Must be the same length as `x`
    * Factor variable indicates which group a certain set of numbers in a  vector is.

## Split

Takes a vector and splits it into groups determined by a factor or list of factors.

* Common to use `split` followed by `lapply`

* `drop = TRUE` removes empty levels.

* Splitting a data frame
    * May use a variable within a data frame to `split`

# Debugging Tools

## Diagnosing the problem
Indicator levels:

1. `message` does not prohibit execution of function.

2. `warning` means something unexpected happened but not necessarily fatal.

3. `error` indicates a fatal problem has occurred.

4. `condition` can be created by the user - more generic.

### Something's Wrong

* What did you actually feed into the function?

* Expected output.

* Actual output.

* Can you reproduce the problem?

## Basic Tools

* `traceback` prints out the function call stack.
    * How many function calls you are in
    * Where in the function call process did the error occur.

* `debug` flags a function for debug mode.
    * suspends execution at the first line of the function.

* `browser` related to debug. 
    * whenever this line is hit, the debugger begins.

* `trace` allows you to insert debugging code into a function without editing the function.
    * usually insert a call to the browser function.

* `recover` error handler function - stops execution where error occurred and prints the function call stack.
    * `options(error = recover)`

* Can also use `print` statements throughout the code.




   