# Imputed survey data (cache)

A fake dataset with raw imputed survey data as found in cache from
\`//w1wbgencifs01/pip/pip_ingestion_pipeline/\`

## Usage

``` r
fk_cache_imputed
```

## Format

A data frame with 34 variables:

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

- pop_fact:

  ??

- imputation_id:

  Imputation ID

- survey_id:

  Survey ID

- vermast:

  ??

- veralt:

  ??

- collection:

  ??

- module:

  ??

- tool:

  ??

- source:

  Source of the data: \`GPWG\`

- reporting_level:

  Reporting level of the survey

- ppp:

  Purchase Power Parity

- cpi:

  Consumper Price Index

- welfare_lcu:

  Welfare in Local Currency Units (Same as welfare)

- welfare_ppp:

  Welfare in PPP

- cache_id:

  ID for specific survey in cache

## Source

Fake data using characteristics of random surveys (see
\`fk_cache_imputed_gen\`).
