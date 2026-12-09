# Fake data generator for cache micro

Fake data generator for cache micro

## Usage

``` r
fk_cache_micro_gen(pip_files, svy_sample = 20, n_obs = NULL, seed_svy = 51089)
```

## Arguments

- pip_files:

  character vector with all \`cache_file\` location from
  \`pip_cache_inventory\`.

- svy_sample:

  number of surveys to sample from \`pip_cache_inventory\`. Default is
  20.

- n_obs:

  number of observation of data.table. Default is average of
  observations of \`svy_sample\`

- seed_svy:

  Seed for sampling of surveys from \`pip_cache_inventory\`. Default is
  51089.

## Value

data.table
