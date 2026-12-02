# [`plotDistributions`](https://github.com/cwendorf/plotDistributions/)

## Hypergeometric Distribution Examples

- [Probability Density Function](#probability-density-function)
- [Cumulative Distribution Function](#cumulative-distribution-function)

------------------------------------------------------------------------

### Probability Density Function

Get Probability Density Function plots that specify no limits, numeric
limits, and probability limits, respectively.

``` r
hyper.pdf(params = c(m = 20, n = 30, k = 10))
```

![Probability Density Function](figures/hyperPDF-1.png)<!-- -->

``` r
hyper.pdf(params = c(m = 20, n = 30, k = 10), limits = c(2, 6))
```

![Probability Density Function](figures/hyperPDF-2.png)<!-- -->

``` r
hyper.pdf(params = c(m = 20, n = 30, k = 10), probs = c(.2, .8))
```

![Probability Density Function](figures/hyperPDF-3.png)<!-- -->

### Cumulative Distribution Function

Get Cumulative Distribution Function plots that specify no limits,
numeric limits, and probability limits, respectively.

``` r
hyper.cdf(params = c(m = 20, n = 30, k = 10))
```

![Cumulative Distribution Function](figures/hyperCDF-1.png)<!-- -->

``` r
hyper.cdf(params = c(m = 20, n = 30, k = 10), limits = c(2, 6))
```

![Cumulative Distribution Function](figures/hyperCDF-2.png)<!-- -->

``` r
hyper.cdf(params = c(m = 20, n = 30, k = 10), probs = c(.2, .8))
```

![Cumulative Distribution Function](figures/hyperCDF-3.png)<!-- -->
