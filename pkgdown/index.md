<div class="pip-hero"><p class="pip-kicker">pipfaker · Testing</p><h1>Generate synthetic PIP test data</h1><p class="pip-intro">Create synthetic fixtures for supported distribution and storage formats, and use them to exercise development and testing workflows.</p><div class="pip-actions"><a href="#start-here">Start here</a><a href="reference/index.html">Function reference</a></div></div>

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

## Installation

For a coordinated installation, use the [MetaPIP setup guide](https://pip-technical-team.github.io/metapip/articles/getting-started.html).
