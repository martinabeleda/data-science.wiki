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

# Cleaning Data Example
## Subsetting

```R
## sales2 is available in your workspace

# Define a vector of column indices: keep
keep <- 5:(ncol(sales2)-15)

# Subset sales2 using keep: sales3
sales3 <- sales2[,keep]
```
## Separating Columns

```R
## sales3 is pre-loaded in your workspace

# Load tidyr
library(tidyr)

# Split event_date_time: sales4
sales4 <- separate(sales3, event_date_time,
                   c("event_dt", "event_time"), sep = " ")

# Split sales_ord_create_dttm: sales5
sales5 <- separate(sales4, sales_ord_create_dttm,
                   c("ord_create_dt", "ord_create_time"), sep = " ")
```

## Identifying Dates

* `stringr` package
    * `str_detect(vector, string)` - returns a subset of the elements in the vector that contain the string.

* `lubridate` package
    * `ymd()` - coerces date strings into `Date` objects. 

```R
## sales5 is pre-loaded

# Load stringr
library(stringr)

# Find columns of sales5 containing "dt": date_cols
date_cols <- str_detect(names(sales5), "dt")

# Load lubridate
library(lubridate)

# Coerce date columns into Date objects
sales5[, date_cols] <- lapply(sales5[,date_cols], ymd)
```
## Finding Missing Values

```R
## stringr is loaded

# Find date columns (don't change)
date_cols <- str_detect(names(sales5), "dt")

# Create logical vectors indicating missing values (don't change)
missing <- lapply(sales5[, date_cols], is.na)

# Create a numerical vector that counts missing values: num_missing
num_missing <- sapply(missing, sum)

# Print num_missing
num_missing
```
## Combining Columns

```R
## tidyr is loaded

# Combine the venue_city and venue_state columns
sales6 <- unite(sales5, venue_city_state, venue_city, venue_state, sep = ", ")

# View the head of sales6
head(sales6, n = 6)
```

