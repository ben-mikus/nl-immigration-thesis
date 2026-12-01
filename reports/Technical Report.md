# Forecasting Intra-EU Migration to the Netherlands

Data Science and Society  
Benjamin Mikus

## Abstract

Forecasting immigration can support business and public-sector planning in the Netherlands. This study evaluates three statistical and machine learning models for forecasting monthly immigration from six EU countries at one-, three-, and six-month horizons. Using walk-forward evaluation, AR-X Fourier achieved the strongest overall performance, with an average WAPE of 14.36%. Statistical models outperformed Random Forest in seventeen of eighteen comparisons. Economic feature selection improved validation accuracy in eleven of twelve applicable country-model combinations, while forecasting accuracy across Dutch business-cycle conditions varied by country and horizon. These findings demonstrate the context-dependent nature of immigration forecasting and establish statistical models as a promising starting point for operational forecasting systems.

## Introduction

Immigration contributes to the Dutch labor supply while also influencing demand for housing, infrastructure, and public services. Consequently, anticipating changes in migration flows could provide valuable information to businesses, policymakers, municipalities, and researchers (State Commission Demographic Developments 2050, 2024).

However, forecasting migration remains challenging due to the complex relationships that contribute to migration. Furthermore, while existing research demonstrates the potential of machine learning in forecasting asylum migration, intra-EU migration research has largely focused on explaining historical migration patterns. Consequently, the comparative effectiveness of statistical and machine learning models in forecasting intra-EU migration remains unclear.

This research addresses this gap by evaluating three forecasting models across six EU countries: Bulgaria, Germany, Italy, Poland, Romania, and Spain. Specifically, the research focuses on forecasting monthly immigration counts at one-, three-, and six-month horizons, rather than estimating the influence of individual migration determinants or explaining migration decisions.

The research aims to establish a foundation for developing immigration forecasting systems that could support business and public-sector planning. However, country-specific forecasts risk reinforcing negative stereotypes or being interpreted beyond what the data supports. Transparent reporting of forecasting accuracy and limitations is therefore essential. Further details on this point can be found in the [ELSA Report](../reports/ELSA%20Report.md).

The overarching research question is:

**To what extent can statistical and machine learning models accurately forecast monthly immigration from selected EU countries into the Netherlands at one-, three-, and six-month horizons?**

Three research subquestions are formulated to address this question:

1. How does forecasting accuracy vary between statistical and machine learning models across countries and forecasting horizons?
2. How does immigration forecasting accuracy vary across favorable and unfavorable Dutch business-cycle conditions?
3. To what extent do economic indicators provide additional predictive value when forecasting monthly immigration, and how does their predictive contribution vary across countries and forecasting models?

The remainder of this report presents the relevant literature, research methodology, experimental results, and a discussion of the findings, their implications, and methodological limitations.

## Literature Review

Recent migration forecasting research demonstrates the potential of machine learning and macroeconomic indicators, although findings remain dependent on the migration context and forecasting methodology.

Carammia et al. (2022) demonstrated that adaptive machine learning models can outperform traditional statistical approaches when forecasting asylum applications, reporting an average relative error of 7% compared with 15.2% for ARIMA in one migration corridor. Similarly, Boss et al. (2024) found that a Random Forest–XGBoost ensemble outperformed statistical benchmarks when forecasting monthly asylum flows into the European Union. However, these findings concern asylum migration and cannot necessarily be generalized to intra-EU migration.

Research examining intra-EU migration provides stronger evidence for the relevance of economic indicators. Landesmann et al. (2015) identified historical migration and wage differentials as important determinants of intra-EU mobility. More recently, Barker and Bijak (2025) demonstrated the forecasting potential of macroeconomic indicators using a mixed-frequency Bayesian model. However, their approach does not directly establish predictive performance for monthly immigration counts.

Within the Dutch context, van Stiphout-Kramer et al. (2024) identified labor demand and business-cycle conditions as important historical drivers of migration, although their analysis does not establish the comparative forecasting accuracy of different models across economic conditions.

Collectively, these studies leave uncertainty regarding the relative performance of statistical and machine learning models for monthly intra-EU immigration into the Netherlands. This project addresses that gap by comparing models across multiple forecasting horizons, examining forecasting accuracy across Dutch business-cycle conditions, and evaluating the additional predictive value of economic indicators across countries and forecasting models.

