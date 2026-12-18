# Comparison of Python forecasting packages

## Summary

| Criteria | Prophet | statsmodels |
| - | - |
| Active maintenance | ⚠️ | ✅ |
| Baseline models | ❌ | ❌ |
| Model range | ❌ | ✅ |
| Evaluation | ⚠️ | ⚠️ |
| Cross-validation | ✅ | ❌ |
| Prediction intervals | ✅ | ✅ |
| Plotting | ✅ | ❌ |
| Exogenous regressors | ✅ | ✅ |
| Hierarchical forecasting | ❌ | ❌ |
| Documentation | ✅ | ✅ |

**Note:** A package may offer cross-validation, prediction intervals, plotting and evaluation for its own model/s. That is useful, but if it doesn't contain all the models needed (e.g., if it doesn't include baseline models), then you'll probably end up coding the cross-validation, plotting and evaluation yourself, so you have a consistent approach across all models. Therefore, it is useful to identify a package that has all the supported features and a wide range of models, including baseline models.

## Prophet

**Code:** <https://github.com/meta/prophet>

**Documentation:** <https://meta.github.io/prophet>

**Active maintenance:** ⚠️ Since 2026, Prophet has been in maintenance mode. "Only bug fixes, dependency bumps, and changes to the R package to meet parity with Python will be accepted. No new features are planned." [[source](https://github.com/meta/prophet)]

**Baseline models:** ❌ No baselines.

**Model range:** ❌ Just one model.

**Evaluation:** ⚠️ `prophet.diagnostics.performance_metrics` has MSE, RMSE, MAE, MAPE, MDAPE, SMAPE and coverage. [[source](https://meta.github.io/prophet/docs/diagnostics.html)] Does not have MASE, Winkler score.

**Cross-validation:** ✅ `prophet.diagnostics.cross_validation` [[source](https://meta.github.io/prophet/docs/diagnostics.html)]

**Prediction intervals:** ✅

**Plotting:** ✅ Prophet has strong built-in visualisation. Can plot forecast with prediction interval and trend changepoints. `plot_components` breaks the forecast into trend, seasonalities (yearly, weekly, daily) and holiday effects, which makes the model easy to interpret and explain. There are also interactive Plotly versions.

**Exogenous regressors:** ✅

**Hierarchical forecasting:** ❌

**Documentation:** ✅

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

**Documentation:** ✅

## pmdarima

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

**Documentation:**

## Nixtla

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

**Documentation:**

## sktime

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

**Documentation:**

## darts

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

**Documentation:**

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

**Documentation:**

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

**Documentation:**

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

**Documentation:**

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

**Documentation:**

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

**Documentation:**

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

**Documentation:**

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

**Documentation:**
