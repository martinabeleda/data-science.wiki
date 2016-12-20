# Exploring raw data

* `class(object)` - view the class of the object. Usually it is a data frame.

* `dim(object)` - view the dimensions (rows then columns).

* `names(object)` - look at the column names.

* `str(object)` - view the structure of the object.
    * `obs.` = rows.
    * `variables` = columns.

* `dplyr` package
    * `library(dplyr)`
    * `glimpse(object)` previews as much of the information as will fit. 

* `summary(object)` - provides a statistical summary of each column of the object.

* `head()` and `tail().

* `print()` - entire dataset.

* `hist()` - create a histogram.

* `plot()` - create a scatterplot.

# Subsetting

```R
## sales2 is available in your workspace

# Define a vector of column indices: keep
keep <- 5:(ncol(sales2)-15)

# Subset sales2 using keep: sales3
sales3 <- sales2[,keep]
```

