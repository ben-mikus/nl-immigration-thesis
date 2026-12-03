# Data

The dataset ingested into this directory via the `make data` command supports the capstone project **Forecasting Intra-EU Migration to the Netherlands**. The study compares forecasts of monthly immigration at horizons of one, three, and six months and examines whether economic indicators improve forecasting performance.

## Source

The derived dataset, `panel_data.csv`, combines public aggregate statistics from Statistics Netherlands (CBS) and Eurostat. The dataset is built using the  separate [nl-immigration-data](https://github.com/ben-mikus/nl-immigration-data) repository. For source tables, API filters, and output period, see [`config.py`](https://github.com/ben-mikus/nl-immigration-data/blob/main/config.py); for the countries and indicators currently selected, see [`settings.py`](https://github.com/ben-mikus/nl-immigration-data/blob/main/settings.py).

| Source | Dataset and Configuration |
| --- | --- |
| CBS Immigration | Tables [85484NED](https://opendata.cbs.nl/#/CBS/nl/dataset/85484NED/table) and [83518NED](https://opendata.cbs.nl/#/CBS/nl/dataset/83518NED/table), measure `M000167`, monthly periods, and sex code `T001038`. Table 85484NED uses `Herkomstland` and `Geboorteland=T001638`; table 83518NED uses `Migratieachtergrond` and `Generatie=T001040`. |
| CBS Business Cycle | Historical monthly observations from the [CBS Conjunctuurklok dashboard](https://www.cbs.nl/nl-nl/visualisaties/dashboard-economie/conjunctuurklok). |
| Eurostat Minimum Wages | `earn_mw_cur`; purchasing-power standards. |
| Eurostat Wages and Salaries | `lc_lci_r2_q`; seasonally and calendar-adjusted index, 2020 = 100. |
| Eurostat Unemployment | `une_rt_m`; seasonally adjusted, total age and sex categories, percentage of active population. |
| Eurostat GDP Growth | `namq_10_gdp`; seasonally and calendar-adjusted real GDP growth relative to the preceding quarter. |

## Dataset Coverage and Structure

The current exported file contains **1,152 rows** and **20 columns**, covering **January 2010** through **December 2025**. Each row represents one month for one of six origin-country labels: Bulgaria, Germany, Italy, Poland, Romania, or Spain (192 months per country). These countries were selected based on having the highest cumulative immigration counts to the Netherlands among EU countries during 2021–2025. 

The supplied file has no missing values or duplicate `Period`–`Country` combinations. The dataset builder includes 8 engineered features which capture changes in economic conditions and differences between origin countries and the Netherlands. These features are calculated independently for each country before restricting the dataset to the final observation period, allowing earlier historical observations to contribute to the calculations.

| Column | Description | Source Frequency |
| --- | --- | --- |
| `Period` | Observation month, encoded as `YYYYMM`, e.g. `201001`. | Monthly |
| `Country` | `Bulgaria`, `Germany`, `Italy`, `Poland`, `Romania`, or `Spain`  | N/A |
| `Immigration` | CBS monthly immigration count; the forecasting target. | Monthly |
| `NL-CONJCLK` | Dutch CBS Conjunctuurklok business-cycle indicator. | Monthly |
| `Country-MINWAGE`, `NL-MINWAGE` | National minimum wages expressed in purchasing-power standards. | Semiannual |
| `Country-WAGESAL`, `NL-WAGESAL` | Seasonally and calendar-adjusted labour cost index for wages and salaries. | Quarterly |
| `Country-UNEMP`, `NL-UNEMP` | Seasonally adjusted unemployment rate as a percentage of the active population. | Monthly |
| `Country-GDP`, `NL-GDP` | Real GDP percentage change relative to the preceding quarter. | Quarterly |
| `UNEMP-GAP` | Origin unemployment rate − Dutch unemployment rate | Monthly |
| `UNEMP-CHANGE` | Change in origin unemployment rate over 12 months | Monthly |
| `NL-UNEMP-CHANGE` | Change in Dutch unemployment rate over 12 months | Monthly |
| `WAGESAL-GROWTH` | Percentage growth in origin wages and salaries index over 12 months | Quarterly |
| `NL-WAGESAL-GROWTH` | Percentage growth in Dutch wages and salaries index over 12 months | Quarterly |
| `WAGESAL-GAP` | Dutch wages and salaries growth − origin wages and salaries growth | Quarterly |
| `MINWAGE-RATIO` | Dutch minimum wage ÷ origin minimum wage | Semiannual |
| `GDP-GROWTH-GAP` | Dutch real GDP growth − origin real GDP growth | Quarterly |

## Preprocessing and Missing Values

The forecasting pipeline retrieves the assembled dataset through `src/data.py`, standardizes the monthly period format, and filters observations and economic indicators according to [`src/config.py`](../src/config.py).

In cases where an indicator is missing, the dataset retains the missing values. This is only the case for `Country-MINWAGE` and `MINWAGE-RATIO` in the Italy panel, as Italy does not establish a statutory minimum wage. Missing values which are created as a result of the publication delay shifts, are imputated using historical medians calculated exclusively from the initial fitting period preceding validation.

## Economic Predictors and Publication Delays

Of the 17 available economic indicators, seven are retained as candidate predictors in the final capstone configuration. To approximate the availability of economic information at each forecast origin, these indicators are shifted forward according to their respective source frequencies.

| Retained Economic Predictor | Publication Delay |
| --- | --- |
| `NL-CONJCLK` | 2 months |
| `UNEMP-GAP` | 2 months |
| `UNEMP-CHANGE` | 2 months |
| `NL-UNEMP-CHANGE` | 2 months |
| `WAGESAL-GAP` | 5 months |
| `GDP-GROWTH-GAP` | 5 months |
| `MINWAGE-RATIO` | 8 months |

These indicators form the candidate feature set for the AR-X and Random Forest models. Predictors are selected independently for each country and model through forward feature selection. Immigration observations are additionally subject to an assumed one-month publication delay during model fitting and forecasting.


## Dataset Splitting

The processed dataset is split chronologically by `src/split.py`, independently for each country.

| Subset | Period | Months per Country |
| --- | --- | ---: |
| Training | January 2010 – December 2020 | 132 |
| Testing | January 2021 – December 2025 | 60 |

The final 24 months of the training dataset are reserved for validation during feature selection.

## Licence

The underlying data retain their source reuse terms:

- CBS: its [copyright policy](https://www.cbs.nl/nl-nl/over-ons/website/copyright) applies CC BY 4.0 unless otherwise stated. Credit CBS and identify adaptations; attribution must not imply CBS endorsement.
- Eurostat: its [copyright and reuse policy](https://ec.europa.eu/eurostat/help/copyright-notice) permits reuse of statistical data provided the source is acknowledged, subject to applicable exceptions.

Suggested attribution: **Source: CBS and Eurostat; selection, alignment, and feature engineering by Benjamin Mikus.** This combined panel is an adapted dataset. Neither source provider is responsible for the transformations or conclusions of this project. These data reuse terms are separate from any licence covering repository code.

## How to get it

After properly cloning and configuring this repository, run `make data` to retrieve and preprocess the assembled dataset and `make split` to generate the chronological training and testing datasets.

| File | Description |
| --- | --- |
| `data/raw/data.csv` | Untransformed source dataset retrieved from GitHub. |
| `data/processed/data.csv` | Standardized, filtered, and publication-adjusted dataset. |
| `data/processed/train.csv` | Training dataset. |
| `data/processed/test.csv` | Testing dataset. |

The source dataset is retrieved from the `main` branch of `nl-immigration-data`, which contains the finalized dataset used in this capstone.

## Known Limitations

- **Country definition:** The immigration data use CBS's `Herkomstland` and older `Migratieachtergrond` classifications. Country labels should not automatically be interpreted as nationality or country of previous residence. Differences between these classifications may affect comparability over time.
- **Limited scope:** The dataset covers six EU countries across 192 months. Results cannot automatically be generalized to other countries or migration flows. The aggregate target does not distinguish migration motives.
- **Mixed frequencies:** Quarterly and semiannual economic values aligned to monthly observations do not constitute independent monthly measurements.
- **Missing economic observations:** Economic indicators are not uniformly available across countries. Historical imputation cannot recover information that was not originally reported.
- **Publication timing:** Publication delays are conservative approximations based on source frequencies rather than historical release calendars.
- **Historical revisions:** CBS and Eurostat may revise earlier observations. The dataset does not represent historical real-time data vintages.
- **Metadata retention:** The exported dataset does not retain source status flags, release dates, retrieval timestamps, or table-of-origin fields.