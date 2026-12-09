# Load random surveys

Load random surveys

## Usage

``` r
load_svys(pip_files, seed_svy, svy_sample)
```

## Arguments

- pip_files:

  character vector with all \`cache_file\` location from
  \`pip_cache_inventory\`.

- seed_svy:

  Seed for sampling of surveys from \`pip_cache_inventory\`. Default is
  51089.

- svy_sample:

  number of surveys to sample from \`pip_cache_inventory\`. Default is
  20.

## Value

data.table
