# Fake data generator for cache imputed

Fake data generator for cache imputed

## Usage

``` r
fk_cache_imputed_gen(pip_files, n_obs = NULL, n_sim = 50, seed_svy = 51089)
```

## Arguments

- pip_files:

  character vector with all \`cache_file\` location from
  \`pip_cache_inventory\`. Needs to be larger than 5 characters.

- n_obs:

  number of observation per imputation.

- n_sim:

  number of imputations. Default is 50.

- seed_svy:

  Seed for sampling of surveys from \`cache_inventory\`

## Value

data.table
