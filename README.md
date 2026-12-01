# Predicting Crime Rates Using Socioeconomic and Demographic Factors

CS3072 Data Science Using Python, Fall 2026. Instructor: Dr. Zain Balfagih.

**Team:** Muhamed Shakir, Firas Saadeddin, Thamer Karsh, Hassan Almasoudi

## Research question
Can regional crime rates be predicted using socioeconomic and demographic factors?

## Data
- **Unit of observation:** one NUTS 2 region in one year (2014-2023).
- **Size:** 1,400 region-years, 217 regions, 22 countries.
- **Task:** regression.

**Sources (all free, none from Kaggle):**
- Eurostat `crim_gen_reg` (police-recorded offences by NUTS 3 region; we use NUTS 2 rows)
- Eurostat `demo_r_d3dens` (population density)
- Eurostat `nama_10r_3gdp` (GDP)
- Eurostat `edat_lfse_04` (education)
- Eurostat `lfst_r_lfe2emprt` (employment rate)
- Eurostat `lfst_r_lfu3rt` (unemployment rate)
- Eurostat `demo_r_pjangrp3` (population by age group)
- World Bank World Development Indicators, `SI.POV.GINI` (Gini index, country level)

## Codebook (`data/crime_nuts2.csv`)

| Variable | Type | Description |
|---|---|---|
| `region` | categorical (ID) | NUTS 2 region code (e.g. AT11) |
| `country` | categorical | Two-letter Eurostat country code (first two letters of `region`) |
| `year` | discrete | Calendar year, 2014-2023 |
| `crime_rate` | continuous (**outcome**) | Selected recorded crime per 100,000 inhabitants: sum of intentional homicide, assault, robbery, burglary, and theft. Excludes other offence types (e.g. fraud, drug offences). |
| `density` | continuous | Population density, persons per km² |
| `gdp_pps` | continuous | GDP per inhabitant, purchasing power standard (PPS, EU27 2020) |
| `tertiary_pct` | continuous | % of population aged 25-64 with tertiary education (ISCED 5-8), both sexes |
| `employment_rate` | continuous | Employment rate, ages 20-64, both sexes (%) |
| `unemployment_rate` | continuous | Unemployment rate, ages 15-74, both sexes, all education levels (%) |
| `pop_size` | discrete | Total population of the region |
| `pct_age_15_29` | continuous | % of population aged 15-29 (ages 15-19, 20-24, 25-29 combined) |
| `gini` | continuous | Gini index of income inequality. **Country level**: every region in a country shares the same value in a given year. Source: World Bank. |

## Repository contents
- `01_build_dataset.ipynb`: builds `data/crime_nuts2.csv` from the raw files
- `02_explore_data.ipynb`: exploratory data analysis
- `data/crime_nuts2.csv`: the cleaned dataset

## Reproducing the results
The raw downloads are too large for GitHub, so they are **not** included. To rebuild the dataset:
1. Download the Eurostat tables above (CSV 2.0, full dataset) and the World Bank Gini file.
2. Put them in `data/raw/`, keeping their original file names.
3. Run `01_build_dataset.ipynb`.

Notebooks 02 onward only need `data/crime_nuts2.csv`.

## Known data issues
- Police-recorded crime is defined and recorded differently across countries, so cross-country differences partly reflect recording practices.
- Turkey's recorded crime rates drop by roughly a factor of 10 from 2021 onward, which looks like a change in recording rather than a real change. Handling of this is documented in the notebooks.
- Gini is only available at country level.
