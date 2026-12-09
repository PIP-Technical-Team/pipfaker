<div class="pip-hero"><p class="pip-kicker">pipfaker · Testing</p><h1>Generate synthetic PIP test data</h1><p class="pip-intro">Create synthetic fixtures for supported distribution and storage formats, and use them to exercise development and testing workflows.</p><div class="pip-actions"><a href="#installation">Install</a><a href="#start-here">Start here</a><a href="reference/index.html">Function reference</a></div></div>

<div class="pip-status">

**In progress.** Integration with the current PIP ecosystem is incomplete. Use the bundled examples in a separate R library for experimentation. For normal PIP setup, exclude pipfaker in [MetaPIP’s setup guide](https://pip-technical-team.github.io/metapip/articles/getting-started.html).

</div>

The bundled synthetic datasets illustrate raw and cached microdata formats and let you try simple analyses in isolation. The release-folder generator is experimental.

## Installation

For standalone experiments, start an isolated R 4.4.3 session. This is the dependency combination used by the documentation build. The archived dependencies build from source and require a compiler toolchain.

```r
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

Use the bundled microdata for an offline example. The weighted mean uses the synthetic welfare values and their observation weights.

```r
survey <- pipfaker::fk_micro
weighted.mean(survey$welfare, survey$weight, na.rm = TRUE)
```

## Guides and reference

<div class="pip-directory">
<div class="pip-card"><h3><a href="reference/index.html">Synthetic datasets</a></h3><p>Find the bundled raw and cache datasets.</p></div>
<div class="pip-card"><h3><a href="articles/pipfaker.html">Fixture walkthrough</a></h3><p>Read the guide to testing with generated data.</p></div>
<div class="pip-card"><h3><a href="reference/fk_pip.html">Release-folder fixtures</a></h3><p>Check the additional package, network and output-directory requirements.</p></div>
</div>

## Bundled fixtures

| Distribution | Raw survey | Cached survey |
|---|---|---|
| Microdata | `fk_micro` | `fk_cache_micro` |
| Grouped | — | `fk_cache_group` |
| Binned | — | `fk_cache_bin` |
| Imputed | — | `fk_cache_imputed` |

## Where it fits

pipfaker is intended to supply synthetic test inputs across the pipeline. Integration with the current PIP ecosystem is in progress.

<nav class="pip-map" aria-label="PIP ecosystem map">
<p class="pip-map-flow"><strong>From inputs to indicators</strong> · Prepare data → Estimate indicators → Serve results</p>
<div class="pip-stages">
<section><h3>Prepare</h3><ul><li><a href="https://pip-technical-team.github.io/pipaux/">pipaux</a></li><li><a href="https://pip-technical-team.github.io/pipdata/">pipdata</a></li><li><a href="https://pip-technical-team.github.io/pipload/">pipload</a></li></ul></section>
<section><h3>Estimate</h3><ul><li><a href="https://pip-technical-team.github.io/wbpip/">wbpip</a></li><li><a href="https://pip-technical-team.github.io/pipster/">pipster</a></li></ul></section>
<section><h3>Serve</h3><ul><li><a href="https://pip-technical-team.github.io/pipapi/">pipapi</a></li></ul></section>
<section><h3>Set up and coordinate</h3><ul><li><a href="https://pip-technical-team.github.io/metapip/">metapip</a></li><li><a href="https://pip-technical-team.github.io/pipfun/">pipfun</a></li><li><a href="https://pip-technical-team.github.io/pipsystem/">pipsystem</a></li></ul></section>
<section><h3>Test separately</h3><ul><li><a href="https://pip-technical-team.github.io/pipfaker/" aria-current="page">pipfaker (in progress)</a></li></ul></section>
</div>
</nav>
