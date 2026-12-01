# Ethical, Legal, and Societal Aspects (ELSA) Report

## 1. Societal Relevance and Stakeholder Identification

Migration plays an important role in the demographic and economic development of the Netherlands, influencing labor supply, housing demand, infrastructure, and public services. Between 2021 and 2025, the Netherlands recorded over 1.6 million immigrations, approximately 536,000 of which were associated with other EU member states (CBS, 2026). Accurate immigration forecasts could support policymakers and municipalities in anticipating housing demand and allocating public resources. Similarly, businesses, particularly employers and recruitment agencies that rely on international labor, could benefit from improved workforce and project planning.

This project investigates the effectiveness of statistical and machine learning models in forecasting monthly immigration associated with six European Union countries into the Netherlands. Together, these countries accounted for approximately 353,000 immigrations during this period, representing a majority of intra-EU immigration. The primary objective of the research is scientific rather than operational: to evaluate forecasting accuracy across different prediction horizons, economic conditions, and combinations of macroeconomic indicators.

The principal stakeholders are researchers who may build upon the findings, public institutions responsible for societal planning, and businesses whose operations may benefit from anticipating changes in labor supply. Immigrants and receiving communities are indirect stakeholders, as they could benefit from improved planning but may also be adversely affected by decisions informed by immigration forecasts.

Although the project does not directly inform policy or business decisions, its findings provide a foundation for developing operational forecasting systems. The intended societal benefit of such systems is to support the Netherlands in accommodating immigration while addressing the needs of both migrants and receiving communities. However, the possibility of alternative applications warrants consideration of the ethical implications of forecasting migration.

## 2. ELSA Analysis, Mitigation Strategies, and Implications

### 2.1. Social Interpretation and Potential Stigmatization

The most significant ethical concern associated with this project is the potential misinterpretation of country-specific immigration forecasts. Immigration is a politically sensitive subject. Consequently, the purpose and findings of the research could be misunderstood if interpreted through existing negative perceptions rather than within the intended scientific context.

This risk is addressed beginning with the selection of countries. While the initial research design considered all other EU member states, the scope was reduced to manage the complexity of the analysis and presentation of results. Aggregating immigration counts over the period 2021–2025 revealed that six countries exceeded 40,000 immigrants, with a substantial decline in immigration counts thereafter. Selecting countries according to this quantitative criterion avoids introducing subjective judgments regarding which countries warrant investigation.

The risk of stigmatization is further mitigated through the scope and presentation of the research. The analysis focuses exclusively on forecasting performance rather than the magnitude or desirability of immigration flows. This is reflected in the terminology used throughout the Technical Report, where findings are communicated in terms of model performance. For example, the section on overall performance discusses that "*AR-X Fourier consistently outperformed the alternatives across all three horizons for Germany, Poland, and Spain, while AutoREG remained the strongest model across all three horizons for Bulgaria*". Similarly, economic indicators are discussed exclusively in terms of their predictive contribution, without attributing motivations for migration to individuals or establishing causal relationships. In the section covering the contribution of economic indicators, the report discusses that "*AR-X Fourier retained three economic predictors for Italy but none for Germany*".

These measures reduce the risk of the research itself reinforcing negative perceptions of migrants or their countries of origin. However, while the individual forecast values are not directly distributed through the project repository, they can be reproduced by executing the forecasting pipeline. Consequently, the possibility of third parties interpreting these forecasts outside their intended scientific context cannot be eliminated without compromising the reproducibility of the research. This remains a residual ethical risk.

### 2.2. Forecast Reliability and Bias

A second ethical concern relates to the reliability of immigration forecasts and the consequences of decisions informed by inaccurate predictions. Systematic overprediction could contribute to the misallocation of public resources or reinforce negative perceptions of immigration, while systematic underprediction could result in insufficient housing and public services to accommodate incoming migrants.

Several methodological decisions were made to improve the reliability of the research and mitigate potential sources of bias. Publication delays were incorporated into the forecasting pipeline to reduce look-ahead bias, while chronological data partitioning and training-period validation were implemented to reduce the risk of data leakage during model development and economic feature selection. These procedures are detailed in the Methodology section of the Technical Report.

To avoid obscuring differences in forecasting accuracy through aggregated performance metrics, results are reported independently for each country, model, and forecasting horizon, as presented in Appendix A of the Technical Report. Both MAE and WAPE are reported, providing measures of absolute forecasting error and forecasting error relative to immigration volumes, respectively. Furthermore, when comparing overall model performance, each country-horizon combination is weighted equally, preventing countries with larger immigration volumes from dominating the comparison. These measures allow readers to assess forecasting reliability within each individual forecasting context rather than relying solely on overall model performance.

