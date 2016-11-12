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

### Matrices

Creating a matrix of dimensions 2 x 3 using the `matrix()` function.

```R
> m <- matrix(nrow = 2, ncol = 3)
```

A matrix has the dimension attribute which is a vector length 2 `[nrow, ncol]`. Matrices are constructed column-wise.

A matrix can be created by assigning dimensions to a vector

```R
> m <- 1:10
> m
[1] 1 2 3 4 5 6 7 8 9 10
> dim(m) <- c(2, 5)
> m
 [,1] [,2] [,3] [,4] [,5]
 [1,] 1 3 5 7 9
 [2,] 2 4 6 8 10
```

May also be constructed by binding columns and rows:

```R
> x <- 1:3
> y <- 10:12
> cbind(x, y)
 x y
[1,] 1 10
[2,] 2 11
[3,] 3 12
> rbind(x, y)
 [,1] [,2] [,3]
x 1 2 3
y 10 11 12
```

### Factors

Factors are used to represent categorical data. They can be unordered or ordered. Factors are similar to enums in C where each label is assigned an integer where the factor is the vector of integers.

```R
> x <- factor(c("yes", "yes", "no", "yes", "no"))
> x
[1] yes yes no yes no
Levels: no yes
> table(x)            # Gives a frequency table for each level
x
no yes
2 3
> unclass(x)
[1] 2 2 1 2 1         # Convert x into an integer vector
attr(,"levels")
[1] "no" "yes"
```

By default, levels are determined using alphabetical order.

The order of the levels can be specified using the `levels()` function

```R
> x <- factor(c("yes", "yes", "no", "yes", "no"),
 levels = c("yes", "no"))
> x
[1] yes yes no yes no
Levels: yes no
```

## Missing Values

* `is.na()` tests if a variable is `NA`.

* `is.nan()` tests if a variable is `NaN`.

## Data Frames

Used to store tabular data.

* A special type of list where each element has the same length.

* Each element represents a column and each element is the number of rows.

* Can store different classes of objects in each column.

* Created by calling `read.table()` or `read.csv()` functions.

* Also have an attribute called `row.names`.

```R
> x <- data.frame(foo = 1:4, bar = c(T, T, F, F))
> x
  foo bar
1  1 TRUE
2  2 TRUE
3  3 FALSE
4  4 FALSE
> nrow(x)
[1] 4
> ncol(x)
[1] 2
```

## Names

The `names()` function is a method of giving names to objects, increasing code readibility. Names may be given to vectors, lists and even matrices (using `dimnames()`).


# Reading and Writing Data

## Reading Data

Functions for reading data in R:

* Tabular data: `read.table()` and `read.csv()` reads data into data frames.

* Text file lines: `readLines()`.

* R Source files: `source()` and `dget()`.

* Saved workspaces: `load()`.

* Binary objects: `unserialize()`.

## Writing data

These pair with the functions above:

* `write.table()`.

* `writeLines()`.

* `dump()`.

* `dput()`.

* `save()`.

* `serialize()`.

## Read Table Optimisations

* Set `comment.char = ""` if there are no comments in the file.

* Use `colClasses` argument to specify column class. This makes the read table operation much faster. A quick way of figuring out the classes of each column:

```R
initial <- read.table("datatable.txt", nrows = 100)
classes <- sapply(initial, class)
tabAll <- read.table("datatable.txt", colClasses = classes)
```

* Set `nrows` to save memory. See Unix `wc` to calculate the number of lines in a file.

## Textual Formats

* `dump()` and `dput()` useful because resulting format is editable.

* Preserves the metadata such as the class of each column.

* Works better with version control.

* Tends to take up lots of space.

## Using dput
`dput` can be used to deparse an object then read back using `source`.

```R
> y <- data.frame(a = 1, b = "a")
> dput(y)
structure(list(a = 1,
               b = structure(1L, .Label = "a",
                             class = "factor")),
               .Names = c("a", "b"), row.names = c(NA, -1L),
               class = "data.frame")
> dput(y, file = "y.R")
> new.y <- dget("y.R")
> new.y
  a b
1 1 a
```
## Using dump

`dump` can be used to deparse multiple objects then read back using `source`.

```R
> x <- "foo"
> y <- data.frame(a = 1, b = "a")
> dump(c("x", "y"), file = "data.R")
> rm(x, y)
> source("data.R")
> y
  a b
1 1 a
> x
[1] "foo"
```

# Interfaces to the outside world

* `file` opens a file.

```R
> str(file)
function (description = "", open = "", blocking = TRUE,
          encoding = getOption("encoding"))

# description = name of the file
# open = "r", "w", "a"
```


* `gzfile` opens a connection to a file compressed with gzip.

```r
> con <- gzfile("words.gz")
> x <- readLines(con, 10)     # Read the first 10 lines
```

* `bzfile` opens a connection to a file compressed with bzip2.

* `url` opens a connection to a webpage.

