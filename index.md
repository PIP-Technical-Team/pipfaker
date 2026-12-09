# Generate synthetic PIP test data

pipfaker · Testing

Create synthetic fixtures for supported distribution and storage
formats, and use them to exercise development and testing workflows.

[Start here](#start-here)[Function
reference](https://pip-technical-team.github.io/pipfaker/reference/index.md)

## Start here

Use the bundled microdata for an offline example. The weighted mean uses
the synthetic welfare values and their observation weights.

``` r

survey <- pipfaker::fk_micro
weighted.mean(survey$welfare, survey$weight, na.rm = TRUE)
```

## Guides and reference

### [Synthetic datasets](https://pip-technical-team.github.io/pipfaker/reference/index.md)

Find the bundled raw and cache datasets.

### [Fixture walkthrough](https://pip-technical-team.github.io/pipfaker/articles/pipfaker.md)

Read the guide to testing with generated data.

### [Release-folder fixtures](https://pip-technical-team.github.io/pipfaker/reference/fk_pip.md)

Check the additional package, network and output-directory requirements.

## Bundled fixtures

| Distribution | Raw survey | Cached survey      |
|--------------|------------|--------------------|
| Microdata    | `fk_micro` | `fk_cache_micro`   |
| Grouped      | —          | `fk_cache_group`   |
| Binned       | —          | `fk_cache_bin`     |
| Imputed      | —          | `fk_cache_imputed` |

## Installation

For a coordinated installation, use the [MetaPIP setup
guide](https://pip-technical-team.github.io/metapip/articles/getting-started.html).