While MAE and WAPE are appropriate for addressing the research questions, neither metric establishes whether forecasts systematically overpredict or underpredict immigration. Furthermore, forecast uncertainty is not explicitly quantified. Although these analyses fall outside the scope of the present research, they would be important considerations in developing an operational forecasting system.

Acceptable forecasting errors would ultimately depend on the intended application and the consequences of inaccurate predictions. For example, policymakers committing substantial financial resources to housing development may require greater certainty than businesses using forecasts for preliminary workforce planning. Establishing acceptable error margins, evaluating systematic forecasting errors, and quantifying forecast uncertainty would therefore be important prerequisites for responsible operational deployment.

### 2.3. Data Validity and Representativeness

The project uses publicly available, aggregated immigration statistics from Statistics Netherlands (CBS), supplemented by macroeconomic indicators from CBS and Eurostat. Monthly immigration counts are directly aligned with the forecasting objective, while the selection of candidate economic indicators was informed by the literature review, limiting reliance on subjective assumptions regarding their relevance to immigration.

No substantial data quality issues were encountered during dataset preparation. Imputation was required only to address the few missing observations introduced through the implementation of publication delays. Differences in data availability between countries were accommodated through country-specific feature selection. For example, statutory minimum wage data were unavailable for Italy due to the absence of a national statutory minimum wage. Consequently, minimum wage indicators were not selected for Italy rather than having artificial values assigned to them.

Nevertheless, the immigration statistics themselves have limitations concerning population coverage. CBS immigration statistics are based on municipal population registration, which is mandatory for individuals intending to reside in the Netherlands for at least four months within a six-month period (CBS, 2026). Consequently, short-term migrants may not be represented in the dataset. Furthermore, the statistics used classify immigrants according to their country of birth, which does not necessarily correspond to their nationality or previous country of residence. These distinctions are particularly relevant to operational applications, as accurately forecasting registered immigration does not necessarily establish the ability to forecast the total availability of international labor or demand for housing.

Aggregated data also introduces interpretive limitations. The dataset does not distinguish between individual migration motives, and the selected macroeconomic indicators cannot capture the full range of economic, political, and social factors contributing to migration. Consequently, the research cannot establish whether observed or predicted changes are attributable to labor migration, family reunification, education, or other motivations.

Finally, while the forecasting methodology is designed to be transferable to other EU countries, the findings concerning forecasting accuracy, model suitability, and the predictive contribution of economic indicators remain specific to the countries and evaluation period examined. Their generalizability beyond these contexts would require further empirical evaluation.

### 2.4. Legal Considerations

The project relies exclusively on publicly available, aggregated statistical data and does not process information relating to identifiable individuals. Accordingly, the data processing undertaken in this research falls outside the scope of the General Data Protection Regulation (GDPR), as established in Recital 26 of Regulation (EU) 2016/679.

The reuse and redistribution of statistical data are subject to the conditions established by CBS and Eurostat. CBS generally permits the reuse of its data under the Creative Commons Attribution 4.0 International license, while Eurostat permits reuse subject to source acknowledgment, disclosure of modifications, and applicable exceptions. These requirements are addressed in the data README through documentation of the original data sources, feature engineering procedures, applicable reuse conditions, and a disclaimer regarding modifications to Eurostat data. The repository distributes the engineered dataset rather than copies of the original API responses.

Regarding the EU Artificial Intelligence Act (Regulation (EU) 2024/1689), the project in its current form falls outside the scope of the regulation under Article 2(6), which exempts systems developed exclusively for scientific research and development.

A potential operational implementation would serve as a decision-support tool for aggregate societal and economic planning. Although Annex III, Section 7 identifies certain applications concerning migration, asylum, and border control management as high-risk, the proposed implementation does not assess individual migrants, determine immigration eligibility, or assist in the examination of immigration applications. Consequently, an operational system restricted to the intended forecasting purpose would likely be classified as minimal-risk rather than high-risk.

The specific transparency requirements established under Articles 13 and 50 would not ordinarily apply to the proposed forecasting application as described. Nevertheless, transparent documentation of forecasting methods, reliability, and limitations remains an important ethical consideration. Any future implementation would require a reassessment of applicable legal obligations based on its functionality and intended use.

### 2.5. Transparency and Explainability

Transparency is supported through the documentation of data sources, preprocessing procedures, model specifications, and evaluation methods in the project repository and Technical Report. The forecasting pipeline is fully reproducible within a Linux or WSL environment using the documented execution procedures, allowing the research findings to be independently examined.

