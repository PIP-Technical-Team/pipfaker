# pipfaker: generate fake PIP data

## Background

Use the bundled synthetic surveys to test code against raw and cached
PIP data. The examples below calculate weighted means and show how to
create a small release folder for integration tests.

``` r

library(pipfaker)
```

### Raw data

The fake data set called `fk_micro` was generated using 20 random
surveys from `pip_inventory` (see
[`fk_micro_gen()`](https://pip-technical-team.github.io/pipfaker/reference/fk_micro_gen.md)).
This is an example of how it can be used:

``` r

micro_raw_pip <- fk_micro

mean_welf <- weighted.mean(micro_raw_pip$welfare, w = micro_raw_pip$weight)
mean_welf
#> [1] 249.2809
```

### Cache data

The fake data set called `fk_cache_micro` was generated using 20 random
surveys from `pip_inventory` (see
[`fk_cache_micro_gen()`](https://pip-technical-team.github.io/pipfaker/reference/fk_cache_micro_gen.md)).
This is an example of how it can be used:

``` r

micro_cache_pip <- fk_cache_micro

mean_welf <- weighted.mean(micro_cache_pip$welfare_ppp, w = micro_cache_pip$weight)
mean_welf
#> [1] 167.9859
```

This can be replicated for group, bin and imputed data with:
`fk_cache_group`, `fk_cache_bin`, and `fk_cache_imputed`.

### PIP folders

This package also includes a function to recreates a fake (and smaller)
version of the PIP release folder that includes PIP `estimations`,
`_aux` and `survey_data`. It can be recreated either by using data from
a specific release folder path (input_path) or using the fixed fake data
incorporated in the package.

The full release-folder recipe requires network access and the package
versions documented by
[`fk_pip()`](https://pip-technical-team.github.io/pipfaker/reference/fk_pip.md).
Choose an existing output directory for the generated release.

``` r

output <- tempfile("pip-fixtures-")
dir.create(output)
fk_pip(output_path = output)
```
