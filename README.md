
<!-- README.md is generated from README.Rmd. Please edit that file -->

# pipfaker <img src="man/figures/logo.svg" align="right" width="104" alt="" />

<!-- badges: start -->
<!-- badges: end -->

The goal of this package is to provide users who would like to use (or
generate) *fake* [PIP](https://pip.worldbank.org/) data in several
formats (raw or cache) and distribution types (micro, group, bin or
imputed).

**In progress.** Integration with the current PIP ecosystem is incomplete. Use the bundled examples in a separate R library for experimentation. For normal PIP setup, exclude pipfaker in [MetaPIP’s setup guide](https://pip-technical-team.github.io/metapip/articles/getting-started.html).

## Installation

See the [isolated installation instructions](https://pip-technical-team.github.io/pipfaker/#installation).

## Example

This is a basic example which shows you how to use a fake PIP data set:

``` r
library(pipfaker)
## basic example code

micro_cache_pip <- fk_cache_micro

mean_welf <- mean(micro_cache_pip$welfare_ppp, w = micro_cache_pip$weight)
mean_welf
#> [1] 167.9859
```

## For `pipapi`

This package can be used to create fake data to test `pipapi`. There are
two approaches:

### Using `fk_pip_ref()` (recommended)

`fk_pip_ref()` takes a reference PIP folder and creates a synthetic copy  
that mirrors its structure. It synthesises `survey_data` and  
`lineup_data` files using quantile-remapping (preserving weighted means  
per area/reporting level), copies `_GROUP`/`_BIN` files directly, and  
copies `_aux`, `estimations`, (except subfolder `_vintage`), and root files verbatim (except `cache.duckdb`).  
The `pct` argument controls the fraction of rows to generate (e.g. `0.1` for 10%). 

#### Sequential (default) mode:

``` r
# Synthesise from a reference folder at 10% sample size
fk_pip_ref(
  input_path  = "E:/PIP/pipapi_data/20240627_2017_01_02_PROD",
  output_path = "path/to/output",
  pct         = 0.1
)

# Full-size synthetic copy (default pct = 1)
fk_pip_ref(
  input_path  = "E:/PIP/pipapi_data/20240627_2017_01_02_PROD",
  output_path = "path/to/output"
)
```

#### Parallel mode:

For large reference folders, use parallel processing to speed up
synthesis of `survey_data` and `lineup_data` files. This requires the
`future.apply` package and a configured plan.

``` r
library(future)

# Set a parallel plan (e.g., multisession with 4 workers)
plan(multisession, workers = 4)

# Synthesise with parallel = TRUE
fk_pip_ref(
  input_path  = "E:/PIP/pipapi_data/20240627_2017_01_02_PROD",
  output_path = "path/to/output",
  pct         = 0.1,
  parallel    = TRUE
)

# Reset to sequential plan
plan(sequential)
```

### Using `fk_pip()` (legacy)

`fk_pip()` can generate fake data either from a reference folder or
using the bundled fake datasets included in this package. If
`input_path` is not provided, `fk_pip()` uses the pre-built fake data.

``` r
## Using input_path
# fk_pip(output_path = ".", input_path = "E:/PIP/pipapi_data/20240627_2017_01_02_PROD")

## Without input_path (using bundled fake data)
# fk_pip(output_path = ".")
```
