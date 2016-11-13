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
