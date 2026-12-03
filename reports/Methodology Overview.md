# Methodology Overview
Forecasting Intra-EU Migration to the Netherlands <br>
Benjamin Mikus

## 1. Introduction

This Methodology Overview describes the research design for forecasting monthly intra-EU migration to the Netherlands. It explains the data preparation, statistical and machine learning models, and evaluation procedures through which the research questions will be investigated.

The [project README](../README.md) provides a general outline of the pipeline as well as instructions for running the pipeline. The project builds on findings from the [literature review](Literature%20Review.md). Details on the dataset can be found in the [dataset README](../data/README.md), and the separate repository used to build the dataset used for this project can be found [here](https://github.com/ben-mikus/nl-immigration-data). The individual modules can be found in `src/` and orchestrated through the corresponding commands in the `Makefile`.

### Research Question and Strategy

The main research question is:

**To what extent can statistical and machine learning models accurately forecast monthly immigration from selected EU countries into the Netherlands at one-, three-, and six-month horizons?**

Three subquestions guide the research:

- **RQ1:** How does forecasting accuracy vary between statistical and machine learning models across countries and forecasting horizons?
- **RQ2:** How does immigration forecasting accuracy vary across favorable and unfavorable Dutch business-cycle conditions?
- **RQ3:** To what extent do economic indicators provide additional predictive value when forecasting monthly immigration, and how does their predictive contribution vary across countries and forecasting models?

### Pipeline Overview

Figure 1 shows the five main stages of the forecasting pipeline, which can be executed together using `make all`.

```mermaid
flowchart TD
    START(["make all"]) --> CLEAN["Makefile: clear-all<br/>Clear previous data, models, logs and results"]
    CLEAN --> SOURCE[("nl-immigration-data<br/>panel_data.csv")]

    subgraph PREP["1 · DATA PREPARATION"]
        DATA["src.data<br/>Filter countries and features<br/>Apply economic publication lags"]
        PROCESSED[("data/processed/data.csv")]
        SPLIT["src.split<br/>Chronological country-level split"]
        TRAINCSV[("train.csv")]
        TESTCSV[("test.csv")]
        DATA --> PROCESSED --> SPLIT
        SPLIT --> TRAINCSV
        SPLIT --> TESTCSV
    end

    SOURCE --> DATA

    subgraph FIT["2 · MODEL TRAINING — src.train"]
        TRAIN["For each configured country"]
        BASE["Baseline<br/>Autoregressive model"]
        SELECT["src.features<br/>Forward selection using<br/>training-only validation"]
        ARX["AR-X Fourier<br/>Scale selected economics<br/>Fit regression"]
        RF["Random Forest<br/>Generate lag and Fourier features<br/>Fit regressor"]
        ART[("models/*.pkl<br/>Models, scalers, selections")]
        TRAIN --> BASE
        TRAIN --> SELECT
        SELECT --> ARX
        SELECT --> RF
        BASE --> ART
        ARX --> ART
        RF --> ART
    end

    TRAINCSV --> TRAIN

    subgraph EVAL["3 · FORECASTING — src.predict"]
        PRED["Load country models<br/>and training/test panels"]
        LOOP["Walk-forward origins<br/>for each test month"]
        FC["Forecast horizons<br/>1, 3 and 6 months"]
        UPDATE["Append newly available<br/>immigration observations<br/>without refitting"]
        FORECASTS[("results/forecasts.csv")]
        PRED --> LOOP --> FC
        FC --> UPDATE
        UPDATE -->|"Next origin"| LOOP
        FC -->|"Collect valid forecasts"| FORECASTS
    end

    ART --> PRED
    TRAINCSV --> PRED
    TESTCSV --> PRED

    subgraph OUTPUT["4 · RESULTS — src.results"]
        RESULTS["Calculate forecast errors<br/>and produce visualizations"]
        METRICS[("results/metrics.csv<br/>MAE, WAPE, counts")]
        PLOTS[("Forecast comparison PNGs<br/>Country-level and summary")]
        RESULTS --> METRICS
        RESULTS --> PLOTS
    end

    FORECASTS --> RESULTS
    TRAINCSV --> RESULTS
    TESTCSV --> RESULTS
    ART -->|"Selected feature names"| RESULTS

    CONFIG["src.config<br/>Countries, features, lags,<br/>horizons, model settings"] -.-> DATA
    CONFIG -.-> SPLIT
    CONFIG -.-> TRAIN
    CONFIG -.-> PRED
    CONFIG -.-> RESULTS
```

*Figure 1. Overview of the forecasting pipeline.*

`data.py`, `split.py`, `train.py`, `predict.py`, and `results.py` together form the runnable pipeline, performing stages A through E, respectively. When the modules are run together, the pipeline begins by downloading the dataset and chronoligically splitting the data into train and test splits, reserving the final 60 months per country for testing.

Three models are trained independently for each country: AutoREG from `sktime`, an AR-X model with Fourier seasonality built using `statsmodels`, and Random Forest from `sklearn`. Economic predictors are selected independently for the latter two models through `features.py`. Trained models, selected predictors, and applicable transformation parameters are saved as `.pkl` artifacts, which are subsequently used to generate one-, three-, and six-month-ahead forecasts through fixed-model walk-forward evaluation.

Finally, predictions are evaluated using Mean Absolute Error (MAE) and Weighted Absolute Percentage Error (WAPE) and visualized alongside the observed immigration counts.

## 2. Dataset Description and Access

### Dataset Characteristics

The project uses a monthly panel dataset combining immigration statistics from Statistics Netherlands (CBS), economic indicators from Eurostat, and the Dutch Conjunctuurklok business-cycle indicator from CBS.

The dataset covers **Bulgaria, Germany, Italy, Poland, Romania, and Spain** from January 2010 through December 2025. These countries were selected based on having the highest cumulative immigration counts to the Netherlands among EU countries during 2021–2025 (CBS, dataset 85469ENG).

The assembled dataset contains **1,152 observations and 10 columns**, with 192 monthly observations per country.

| Column | Description | Source Frequency |
| --- | --- | --- |
| `Period` | Observation month, encoded as `YYYYMM`, e.g. `201001`. | Monthly |
| `Country` | `Bulgaria`, `Germany`, `Italy`, `Poland`, `Romania`, or `Spain`  | N/A |
| `Immigration` | CBS monthly immigration count; the forecasting target. | Monthly |
| `NL-CONJCLK` | Dutch CBS Conjunctuurklok business-cycle indicator. | Monthly |
| `UNEMP-GAP` | Origin unemployment rate − Dutch unemployment rate | Monthly |
| `UNEMP-CHANGE` | Change in origin unemployment rate over 12 months | Monthly |
| `NL-UNEMP-CHANGE` | Change in Dutch unemployment rate over 12 months | Monthly |
| `WAGESAL-GAP` | Dutch wages and salaries growth − origin wages and salaries growth | Quarterly |
| `MINWAGE-RATIO` | Dutch minimum wage ÷ origin minimum wage | Semiannual |
| `GDP-GROWTH-GAP` | Dutch real GDP growth − origin real GDP growth | Quarterly |

The selected economic indicators were selected based on the findings of the literature review, particularly the relevance of wage differentials, labor market conditions, and broader macroeconomic conditions to migration. A complete inventory of the dataset and its engineered features is provided in the [dataset README](../data/README.md).

### Data Sources and Reproducibility

The dataset was assembled using a separate [data-building repository](https://github.com/ben-mikus/nl-immigration-data), which documents the source tables, API filters, and data preparation procedures.

The underlying data comes from three sources:

- **Immigration:** CBS tables [85484NED](https://opendata.cbs.nl/#/CBS/nl/dataset/85484NED/table) and [83518NED](https://opendata.cbs.nl/#/CBS/nl/dataset/83518NED/table), using monthly immigration counts for the six selected country categories.
- **Economic indicators:** Eurostat statistics on unemployment, wages and salaries, minimum wages, and real GDP growth.
- **Business cycle:** Historical monthly observations from the [CBS Conjunctuurklok dashboard](https://www.cbs.nl/nl-nl/visualisaties/dashboard-economie/conjunctuurklok).

The data-building process combines these sources into `panel_data.csv`, using the observation month and country as identifiers. The source configurations are documented in the data-building repository's [`config.py`](https://github.com/ben-mikus/nl-immigration-data/blob/main/config.py), while [`settings.py`](https://github.com/ben-mikus/nl-immigration-data/blob/main/settings.py) identifies the selected countries and indicators.

The forecasting repository downloads the assembled dataset using `make data`. The module additionally handles preprocessing, standardizing the monthly dates and adjusts the economic indicator for publication delays. Further details are available in the [dataset README](../data/README.md).

### Representativeness and Ethical Considerations

The dataset covers six selected EU countries and is not representative of immigration from the EU as a whole. Additionally, differences in CBS origin classifications and the absence of migration motives limit how the results can be interpreted. Country labels should not automatically be interpreted as nationality or country of previous residence.

The dataset does not distinguish between protected demographic categories, such as sex or ethnicity, so subgroup-level fairness cannot be evaluated. Instead, descriptive statistics and forecasting performance are reported separately for each country.

The use of publicly available, aggregated data limits direct privacy concerns. However, country-specific forecasts may still introduce risks of misinterpretation or stereotyping. These risks will be addressed through neutral reporting and clear communication of the study's limitations. Further discussion of data quality and representativeness is provided in the [dataset README](../data/README.md), while the [ELSA Report](../reports/ELSA%20Report.md) examines the broader ethical, legal, and societal implications.

## 3. Dataset Cleaning, Preprocessing, Transformation, and Splitting

### Data Cleaning and Transformation

The dataset is prepared using [`data.py`](../src/data.py), which downloads the assembled panel, saves an unmodified copy, and standardizes the `Period` column into a monthly date format. Observations are then sorted chronologically by country and filtered according to the countries and economic predictors specified in [`config.py`](../src/config.py).

To account for publication delays, economic indicators are shifted forward by two months within each country. This prevents the models from using economic information that would not yet have been published at the forecast date. These delays represent conservative approximations of information availability rather than exact publication dates.

| Economic Predictor | Shift to Account for Publication Delay |
| --- | --- |
| `NL-CONJCLK` | 2 months |
| `UNEMP-GAP` | 2 months |
| `UNEMP-CHANGE` | 2 months |
| `NL-UNEMP-CHANGE` | 2 months |
| `WAGESAL-GAP` | 5 months |
| `GDP-GROWTH-GAP` | 5 months |
| `MINWAGE-RATIO` | 8 months |

Observations missing essential fields (`Period`, `Country`, or `Immigration`) are removed, while missing economic observations are retained. The supplied dataset contains complete immigration observations, allowing all 1,152 observations to be retained following preprocessing.

Missing economic values are subsequently imputed during feature selection, training, and forecasting using historical medians calculated exclusively from the initial training period preceding validation. No outlier removal is performed.

### Chronological Data Splitting

The processed dataset is divided using [`split.py`](../src/split.py). Rather than randomly splitting observations, the module reserves the final 60 months for testing within each country, leaving all earlier observations for training.

| Dataset | Period | Observations |
| --- | --- | ---: |
| Training | January 2010–December 2020 | 792 (132 per country) |
| Testing | January 2021–December 2025 | 360 (60 per country) |

For economic feature selection, the final 24 months of the training dataset are reserved for chronological validation.

| Training Subset | Period | Observations per Country |
| --- | --- | ---: |
| Initial fitting period | January 2010–December 2018 | 108 |
| Validation period | January 2019–December 2020 | 24 |

Following feature selection, the validation observations are incorporated into final model training, subject to the immigration publication cutoff. The chronological approach preserves the temporal structure of the data and prevents test observations from entering feature selection or final model fitting.

### Transformations and Leakage Prevention

Model-specific transformations are applied within the training pipeline. The AR-X model standardizes its selected economic predictors using parameters estimated exclusively from the respective model-fitting period. Random Forest instead uses unscaled economic predictors alongside lagged immigration observations and seasonal Fourier features.

To reflect reporting delays, immigration observations are assumed to become available one month after their reference period. Consequently, the final month of immigration observations preceding each initial forecast origin is excluded from the model-fitting history.

During forecasting, only immigration observations available under this assumption and publication-adjusted economic inputs are used. Future economic inputs are held at their most recently available, publication-adjusted values following imputation.

These procedures reduce the risk of data leakage. However, publication delays are approximated, and historical revisions to the source statistics remain a limitation because the dataset does not contain real-time publication vintages.

## 4. Implemented Machine Learning Models

### Model Selection and Implementation

The project compares three forecasting models, each fitted separately for Bulgaria, Poland, and Romania. Their implementations are available in [`src/models/`](../src/models/).

| Model | Description | Purpose |
| --- | --- | --- |
| [AutoREG](../src/models/baseline.py) | Autoregressive model using 18 previous immigration observations | Establish a benchmark using immigration history alone |
| [AR-X with Fourier](../src/models/arx_fourier.py) | Autoregressive model incorporating immigration lags, selected economic indicators, and Fourier terms for annual seasonality | Evaluate whether economic information and explicit seasonality improve statistical forecasts |
| [Random Forest](../src/models/random_forest.py) | Ensemble regression model using lagged immigration, selected economic indicators, and seasonal features | Examine whether nonlinear relationships improve forecasting performance |

The AutoREG model provides a relatively simple statistical benchmark. AR-X extends this approach by incorporating economic conditions and seasonal patterns, while Random Forest allows more flexible relationships between predictors and immigration. Comparing these approaches helps establish whether additional information and model complexity improve forecasting accuracy.

### Hyperparameters

The models are fitted using [`train.py`](../src/train.py), with configurations defined in [`config.py`](../src/config.py). Hyperparameters are predefined rather than selected through grid search or automated optimization. Hyperparameters were established through preliminary sequential experimentation using Poland's training and testing datasets. Alternative lag specifications, Fourier orders, and Random Forest configurations were evaluated against MAE. Although 500 trees marginally improved Random Forest performance, 50 were retained for computational efficiency.

| Parameter | AutoREG | AR-X Fourier | Random Forest |
| --- | --- | --- | --- |
| Immigration lags | 1–18 | 1, 2, 12 | 1, 2 |
| Fourier harmonics | — | 3 | 3 |
| Economic predictors | None | Forward selection | Forward selection |
| Number of trees | — | — | 50 |
| Minimum leaf size | — | — | 1 |
| Feature subsampling | — | — | 80% |
| Random seed | — | — | 42 |

The above configurations are applied consistently across all six countries rather than optimized independently for each country. These configurations represent experimentally informed specifications rather than universally optimal ones. The use of Poland's testing dataset during preliminary experimentation also limits its independence as a final evaluation dataset.

### Economic Feature Selection

Economic predictors are selected independently for each country and model combination through forward feature selection, implemented in [`features.py`](../src/features.py). Feature selection is applied to AR-X and Random Forest, while AutoREG retains its role as a benchmark using immigration history alone.

The final 24 months of the training dataset are reserved for chronological validation, providing sufficient time to observe annual seasonal patterns. Candidate predictors must have at least 12 non-missing observations during the initial fitting period and at least one non-missing observation during validation to be eligible for selection.

Beginning without economic predictors, the selection procedure operates as follows:

1. Fit and evaluate the model without economic predictors to establish its initial validation MAE.
2. Independently evaluate the addition of each eligible remaining economic predictor.
3. Identify the predictor producing the greatest reduction in average validation MAE across the one-, three-, and six-month forecasting horizons.
4. Retain the predictor if it reduces average validation MAE by at least 1.0.
5. Repeat the procedure until no remaining predictor satisfies the improvement criterion or three predictors have been retained.

Each candidate feature combination is evaluated using fixed-model walk-forward forecasting, following the same forecasting and publication-delay assumptions used during out-of-sample evaluation.

The minimum improvement requirement ensures that additional predictors provide a measurable improvement during validation, while the three-predictor limit manages computational expense and reporting complexity. The procedure allows models to retain different economic predictors across countries, reflecting the context-dependent nature of immigration forecasting.

### Final Model Training

Following feature selection, the models are fitted using the training dataset, including the validation observations, subject to the immigration publication cutoff. Historical median imputation continues to use the initial training period preceding validation, while AR-X scaling parameters are estimated from the final fitting sample.

The fitted models, selected economic predictors, applicable scaling parameters, and feature selection histories are saved as model artifacts for subsequent forecasting and evaluation.

No under-sampling, over-sampling, or synthetic data generation is applied. The available immigration history is retained, apart from observations excluded through the publication cutoff or lag construction. This preserves the chronological structure of the relatively small monthly datasets.

## 5. Forecasting and Evaluation

### Walk-Forward Forecasting

All three models are evaluated using the same country-specific testing periods and forecasting horizons through [`predict.py`](../src/predict.py).

Walk-forward evaluation generates one-, three-, and six-month-ahead forecasts at successive monthly forecast origins. At each origin, the models use the immigration history available under the assumed one-month publication delay. AR-X and Random Forest additionally receive their selected economic predictors, with future economic inputs held constant at the publication-adjusted values available at the forecast origin.

Multi-step forecasts are generated recursively, with predicted immigration values serving as lagged inputs where observed immigration is unavailable. The immigration publication delay requires the models to forecast one additional step beyond the specified forecasting horizon.

Newly available immigration observations are incorporated into the forecasting histories as the forecast origin advances. Model parameters remain fixed throughout the evaluation rather than being re-estimated at each step.

Forecasts extending beyond the testing period are excluded, resulting in different numbers of evaluated forecasts across horizons.

| Forecasting Horizon | Forecasts per Country and Model |
| --- | ---: |
| 1 month | 60 |
| 3 months | 58 |
| 6 months | 55 |

### Comparative Evaluation

Forecasts are compared against the same observed immigration counts, allowing consistent comparisons between models across countries and forecasting horizons.

The primary evaluation measure is **Mean Absolute Error (MAE)**, which expresses the average absolute forecasting error in immigration counts. **Weighted Absolute Percentage Error (WAPE)** is additionally reported to express aggregate absolute forecasting error relative to observed immigration volume, supporting comparisons between countries with different immigration volumes.

Both metrics are calculated in [`results.py`](../src/results.py), alongside observed-versus-predicted visualizations and a combined WAPE summary containing the economic predictors selected for each country-model combination.

Overall model performance is additionally summarized by averaging WAPE across all 18 country-horizon combinations, weighting each combination equally.

### Evaluation Across Business-Cycle Conditions

To examine whether forecasting accuracy varies across Dutch business-cycle conditions, AutoREG forecasts are evaluated separately during favorable and unfavorable economic periods. AutoREG serves as a neutral benchmark because it does not explicitly incorporate economic information.

Forecasts are classified according to the original, unshifted Conjunctuurklok value corresponding to the month being predicted rather than the month in which the forecast was generated.

| Business-Cycle Condition | Classification |
| --- | --- |
| Favorable | Conjunctuurklok ≥ 0 |
| Unfavorable | Conjunctuurklok < 0 |

MAE and WAPE are calculated separately for each country, forecasting horizon, and business-cycle condition. WAPE serves as the primary comparison metric to account for differences in immigration volumes.

This analysis is conducted through [`notebooks/analysis.ipynb`](../notebooks/analysis.ipynb). The original business-cycle observations are used retrospectively for evaluation and do not enter the AutoREG forecasting model.

### Evaluation of Economic Predictor Contribution

The predictive contribution of economic indicators is examined through the results of forward feature selection. For each applicable country-model combination, the initial validation MAE obtained without economic predictors is compared against the final validation MAE obtained following feature selection.

The number and composition of retained predictors, alongside the magnitude of the resulting improvements, are compared across countries and models. This allows the research to examine both whether economic indicators provide additional predictive value during validation and how their contribution varies across forecasting contexts.

These comparisons establish improvements during validation rather than independent out-of-sample improvements. They do not establish causal relationships between economic indicators and immigration.

### Evaluation Limitations

The evaluation reports point estimates based on a single five-year testing period. Statistical significance testing, additional resampling, and forecast uncertainty estimation are not implemented. Furthermore, preliminary hyperparameter experimentation involved Poland's testing dataset, publication delays approximate historical information availability, and model parameters remain fixed throughout the evaluation.

Consequently, conclusions are specific to the evaluated countries, model configurations, forecasting horizons, and observation periods.