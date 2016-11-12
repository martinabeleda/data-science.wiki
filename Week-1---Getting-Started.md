# Overview and History of R

* Designed for users to enter into an interactive environment with the ability to slide into programming.

## Features

* Syntax and semantics similar to S

* Annual releases

* Very active community
   * Package development
   * R-help
   * Stack Overflow

## R design

* Base R (CRAN)

* Packages
   * Developed by users
   * Must meet CRAN documentation and testing standards

## R resources

Available from [CRAN](http://cran.r-projecct.org)

Getting help: [How to ask questions the smart way](http://www.catb.org/~esr/faqs/smart-questions.html)

# R Console Input and Evaluation

## Input

We type expressions into the console. `<-` is the assignment operator.

```R
> x <- 1     # Assign 1 to x
> print(x)   # Explicit printing
[1] 1        # x is the first element of the vector
> x          # Auto-printing
[1] 1
> msg <- "hello"     # Create a character vector (string)
```

Creating vectors

```R
> x <- 1:20      # Colon operator creates integer sequences
> x
[1] 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15
[16] 16 17 18 19 20                      
```

# Data Types
## Objects
There are 5 classes of objects:

1. Character

2. Numeric

3. Integer

4. Complex

5. Logical

### Vectors
* A vector is an object that can contain objects of the same class.

* A list is a 'vector' containing objects of different classes.

* Use `vector(mode, length = x)` to create an empty vector of length `x`. Where `mode` is a class of object e.g. "logical".

### Attributes
Each object has attributes

* Name

* Dimensions/Length

* Class

* Other metadata

Attributes can be accessed using the `attributes(object)`.

## Vectors and Lists
### Vectors
Vectors of objects can be created using the concatenate function `c()`.

Examples of usage:

```R
> x <- c(0.5, 0.6)      # numeric
> y <- c(TRUE, FALSE)   # logical
> z <- c("a", "b", "c") # character
```

Using the `vector()` function:

```R
> x <- vector("numeric", length = 10)
> x
  [1] 0 0 0 0 0 0 0 0 0 0 
```

When different classes of objects are mixed using the `c()` function, R will create a vector of the same type, choosing the class of the lowest common denominator.

The coersion rule is: `logical` > `integer` > `numeric` > `complex` > `character`. 

You can implicitly coerce using the `as.'class'()` function. 

### Lists

Lists are a special type of vector containing objects of different classes. 

```R
> x <- list(1, "a", TRUE, 1 + 4i)
```