## Methodology

### Research Design and Pipeline

This study adopts a comparative forecasting approach to evaluate the performance of statistical and machine learning models in predicting monthly immigration to the Netherlands from selected European Union countries. Three models are evaluated across one-, three-, and six-month forecasting horizons.

The forecasting methodology follows the reproducible pipeline illustrated in Figure 1. Implemented through Python modules and orchestrated using a Makefile, the pipeline can be executed through the make commands. Detailed implementation details are discussed below or further documented in the repository's [Methodology Overview](../reports/Methodology%20Overview.md).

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

### Dataset and Preprocessing

The study uses a monthly panel dataset combining immigration statistics from Statistics Netherlands (CBS), economic indicators from Eurostat, and the Dutch Conjunctuurklok business-cycle indicator from CBS. The dataset covers January 2010 through December 2025 for six EU countries: Bulgaria, Germany, Italy, Poland, Romania, and Spain, comprising 1,152 raw country-month observations. These countries were selected based on having the highest cumulative immigration counts to the Netherlands among EU countries during 2021–2025 (CBS, dataset 85469ENG).

Economic predictors include unemployment, wages, minimum wages, GDP growth, and engineered measures of economic changes and differences between origin countries and the Netherlands. Predictor selection was informed by the findings of the literature review, particularly the relevance of wage differentials, labor market conditions, and broader macroeconomic conditions. Further details on the dataset and features can be found under [data/README](../data/README.md).

In the forecasting pipeline, `src/data.py` retrieves the assembled dataset from GitHub, standardizes its format, and filters the selected countries and economic predictors. To mitigate look-ahead bias and data leakage, economic indicators are shifted forward by two, five, or eight months according to their monthly, quarterly, or semiannual reporting frequencies, respectively. These delays represent conservative approximations of information availability rather than exact publication dates. Missing values introduced by these shifts are subsequently imputed using historical medians calculated exclusively from the training period preceding validation.

Finally, `src/split.py` divides the dataset chronologically. The final 60 months per country (January 2021-December 2025) are reserved for out-of-sample evaluation, while earlier observations form the training period.

### Model Selection and Training

Three forecasting models are implemented independently for each country using `src/train.py`, with model configurations defined in `src/config.py`.

The first model, **AutoREG** from sktime, provides an autoregressive benchmark using the preceding 18 monthly immigration observations. It establishes a reference against which the alternative models can be evaluated.

The second model, **AR-X with Fourier seasonality**, incorporates autoregressive lags of one, two, and twelve months, selected economic predictors, and three Fourier harmonics to represent seasonal patterns. This specification extends autoregression by explicitly modeling seasonal variation and including economic conditions. Economic predictors are standardized using parameters estimated exclusively from the respective model fitting period.

The third model, **Random Forest**, is an ensemble regression approach incorporating autoregressive lags of one and two months, economic predictors, and three Fourier harmonics. Unlike the linear autoregressive specifications, Random Forest can capture nonlinear relationships and interactions between predictors without explicitly defining their functional forms.

Hyperparameters were established through preliminary sequential experimentation using Poland's training and test datasets, evaluating alternative lag specifications, Fourier orders, and Random Forest configurations against MAE. The selected Random Forest configuration uses 50 trees, a minimum leaf size of one, and 80% feature subsampling, with a fixed random seed. Although 500 trees marginally improved MAE, 50 were retained for computational efficiency. These predefined configurations are applied consistently across countries and represent experimentally informed specifications, rather than universally optimal ones.

Economic predictors are selected independently for each country and model combination through forward feature selection, implemented in `src/features.py`. The final 24 months of the training dataset are reserved for chronological validation, providing sufficient time to observe annual seasonal patterns. Candidate feature combinations are evaluated using the same fixed-model walk-forward forecasting procedure employed during out-of-sample evaluation.

Beginning without economic predictors, forward selection iteratively retains the predictor producing the greatest reduction in average validation MAE across the three forecasting horizons. Predictors must improve MAE by at least 1.0 to justify inclusion, and selection stops when no candidate satisfies this criterion or three predictors have been selected. The three-predictor limit manages computational expense and reporting complexity.

