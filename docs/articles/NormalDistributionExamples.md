# [`plotDistributions`](https://github.com/cwendorf/plotDistributions/)

## Normal Distribution Examples

- [Probability Density Function](#probability-density-function)
- [Cumulative Distribution Function](#cumulative-distribution-function)

------------------------------------------------------------------------

### Probability Density Function

Get Probability Density Function plots that specify no limits, numeric
limits, and probability limits, respectively.

``` r
norm.pdf()
```

![Probability Density Function](figures/normPDF-1.png)<!-- -->

``` r
norm.pdf(limits=c(1,Inf))
```

![Probability Density Function](figures/normPDF-2.png)<!-- -->

``` r
norm.pdf(probs=c(.025,.975))
```

![Probability Density Function](figures/normPDF-3.png)<!-- -->

### Cumulative Distribution Function

Get Cumulative Distribution Function plots that specify no limits,
numeric limits, and probability limits, respectively.

``` r
norm.cdf()
```

![Cumulative Distribution Function](figures/normCDF-1.png)<!-- -->

``` r
norm.cdf(limits=c(1,Inf))
```

![Cumulative Distribution Function](figures/normCDF-2.png)<!-- -->

``` r
norm.cdf(probs=c(.025,.975))
```

![Cumulative Distribution Function](figures/normCDF-3.png)<!-- -->
