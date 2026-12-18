# Comparison of Python forecasting packages

## Summary

| Criteria | Prophet | statsmodels |
| - | - | - |
| Active maintenance | ⚠️ | ✅ |
| Baseline models | ❌ | ❌ |
| Model range | ❌ | ✅ |
| Evaluation | ⚠️ | ⚠️ |
| Cross-validation | ✅ | ❌ |
| Prediction intervals | ✅ | ✅ |
| Plotting | ✅ | ❌ |
| Exogenous regressors | ✅ | ✅ |
| Hierarchical forecasting | ❌ | ❌ |

**Note:** A package may offer cross-validation, prediction intervals, plotting and evaluation for its own model/s. That is useful, but if it doesn't contain all the models needed (e.g., if it doesn't include baseline models), then you'll probably end up coding the cross-validation, plotting and evaluation yourself, so you have a consistent approach across all models. Therefore, it is useful to identify a package that has **all the supported features and a wide range of models, including baseline models**.

## Prophet

**Code:** <https://github.com/meta/prophet>

**Documentation:** <https://meta.github.io/prophet>

**Active maintenance:** ⚠️ Since 2026, Prophet has been in maintenance mode. "Only bug fixes, dependency bumps, and changes to the R package to meet parity with Python will be accepted. No new features are planned." [[source](https://github.com/meta/prophet)]

**Baseline models:** ❌ No baselines.

**Model range:** ❌ Just one model.

**Evaluation:** ⚠️ `prophet.diagnostics.performance_metrics` has MSE, RMSE, MAE, MAPE, MDAPE, SMAPE and coverage. [[source](https://meta.github.io/prophet/docs/diagnostics.html)] Does not have MASE, Winkler score - though does allow to `register_performance_metric`.

**Cross-validation:** ✅ `prophet.diagnostics.cross_validation` [[source](https://meta.github.io/prophet/docs/diagnostics.html)]

**Prediction intervals:** ✅

**Plotting:** ✅ Prophet has strong built-in visualisation. Can plot forecast with prediction interval and trend changepoints. `plot_components` breaks the forecast into trend, seasonalities (yearly, weekly, daily) and holiday effects, which makes the model easy to interpret and explain. There are also interactive Plotly versions.

**Exogenous regressors:** ✅

**Hierarchical forecasting:** ❌

## statsmodels.tsa

The statsmodels module `tsa` contains classes and functions for time series analysis.

**Code:** <https://github.com/statsmodels/statsmodels>

**Documentation:** <https://www.statsmodels.org/stable/>

**Active maintenance:**✅ Still actively maintained and adding new features.

**Baseline models:** ❌

**Model range:** ✅ Wide range of statistical models.

**Evaluation:** ⚠️ `eval_measures` has AIC, BIC, HQC, bias, MAE, MSE, RMSE, RMSPE, etc.[[source](https://www.statsmodels.org/stable/tools.html)] Does not have MAPE, sMAPE, MASE, coverage or Winkler score.

**Cross-validation:** ❌

**Prediction intervals:** ✅

**Plotting:** ❌

**Exogenous regressors:** ✅

**Hierarchical forecasting:** ❌

## pmdarima

**Code:** <https://github.com/alkaline-ml/pmdarima>

**Documentation:** <https://alkaline-ml.com/pmdarima/>

**Active maintenance:** ⚠️ Last release November 2025.

**Baseline models:** ❌

**Model range:** ❌ Just ARIMA models - auto ARIMA, ARIMA and seasonal variants.

**Evaluation:** ⚠️ Uses metrics from sci-kit learn, plus adds sMAPE. Doesn't have Winkler score.

**Cross-validation:** ✅

**Prediction intervals:** ✅

**Plotting:** ❌ Docs just directly plot using matplotlib.

**Exogenous regressors:** ✅

**Hierarchical forecasting:** ❌

## Nixtla

**Code:** Consists of several packages:

* StatsForecast - <https://github.com/Nixtla/statsforecast>
* MLForecast - <https://github.com/Nixtla/mlforecast>
* NeuralForecast - <https://github.com/Nixtla/neuralforecast>
* HierarchicalForecast - <https://github.com/Nixtla/hierarchicalforecast>
* UtilsForecast - <https://github.com/Nixtla/utilsforecast>
* ConformalForecast - <https://github.com/Nixtla/conformalforecast>

**Documentation:** <https://nixtlaverse.nixtla.io/>

**Active maintenance:** ✅

**Baseline models:** ✅

**Model range:** ✅ Very wide range, including statistical, machine learning and neural. Wrappers for sklearn models.

**Evaluation:** ✅ Comprehensive.

**Cross-validation:** ✅

**Prediction intervals:** ✅ Native and conformal.

**Plotting:** ⚠️ Basic plots.

**Exogenous regressors:** ✅

**Hierarchical forecasting:** ✅

## sktime

**Code:** <https://github.com/sktime/sktime>

**Documentation:** <https://www.sktime.net/>

**Active maintenance:** ✅

**Baseline models:** ✅

**Model range:** ✅ Very wide range, including statistical, machine learning and deep learning.

**Evaluation:** ⚠️ Has wide range of metrics, but doesn't have Winkler score.

**Cross-validation:** ✅

**Prediction intervals:** ✅

**Plotting:** ⚠️ Basic matplotlib plot of time series, pass in list of arrays to do prediction and intervals.

**Exogenous regressors:** ✅

**Hierarchical forecasting:** ✅

## darts

**Code:** <https://github.com/unit8co/darts>

**Documentation:** <https://unit8co.github.io/darts/>

**Active maintenance:** ✅

**Baseline models:** ✅

**Model range:** ✅ Wide range of statistical models, ML models and deep learning models. Wrappers for StatsForecast models.

**Evaluation:** ✅ Comprehensive.

**Cross-validation:** ✅ Use `historical_forecasts` with `stride`.

**Prediction intervals:** ✅ Native and conformal.

**Plotting:** ❌ Docs just directly plot using matplotlib.

**Exogenous regressors:** ✅

**Hierarchical forecasting:** ✅

## Kats

**Code:**

**Documentation:**

**Active maintenance:**

**Baseline models:** 

**Model range:**

**Evaluation:**

**Cross-validation:**

**Prediction intervals:**

**Plotting:**

**Exogenous regressors:**

**Hierarchical forecasting:**

## Orbit

**Code:**

**Documentation:**

**Active maintenance:**

**Baseline models:** 

**Model range:**

**Evaluation:**

**Cross-validation:**

**Prediction intervals:**

**Plotting:**

**Exogenous regressors:**

**Hierarchical forecasting:**

## Merlion

**Code:**

**Documentation:**

**Active maintenance:**

**Baseline models:** 

**Model range:**

**Evaluation:**

**Cross-validation:**

**Prediction intervals:**

**Plotting:**

**Exogenous regressors:**

**Hierarchical forecasting:**

## NeuralProphet

**Code:**

**Documentation:**

**Active maintenance:**

**Baseline models:** 

**Model range:**

**Evaluation:**

**Cross-validation:**

**Prediction intervals:**

**Plotting:**

**Exogenous regressors:**

**Hierarchical forecasting:**

## TimesFM

**Code:**

**Documentation:**

**Active maintenance:**

**Baseline models:** 

**Model range:**

**Evaluation:**

**Cross-validation:**

**Prediction intervals:**

**Plotting:**

**Exogenous regressors:**

**Hierarchical forecasting:**

## GluonTS

**Code:**

**Documentation:**

**Active maintenance:**

**Baseline models:** 

**Model range:**

**Evaluation:**

**Cross-validation:**

**Prediction intervals:**

**Plotting:**

**Exogenous regressors:**

**Hierarchical forecasting:**

## PyTorch Forecasting

**Code:**

**Documentation:**

**Active maintenance:**

**Baseline models:** 

**Model range:**

**Evaluation:**

**Cross-validation:**

**Prediction intervals:**

**Plotting:**

**Exogenous regressors:**

**Hierarchical forecasting:**
