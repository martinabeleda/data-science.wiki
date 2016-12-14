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



