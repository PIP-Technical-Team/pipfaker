# Micro survey data (raw)

A fake dataset with raw micro survey data as found in
\`//w1wbgencifs01/pip/PIP-Data_QA/\`

## Usage

``` r
fk_micro
```

## Format

A data frame with 20 variables:

- country_code:

  Three letter country code

- survey_year:

  Year of the survey

- surveyid_year:

  Year of the survey (already rounded)

- survey_acronym:

  Acronym of the survey (varies by country)

- hhid:

  Household ID

- pid:

  Person ID (not always available)

- welfare:

  Welfare (consumption/income)

- weight:

  Household weight (always?)

- gender:

  Person gender (not always available)

- area:

  Urban or rural area (not always available)

- welfare_type:

  Type of welfare: consumption or income

- distribution_type:

  micro

- cpi_data_level:

  National, urban or rural data level used for CPI

- ppp_data_level:

  National, urban or rural data level used for PPP

- pop_data_level:

  National, urban or rural data level used for population

- gdp_data_level:

  National, urban or rural data level used for GDP

- pce_data_level:

  National, urban or rural data level used for PCE (?)

- gd_type:

  ??

- alt_welfare:

  ??

- imputation_id:

  Imputation ID

## Source

Fake data using characteristics of random surveys (see
\`fk_micro_gen\`).