```R
## This might take time
con <- url("http://www.jhsph.edu", "r")
x <- readLines(con)
> head(x)
[1] "<!DOCTYPE HTML PUBLIC \"-//W3C//DTD HTML 4.0 Transitional//EN\">"
[2] ""
[3] "<html>"
[4] "<head>"
[5] "\t<meta http-equiv=\"Content-Type\" content=\"text/html;charset=utf-8
```

# Subsetting
## Operators
Used to extract subsets of R objects.

* `[` returns an object of the same class as the original. Can be used to extract more than one element.

* `[[` is used to extract elements of a list or data frame. Only used to extract a single element.

* `$` is used to extract elements of a list or data frame by name.

## Indexing
### Numerical Index

```R
> x <- c("a", "b", "c", "c", "d", "a")
> x[1]                   # Numerical indexing
[1] "a"                  # Returns a vector with the first element
> x[1:4]                 # Indexing a vector of elements
[1] "a" "b" "c" "c"      # Returns a vector of the first 4 elements
```

### Logical Indexing

```R
> x[x > "a"]             # Logical indexing
[1] "b" "c" "c" "d"      # Returns elements that are TRUE
> u <- x > "a"           # Create a logical vector
> u                      # Shows the result of the logical statement
[1] FALSE  TRUE  TRUE  TRUE  TRUE FALSE       
> x[u]                   # Another form of logical indexing
[1] "b" "c" "c" "d"
```
## Subsetting a list

```R
> x <- list (foo = 1:4, bar =0.6)
> x[1]         # Returns a list  
$foo           # The first element is called foo
[1] 1 2 3 4    # foo is a vector 1:4
> x[[1]]       
[1] 1 2 3 4    # Returns a sequence 1:4 (not a list)
> x$bar        
[1] 0.6        # Gives the element associated with bar
> x[["bar"]]   # same as x$bar
[1] 0.6
> x["bar"]     # Returns a list with the element bar
$bar
[1] 0.6
```
You may extract multiple elements of a list using `[`

```R
> x <- list (foo = 1:4, bar =0.6, baz = "hello")
> x[c(1,3)]             # Cannot use [[ or $
$foo
[1] 1 2 3 4

$baz
[1] "hello"

> x[c("foo", "baz")]
$foo
[1] 1 2 3 4

$baz
[1] "hello"
```

Sometimes the name of the element is the result of a computation. For computed indices, the `[[` operator can be used. The `$` operator can only be used with literal names.

```R
> x <- list (foo = 1:4, bar =0.6, baz = "hello")
> name <- "foo"    # Name is a computed indice
> x[[name]]        # Pass the computed index for 'foo'
[1] 1 2 3 4
> x$name           # Doesn't work with $
NULL
> x$foo            # Foo is the literal name for the element  
[1] 1 2 3 4
```
## Matrices

Matrices are indexed using the standard (row, col) notation.

```R
> x <- matrix(1:6, 2, 3)
> x
     [,1] [,2] [,3]
[1,]    1    3    5
[2,]    2    4    6
> x[1,2]
[1] 3
> x[2,1]
[1] 2
```
Indexes can also be missing which signifies the whole column/row:

```R
> x[,1]
[1] 1 2
> x[2, ]
[1] 2 4 6
```
By default, subsetting returns a vector of length 1 instead of a 1x1 matrix.

```R
> x[1,2]
[1] 3
> x[1,2, drop = FALSE]
     [,1]
[1,]    3
```
## Partial Matching

Works with `$` by default. Doesnt work with `[` and `[[` since they look for exact matches. You may specify to look for inexact names using the `exact = FALSE` argument.

## Removing Missing Values

```R
> x <- c(1, 2, NA, 4, NA, 5)
> x
[1]  1  2 NA  4 NA  5
> bad <- is.na(x)                        # Create a vector for NAs                            
> bad
[1] FALSE FALSE  TRUE FALSE  TRUE FALSE
> x[!bad]                                # Logical subsetting
[1] 1 2 4 5
```  
What if there are multiple objects or vectors? `complete.cases()` returns the elements that are non-missing for both objects.

```R
> x <- c(1, 2, NA, 4, NA, 5)
> y <- c("a", "b", NA, "d", NA, "f")
> good <- complete.cases(x, y)
> good
[1]  TRUE  TRUE FALSE  TRUE FALSE  TRUE
> x[good]
[1] 1 2 4 5
> y[good]
[1] "a" "b" "d" "f"
```
`complete.cases()` also works for lists and data frames.

# Vectorised Operations
By default, operations are element-wise.

```R
> x <- matrix(1:4, 2, 2); y <- matrix(rep(10, 4), 2, 2)
> x*y            # Element-wise multiplication
     [,1] [,2]
[1,]   10   30
[2,]   20   40
> x/y            # Element-wise division
     [,1] [,2]
[1,]  0.1  0.3
[2,]  0.2  0.4
> x %*% y        # True matrix multiplication
     [,1] [,2]
[1,]   40   40
[2,]   60   60
```
