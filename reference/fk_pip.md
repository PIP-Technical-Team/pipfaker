# Fake PIP data for API

This function recreates a fake (and smaller) version of the folder
needed for the PIP API either by using data from a specific path (given
by the user) or using the fixed fake data found in this package

## Usage

``` r
fk_pip(output_path = NULL, input_path = NULL, n_obs = 400)
```

## Arguments

- output_path:

  where to create new folder

- input_path:

  file address to the PIP API data. Default is..

- n_obs:

  observations for micro surveys. Default is 400.

## Value

folder