The three selected forecasting architectures offer different levels of interpretability. AutoREG was selected as a relatively simple and interpretable baseline, relying exclusively on historical immigration observations. AR-X Fourier retains the interpretability of a linear regression model while introducing additional complexity through seasonal components and economic predictors. Random Forest is less directly interpretable due to its ensemble of decision trees, though it still remains interpretable in comparison to black-box machine learning models.

While the research evaluates the predictive contribution of economic indicators through forward feature selection, no additional explainability techniques were applied to examine individual forecasts. In an operational setting, regression coefficients and component-level contributions could be examined for the statistical models, while techniques such as SHAP could support the interpretation of Random Forest predictions.

For operational deployment, model interpretability may be as important as forecasting accuracy. Although AR-X Fourier demonstrated the strongest overall forecasting performance, the relative simplicity of AutoREG may make it a more desirable alternative where stakeholders prioritize understanding how forecasts are generated.

Nevertheless, explaining model behavior must be distinguished from explaining migration behavior. Identifying the contribution of an economic indicator to a forecast does not establish its causal influence on immigration. Communicating this distinction would be essential to preventing the misinterpretation of model explanations in an operational setting.

## 3. Personal Stance on Project Implementation

I consider the research itself ethically appropriate and scientifically worthwhile. The research seeks to establish a foundation for forecasting systems that could benefit both migrants and receiving communities, while the implemented mitigation strategies seek to minimize potential harm arising from misinterpretation and stigmatization. Furthermore, the research maintains scientific integrity by restricting its conclusions to those supported by the empirical evaluation and enables independent examination through its reproducible methodology.

Although the possibility of misinterpretation cannot be eliminated entirely, I consider the implemented mitigation strategies sufficient to justify the research. In my judgment, the scientific contribution and potential societal benefits outweigh the residual ethical risks associated with publication.

However, I would not recommend operational deployment of the forecasting pipeline in its current form. While the findings demonstrate the potential of statistical forecasting methods, further methodological development is necessary before forecasts can responsibly inform societal or economic decisions. This includes quantifying forecast uncertainty, evaluating systematic forecasting errors, conducting evaluations across additional time periods, and establishing acceptable forecasting error margins in consultation with relevant stakeholders.

Furthermore, model selection in an operational setting should extend beyond forecasting accuracy to consider interpretability. As discussed in Section 2.5, the relative simplicity of the autoregressive baseline may make it a more desirable operational alternative despite the stronger overall forecasting performance demonstrated by AR-X Fourier.

Should an operational forecasting system be developed, I would recommend that forecasts supplement rather than replace human judgment, that predictions be accompanied by uncertainty estimates and documented limitations, and that forecasting performance be continuously monitored and periodically reassessed.

Ultimately, I consider the development of immigration forecasting systems desirable so long as they support the Netherlands in accommodating immigration while addressing the needs of both migrants and receiving communities. I would not endorse applications intended to restrict immigration or justify conclusions beyond what the underlying research can establish. The present research represents a scientifically valuable step toward responsible implementation, rather than a system ready for operational deployment.

## References

European Parliament and Council of the European Union. (2016). *Regulation (EU) 2016/679 on the protection of natural persons with regard to the processing of personal data and on the free movement of such data (General Data Protection Regulation).* Official Journal of the European Union, L 119, 1–88. [https://eur-lex.europa.eu/eli/reg/2016/679/oj](https://eur-lex.europa.eu/eli/reg/2016/679/oj?utm_source=chatgpt.com)

European Parliament and Council of the European Union. (2024). *Regulation (EU) 2024/1689 laying down harmonised rules on artificial intelligence (Artificial Intelligence Act).* Official Journal of the European Union, L 2024/1689. [https://eur-lex.europa.eu/eli/reg/2024/1689/oj](https://eur-lex.europa.eu/eli/reg/2024/1689/oj?utm_source=chatgpt.com)

Eurostat. (n.d.). *Copyright notice and free re-use of data.* [https://ec.europa.eu/eurostat/help/copyright-notice](https://ec.europa.eu/eurostat/help/copyright-notice?utm_source=chatgpt.com)

Statistics Netherlands (CBS). (n.d.). *Copyright.* [https://www.cbs.nl/en-gb/about-us/website/copyright](https://www.cbs.nl/en-gb/about-us/website/copyright?utm_source=chatgpt.com)

Statistics Netherlands (CBS). (2026). *External migration; sex, age, marital status and country of birth* [Data set]. StatLine. https://www.cbs.nl/en-gb/figures/detail/85469ENG