Following feature selection, final models are fitted on the training dataset, including the validation observations, subject to the immigration publication delay.

### Walk-Forward Forecasting and Evaluation

Out-of-sample performance is assessed using an expanding-history, fixed-model walk-forward evaluation implemented in `src/predict.py`. At successive monthly forecast origins, each model generates predictions at one-, three-, and six-month horizons using the information available at that origin. Newly available immigration observations are incorporated into the forecasting histories without re-estimating model parameters.

To account for reporting delays, immigration observations are assumed to become available one month after their reference period. Economic predictors are similarly restricted by their publication-adjusted availability, with future economic inputs held constant at the most recently available values. These restrictions reduce the risk of data leakage but does not entirely eliminate it.

All three models are evaluated against the same country-specific test periods and forecasting horizons. Predictions extending beyond the test period are excluded, resulting in fewer evaluated forecasts at longer horizons.

The primary performance metric is **Mean Absolute Error (MAE)**, which measures the average absolute deviation between predicted and observed immigration counts. **Weighted Absolute Percentage Error (WAPE)** is additionally reported to express aggregate absolute forecasting error relative to observed immigration volume, allowing for comparisons across countries with different migration volumes.

Metrics and observed-versus-predicted visualizations are generated through `src/results.py`. Results are reported separately by country, model, and forecasting horizon. Further details on forecasting procedures and model configurations are available in the repository's *Methodology Overview* and source code.

## Results, Interpretation, and Discussion

### Overall Forecasting Performance

*Figure 2* presents the WAPE values and selected economic predictors for each country-model combination across all six countries at one-, three-, and six-month forecasting horizons over the five-year test period from 2021 to 2025. The complete evaluation results, including MAE, are presented in *Appendix A.*

![Figure 2](../reports/assets/wape_summary.png)

*Figure 2. Out-of-sample forecasting performance (WAPE %) by country, model, and forecasting horizon, including the economic predictors retained through forward feature selection. Green outlines indicate the lowest WAPE achieved within each country.*

**Figure 3. Average WAPE (%) by forecasting model across all country-horizon combinations.**

|     | Model         | Average WAPE (%) | Lowest-WAPE Results (out of 18) |
| --- | ------------- | ----------------:| -------------------------------:|
|     | AR-X Fourier  | **14.36**        | **12**                          |
|     | AutoREG       | 16.95            | 5                               |
|     | Random Forest | 19.47            | 1                               |

*Figure 3 summarizes overall forecasting performance by averaging WAPE across all 18 country-horizon combinations, consisting of six countries and three forecasting horizons. Each country-horizon combination is weighted equally, so the summary reflects average comparative performance across forecasting tasks rather than being dominated by countries with larger immigration volumes or horizons with more forecasts. The final column reports the number of country-horizon combinations in which each model achieved the lowest WAPE among the three evaluated models.*

AR-X Fourier demonstrated the strongest overall forecasting performance, as summarized in *Figure 3*, achieving an average WAPE of 14.36%. Furthermore, AR-X Fourier achieved the lowest WAPE in twelve of eighteen country-horizon comparisons, followed by AutoREG in five and Random Forest in one.

However, the relative performance of the models varied across countries. AR-X Fourier consistently outperformed the alternatives across all three horizons for Germany, Poland, and Spain, while AutoREG remained the strongest model across all three horizons for Bulgaria. Romania demonstrated mixed results, with AR-X Fourier performing best at the one-month horizon and AutoREG at the longer horizons. For Italy, Random Forest marginally outperformed AR-X Fourier at the one-month horizon, while AR-X Fourier provided substantial improvements over the baseline at the longer horizons.

Forecasting accuracy generally decreased as the prediction horizon increased. This pattern was particularly evident for AutoREG in Italy and Spain, where WAPE increased from 21.0% to 32.8% and from 22.6% to 30.5%, respectively, between the one- and six-month horizons. AR-X Fourier demonstrated greater stability in Spain, with WAPE increasing from 18.0% to 19.5%, while its forecasting accuracy improved at longer horizons in Italy, where WAPE decreased from 18.2% to 14.7%. These differences indicate that the relationship between forecasting horizon and accuracy varies across both countries and model architectures.

