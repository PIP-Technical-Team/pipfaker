# Generate synthetic PIP test data

pipfaker · Testing

Create synthetic fixtures for supported distribution and storage
formats, and use them to exercise development and testing workflows.

[Install](#installation)[Start here](#start-here)[Function
reference](https://pip-technical-team.github.io/pipfaker/reference/index.md)

**In progress.** Integration with the current PIP ecosystem is
incomplete. Use the bundled examples in a separate R library for
experimentation. For normal PIP setup, exclude pipfaker in [MetaPIP’s
setup
guide](https://pip-technical-team.github.io/metapip/articles/getting-started.html).

The bundled synthetic datasets illustrate raw and cached microdata
formats and let you try simple analyses in isolation. The release-folder
generator is experimental.

## Installation

For standalone experiments, start an isolated R 4.4.3 session. This is
the dependency combination used by the documentation build. The archived
dependencies build from source and require a compiler toolchain.

``` r

if (!requireNamespace("pak", quietly = TRUE)) install.packages("pak")
pak::pak(c(
  "PIP-Technical-Team/pipfaker@main",
  "PIP-Technical-Team/pipfun@PROD",
  "PIP-Technical-Team/pipload@PROD",
  "PIP-Technical-Team/wbpip@PROD",
  "randrescastaneda/stamp",
  "qs=url::https://cran.r-project.org/src/contrib/Archive/qs/qs_0.27.3.tar.gz",
  "stringfish=url::https://cran.r-project.org/src/contrib/Archive/stringfish/stringfish_0.16.0.tar.gz"
), dependencies = NA)
library(pipfaker)
```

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

## Where it fits

pipfaker is intended to supply synthetic test inputs across the
pipeline. Integration with the current PIP ecosystem is in progress.

**From inputs to indicators** · Prepare data → Estimate indicators →
Serve results

### Prepare

- [pipaux](https://pip-technical-team.github.io/pipaux/)
- [pipdata](https://pip-technical-team.github.io/pipdata/)
- [pipload](https://pip-technical-team.github.io/pipload/)

### Estimate

- [wbpip](https://pip-technical-team.github.io/wbpip/)
- [pipster](https://pip-technical-team.github.io/pipster/)

### Serve

- [pipapi](https://pip-technical-team.github.io/pipapi/)

### Set up and coordinate

- [metapip](https://pip-technical-team.github.io/metapip/)
- [pipfun](https://pip-technical-team.github.io/pipfun/)
- [pipsystem](https://pip-technical-team.github.io/pipsystem/)

### Test separately

- [pipfaker (in
  progress)](https://pip-technical-team.github.io/pipfaker/)
