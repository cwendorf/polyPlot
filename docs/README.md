# [`polyPlot`](https://github.com/cwendorf/polyPlot/)

## A Tool for Visualizing Distributional Statistics

[![Minimal R Version](https://img.shields.io/badge/R%3E%3D-3.6.2-blue?style=for-the-badge)](https://cran.r-project.org/)
[![GitHub Release](https://img.shields.io/github/v/release/cwendorf/polyPlot?style=for-the-badge)](https://github.com/cwendorf/polyPlot/releases/latest)
[![Project Status](https://img.shields.io/badge/Status-Active-green?style=for-the-badge)](https://www.repostatus.org/#active)

### Overview

`polyPlot` is a small R package that offers a modified version of Seier and Bonett's (2011) polyplot, a visualization tool for various distributional summary statistics.

![A polyPlot plus a Histogram](./articles/figures/CoverImage.png)

Further explanation of the math behind the PolyPlot is available in Seier and Bonett (2011).

### Installation

This package is not currently available on CRAN. It can be installed directly from GitHub:

``` r
if (!requireNamespace("remotes", quietly = TRUE)) install.packages("remotes")
remotes::install_github("cwendorf/polyPlot")
library(polyPlot)
```

If you prefer not to install the package, you can load the current functions directly:

```r
source("https://raw.githubusercontent.com/cwendorf/polyPlot/main/source-polyPlot.R")
```

### Usage

This package includes the following documentation:

- [Reference](./reference/README.md): Documentation for the package functions.
- [Articles](./articles/README.md): Guided examples and applications of polyPlot.

### Citation

Wendorf, C.A. (2022). *polyPlot: A tool for visualizing distributional statistics* [R Package]. [https://github.com/cwendorf/polyPlot](https://github.com/cwendorf/polyPlot)

### References

Seier, E., & Bonett, D. G. (2011). A polyplot for visualizing location, spread, skewness, and kurtosis. _The American Statistician, 65_(4), 258–261. http://www.jstor.org/stable/23339553