All together, these findings demonstrate that although AR-X Fourier provided the strongest forecasting performance overall, no single model architecture consistently performed best across all countries and horizons. Furthermore, the additional complexity introduced by seasonal features, economic predictors, and nonlinear modeling did not uniformly translate into improved forecasting accuracy. As the models differ in several aspects of their specifications, these comparisons alone cannot establish the additional predictive value of economic indicators.

### Contribution of Economic Indicators

The third research subquestion asks to what extent economic indicators improve immigration forecasts and whether their predictive contribution varies across countries and forecasting models. Preliminary experimentation revealed that incorporating all economic predictors consistently reduced forecasting accuracy, while individual predictors provided varying benefits across countries and models. Consequently, rather than conducting uniform out-of-sample comparisons with and without economic predictors, forward feature selection was used to evaluate their predictive contribution independently for each country-model combination. This approach allows the research to examine not only whether economic indicators provide additional predictive value but also under which combinations they do so.

Economic predictors were retained in eleven of the twelve applicable country-model combinations, demonstrating that economic information can improve forecasting accuracy during validation. However, both the number and composition of selected predictors varied. For example, AR-X Fourier retained three economic predictors for Italy but none for Germany. Differences were also observed between model architectures, with Conjunctuurklok retained by AR-X Fourier for three countries but never by Random Forest. Minimum wage ratios and changes in origin-country unemployment were the most frequently selected predictors. *Appendix A* provides the complete details of which economic indicators were selected for each country-model comparison.

*Appendix B* presents the initial and final validation MAE values for each country-model combination. The reduction in MAE varied considerably, ranging from 0% for Germany's AR-X Fourier model to 38.32% for Romania's AR-X Fourier model. Differences were also observed between models forecasting immigration from the same country. For Bulgaria, incorporating economic predictors reduced validation MAE by 27.86% for Random Forest, compared with 6.71% for AR-X Fourier. These results demonstrate that not only the selection of economic predictors but also the magnitude of their predictive contribution varies across countries and models.

The findings demonstrate that the predictive contribution of economic indicators varies across countries and models. However, these improvements were established during validation and do not establish independent out-of-sample improvements, the relative influence of indicators on migration, or their continued predictive value across other evaluation periods.

### Performance Across Business-Cycle Conditions

As discussed in the literature review, van Stiphout-Kramer et al. (2024) identified Dutch business-cycle conditions as an important historical driver of migration to the Netherlands. Building on these findings, forecasting accuracy is compared across favorable and unfavorable Dutch business-cycle conditions. AutoREG serves as the neutral benchmark as it does not explicitly incorporate economic information.

Forecasts were categorized according to the business-cycle conditions of the month being predicted, rather than the month in which the forecast was generated. Using the original, unshifted Conjunctuurklok values, months with positive values were classified as favorable and those with negative values as unfavorable. MAE and WAPE were calculated separately for each condition, with WAPE used as the primary metric to account for differences in immigration volumes. *Figure 4* illustrates this comparison at the one-month forecasting horizon, while *Appendix C* presents the complete evaluation results.

![Figure 4](../reports/assets/business_cycle_forecasts.png)

*Figure 4. Observed immigration and one-month-ahead AutoREG forecasts across the six evaluated countries during 2021–2025. Green and red shading indicate favorable and unfavorable Dutch business-cycle conditions, respectively.*

The results reveal contrasting patterns across countries. Germany and Italy consistently demonstrated lower WAPE during unfavorable conditions, while Poland and Spain demonstrated the opposite relationship. These differences were particularly pronounced at the six-month horizon, where Italy's WAPE decreased from 44.25% during favorable conditions to 19.53% during unfavorable conditions, while Poland's increased from 9.40% to 18.84%. Bulgaria and Romania demonstrated mixed results across forecasting horizons. Of the eighteen country-horizon combinations, nine achieved lower WAPE during favorable conditions and nine during unfavorable conditions.

These findings address the second research subquestion by demonstrating that neither business-cycle condition consistently corresponded with greater forecasting accuracy. However, these findings are specific to the autoregressive baseline and do not establish a casual relationship.

### Discussion and Model Reliability

