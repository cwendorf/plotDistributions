# [`plotDistributions`](https://github.com/cwendorf/plotDistributions/)

## Logistic Distribution Examples

- [Probability Density Function](#probability-density-function)
- [Cumulative Distribution Function](#cumulative-distribution-function)

------------------------------------------------------------------------

### Probability Density Function

Get Probability Density Function plots that specify no limits, numeric
limits, and probability limits, respectively.

``` r
logis.pdf(params = c(location = 0, scale = 1))
```

![Probability Density Function](figures/logisPDF-1.png)<!-- -->

``` r
logis.pdf(params = c(location = 0, scale = 1), limits = c(-1, 1))
```

![Probability Density Function](figures/logisPDF-2.png)<!-- -->

``` r
logis.pdf(params = c(location = 0, scale = 1), probs = c(.2, .8))
```

![Probability Density Function](figures/logisPDF-3.png)<!-- -->

### Cumulative Distribution Function

Get Cumulative Distribution Function plots that specify no limits,
numeric limits, and probability limits, respectively.

``` r
logis.cdf(params = c(location = 0, scale = 1))
```

![Cumulative Distribution Function](figures/logisCDF-1.png)<!-- -->

``` r
logis.cdf(params = c(location = 0, scale = 1), limits = c(-1, 1))
```

![Cumulative Distribution Function](figures/logisCDF-2.png)<!-- -->

``` r
logis.cdf(params = c(location = 0, scale = 1), probs = c(.2, .8))
```

![Cumulative Distribution Function](figures/logisCDF-3.png)<!-- -->
