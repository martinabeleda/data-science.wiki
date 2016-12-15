# The str function

`str` - compactly display the internal structure of an R object.

* Used for displaying large lists.

* Gives more information than `summary()`.

# Simulation
## Generating Random Numbers

Functions for probability distributions:

* `rnorm` - generate random normal variables given a mean or variance.

* `dnorm` - evaluate the Normal probability density at a point.

* `pnorm` - evaluate the cumulative distribution function for a Normal distribution

* `rpois` - generate a random Poisson distribution.

Each distribution has 4 functions:

* `d` for density

* `r` for random

* `p` for cumulative

* `q` for quantile function

All functions require the mean and the standard deviation.

Setting the random number seed `set.seed` ensures reproducibility. **Always set the random number seed when simulating!**

# Profiling

Used to determine how much time is spent in different parts of a program.

* The first focus should be to write code that works and is understandable rather than for optimisation.

## Using system.time()

* Returns the amount of time required to evaluate an expression.

* User time: time charged to the CPU.

* Elapsed time: amount of time you experienced. 

* CPU may spend a lot of time waiting around for the elapsed time to be greater than user time.
    * E.g. waiting for data from a webpage.

* Elapsed time may be smaller than user time if CPU is using parallel processing.
    * Parallel processing libraries.
    * Multi-threading libraries.

Using `system.time()` assumes that you know which piece of code is troublesome. 

## Using Rprof()

* The `Rprof()` function starts the profiler in R.

* `summaryRprof()` provides a more readable output from the profiler.

* Keeps track of the function call stack.
     * Prints this out.
     * Sampling interval of 0.02 seconds so not useful if your program runs very quickly.

* There ate 2 normalising methods.

### By Total

Divides the time spent in each function by the total run time.

* Top level function has 100% time spent.
     * However, the top level function generally calls helper functions. 

* We want to know how much time is spent in the lower level functions where all the work is done.

### By self

Does the same but first subtracts out time spent in functions above it in the call stack.

* Gives a more accurate picture of where time is being spent.