Collectively, the findings demonstrate the context-dependent nature of intra-EU immigration forecasting. Although Carammia et al. (2022) and Boss et al. (2024) demonstrated the effectiveness of machine learning in forecasting asylum migration, statistical models outperformed Random Forest in seventeen of the eighteen country-horizon comparisons conducted in the context of this study. AR-X Fourier demonstrated the strongest overall performance, suggesting that statistical approaches combining historical immigration observations and explicit representations of seasonality are particularly well suited to the forecasting context examined.

The competitive performance of the autoregressive models is consistent with Landesmann et al. (2015), who identified historical migration as an important determinant of intra-EU mobility. Although this research does not directly probe the influence of established migrant networks, the results highlight that historical immigration patterns alone provide substantial predictive value. Furthermore, the improvements observed through economic feature selection are consistent with Barker and Bijak (2025) regarding the forecasting potential of macroeconomic information. However, the variation in selected predictors and their contributions demonstrates the influence of context in forecasting.

While van Stiphout-Kramer et al. (2024) established the historical relevance of Dutch business-cycle conditions to migration, this research extends the subject by examining their relationship with forecasting reliability. The contrasting results suggest that it may not be the most effective feature for prediction depending on the context. Further probing the matter, this research also demonstrates that neither favorable nor unfavorable economic conditions consistently correspond with greater forecasting accuracy.

Several methodological limitations qualify these findings. Publication delays approximate rather than reconstruct historical information availability and retrospective data revisions are not accounted for. Economic predictor improvements were established during validation without independent out-of-sample comparisons. Finally, the evaluation covers a single five-year period without statistical significance testing or forecast uncertainty estimation.

From a societal perspective, this research provides a foundation for developing immigration forecasting systems that could support business and public-sector planning. While the findings emphasize that the suitability of forecasting models and economic predictors varies across countries, they also demonstrate the effectiveness of statistical models built around past immigration values and seasonality in forecasting intra-EU immigration to the Netherlands. These approaches therefore represent a promising starting point for stakeholders interested in developing operational forecasting systems. Future research could advance the operational applicability of these forecasts by addressing the methodological limitations, expanding country coverage, and quantifying forecast uncertainty. From a scientific perspective, further investigation into the comparative effectiveness of statistical and machine learning approaches across different migration contexts would help establish the conditions under which each approach is most suitable.

## References

Barker, E., & Bijak, J. (2025). Mixed-frequency VAR: A new approach to predicting and analysing future migration in Europe using macroeconomic data. *Data & Policy, 7*, Article e3. https://doi.org/10.1017/dap.2024.82

Boss, K., Groeger, A., Heidland, T., Kruger, F., & Zheng, C. (2024). Forecasting bilateral asylum seeker flows with high-dimensional data and machine learning techniques. *Journal of Economic Geography, 25*(1), 3–19. https://doi.org/10.1093/jeg/lbae023

Carammia, M., Iacus, S. M., & Wilkin, T. (2022). Forecasting asylum-related migration flows with machine learning and data at scale. *Scientific Reports, 12*, Article 1457. https://doi.org/10.1038/s41598-022-05241-8

Landesmann, M., Leitner, S. M., & Mara, I. (2015). *Intra-EU mobility and push and pull factors in EU labour markets: Estimating a panel VAR model* (wiiw Working Paper No. 120). The Vienna Institute for International Economic Studies. https://wiiw.ac.at/intra-eu-mobility-and-push-and-pull-factors-in-eu-labour-markets-estimating-a-panel-var-model-dlp-3671.pdf

State Commission Demographic Developments 2050. (2024). *Moderate growth: Report of the State Commission Demographic Developments 2050*. https://www.government.nl/documents/2024/01/15/moderate-growth

Statistics Netherlands (CBS). (2026). *External migration; sex, age, marital status and country of birth* [Data set]. StatLine. https://www.cbs.nl/en-gb/figures/detail/85469ENG

van Stiphout-Kramer, B., Hendriks, B., Meijerink, G., van der Plaat, M., & van Sonsbeek, J.-M. (2024). *Economic dynamics and migration*. CPB Netherlands Bureau for Economic Policy Analysis. https://doi.org/10.13140/RG.2.2.28899.16166

## Appendix

### Appendix A – Complete Forecasting Results

Table A.1 presents the complete forecasting results for all six countries, three models, and three forecasting horizons over the evaluation period of January 2021 to December 2025. The economic predictors retained through forward feature selection are listed alongside each country-model combination.

