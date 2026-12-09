# Fake data generator for cache bin data

Fake data generator for cache bin data

## Usage

``` r
fk_cache_bin_gen(pip_files, svy_sample = 20, n_bins = 400, seed_svy = 51089)
```

## Arguments

- pip_files:

  character vector with all \`cache_file\` location from
  \`pip_cache_inventory\`.

- svy_sample:

  number of surveys to sample from \`cache_inventory\`. Default is 20.

- n_bins:

  number of bins of data.table. Default is 400.

- seed_svy:

  Seed for sampling of surveys from \`cache_inventory\`. Default is
  51089.

## Value

data.table