**Table A.1. Out-of-sample forecasting performance and selected economic predictors by country, model, and forecasting horizon.**

| Country  | Model         | Economic Predictors                     | MAE 1M | MAE 3M | MAE 6M | WAPE 1M (%) | WAPE 3M (%) | WAPE 6M (%) |
| -------- | ------------- | --------------------------------------- | ------:| ------:| ------:| -----------:| -----------:| -----------:|
| Bulgaria | AutoREG       | None                                    | 89.89  | 101.75 | 112.87 | **11.31**   | **12.77**   | **14.01**   |
|          | AR-X Fourier  | NL-UNEMP-CHANGE                         | 95.66  | 116.77 | 134.03 | 12.03       | 14.65       | 16.64       |
|          | Random Forest | MINWAGE-RATIO, UNEMP-CHANGE             | 132.29 | 150.30 | 155.42 | 16.64       | 18.86       | 19.29       |
| Germany  | AutoREG       | None                                    | 101.25 | 98.40  | 96.31  | 12.04       | 11.58       | 11.08       |
|          | AR-X Fourier  | None                                    | 97.73  | 93.45  | 94.81  | **11.62**   | **11.00**   | **10.91**   |
|          | Random Forest | UNEMP-GAP, UNEMP-CHANGE                 | 97.95  | 100.71 | 106.43 | 11.65       | 11.85       | 12.25       |
| Italy    | AutoREG       | None                                    | 140.56 | 166.49 | 229.15 | 21.03       | 24.54       | 32.79       |
|          | AR-X Fourier  | UNEMP-GAP, GDP-GROWTH-GAP, UNEMP-CHANGE | 121.39 | 105.89 | 102.77 | 18.16       | **15.61**   | **14.71**   |
|          | Random Forest | UNEMP-CHANGE                            | 120.95 | 134.66 | 141.87 | **18.10**   | 19.85       | 20.30       |
| Poland   | AutoREG       | None                                    | 204.38 | 245.77 | 263.67 | 10.39       | 12.54       | 13.45       |
|          | AR-X Fourier  | NL-CONJCLK                              | 167.68 | 213.60 | 245.57 | **8.52**    | **10.90**   | **12.53**   |
|          | Random Forest | MINWAGE-RATIO                           | 312.14 | 381.82 | 399.19 | 15.87       | 19.48       | 20.37       |
| Romania  | AutoREG       | None                                    | 147.53 | 146.52 | 138.44 | 14.59       | **14.32**   | **13.32**   |
|          | AR-X Fourier  | UNEMP-GAP, NL-CONJCLK                   | 145.02 | 153.96 | 153.70 | **14.35**   | 15.05       | 14.79       |
|          | Random Forest | MINWAGE-RATIO                           | 186.94 | 196.60 | 210.76 | 18.49       | 19.21       | 20.28       |
| Spain    | AutoREG       | None                                    | 151.72 | 152.56 | 214.44 | 22.57       | 22.34       | 30.50       |
|          | AR-X Fourier  | NL-CONJCLK, MINWAGE-RATIO               | 121.32 | 133.36 | 136.77 | **18.05**   | **19.52**   | **19.45**   |
|          | Random Forest | MINWAGE-RATIO, UNEMP-CHANGE, UNEMP-GAP  | 180.31 | 203.08 | 220.65 | 26.82       | 29.73       | 31.38       |

*Note: MAE is expressed in absolute immigration counts, while WAPE is expressed as a percentage. Bold values indicate the lowest WAPE achieved for each country-horizon combination. Each country-model combination is evaluated using 60, 58, and 55 forecasts at the one-, three-, and six-month horizons, respectively. Economic predictor names correspond to the feature definitions documented in the repository's data/README.md. Results are generated by src/results.py and stored in results/metrics.csv, with selected economic predictors retrieved from the fitted model artifacts.*

### Appendix B – Economic Indicator Contribution

Table B.1 presents the validation MAE before and after incorporating economic predictors through forward feature selection for each applicable country-model combination. Each MAE value represents the equally weighted average of the MAE values obtained across the one-, three-, and six-month forecasting horizons during the 24-month validation period.

**Table B.1. Validation MAE before and after economic predictor selection.**

| Country  | Model         | Initial MAE | Final MAE | MAE Reduction | Reduction (%) |
| -------- | ------------- | -----------:| ---------:| -------------:| -------------:|
| Bulgaria | AR-X Fourier  | 111.60      | 104.11    | 7.49          | 6.71          |
|          | Random Forest | 234.67      | 169.28    | 65.39         | 27.86         |
| Germany  | AR-X Fourier  | 77.99       | 77.99     | 0.00          | 0.00          |
|          | Random Forest | 126.84      | 106.37    | 20.47         | 16.14         |
| Italy    | AR-X Fourier  | 132.67      | 111.96    | 20.71         | 15.61         |
|          | Random Forest | 108.96      | 105.58    | 3.38          | 3.10          |
| Poland   | AR-X Fourier  | 203.80      | 201.00    | 2.80          | 1.37          |
|          | Random Forest | 283.43      | 238.61    | 44.82         | 15.81         |
| Romania  | AR-X Fourier  | 208.34      | 128.50    | 79.84         | 38.32         |
|          | Random Forest | 184.36      | 166.47    | 17.89         | 9.70          |
| Spain    | AR-X Fourier  | 99.57       | 89.04     | 10.53         | 10.58         |
|          | Random Forest | 94.55       | 75.43     | 19.12         | 20.22         |

*Note: Initial MAE represents validation performance without economic predictors, while final MAE represents validation performance following forward feature selection. Percentage reductions are calculated by dividing the difference between initial and final MAE by initial MAE and multiplying by 100. These values are not explicitly generated through the pipeline but are reproducible via the pipeline execution lags. These values represent validation performance rather than out-of-sample test performance.*

### Appendix C – Performance Across Business-Cycle Conditions

Table C.1 presents the out-of-sample forecasting performance of AutoREG under favorable and unfavorable Dutch business-cycle conditions across all six countries and three forecasting horizons. Forecasts are categorized according to the Conjunctuurklok value of their respective target months.

**Table C.1. AutoREG forecasting performance across favorable and unfavorable Dutch business-cycle conditions.**

| Country  | Horizon | MAE Fav. | MAE Unfav. | WAPE Fav. (%) | WAPE Unfav. (%) |
| -------- | ------- | --------:| ----------:| -------------:| ---------------:|
| Bulgaria | 1M      | 104.57   | 75.22      | 11.94         | **10.53**       |
|          | 3M      | 105.15   | 98.11      | **12.01**     | 13.77           |
|          | 6M      | 109.55   | 116.32     | **12.22**     | 16.34           |
| Germany  | 1M      | 129.37   | 73.14      | 13.62         | **9.99**        |
|          | 3M      | 125.40   | 69.46      | 13.20         | **9.36**        |
|          | 6M      | 124.84   | 66.73      | 12.66         | **8.92**        |
| Italy    | 1M      | 201.75   | 79.36      | 28.53         | **12.61**       |
|          | 3M      | 237.54   | 90.35      | 33.59         | **13.95**       |
|          | 6M      | 325.88   | 128.83     | 44.25         | **19.53**       |
| Poland   | 1M      | 188.85   | 219.92     | **8.68**      | 12.51           |
|          | 3M      | 203.57   | 290.99     | **9.35**      | 16.85           |
|          | 6M      | 206.23   | 323.23     | **9.40**      | 18.84           |
| Romania  | 1M      | 151.71   | 143.34     | **14.54**     | 14.65           |
|          | 3M      | 151.39   | 141.29     | 14.51         | **14.10**       |
|          | 6M      | 164.67   | 111.23     | 15.44         | **11.00**       |
| Spain    | 1M      | 157.10   | 146.35     | **21.99**     | 23.22           |
|          | 3M      | 157.46   | 147.32     | **22.04**     | 22.68           |
|          | 6M      | 209.14   | 219.94     | **28.14**     | 33.26           |

*Note: MAE is expressed in absolute immigration counts, while WAPE is expressed as a percentage. Bold values indicate the lower WAPE achieved between the two business-cycle conditions for each country-horizon combination. Favorable conditions comprise 30, 30, and 28 forecasts per country at the one-, three-, and six-month horizons, respectively, while unfavorable conditions comprise 30, 28, and 27 forecasts. The results are generated through notebooks/analysis.ipynb and stored in results/business_cycle_metrics.csv.*