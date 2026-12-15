# M5 Forecasting - Accuracy

Notebooks for the [M5 Forecasting - Accuracy](https://www.kaggle.com/competitions/m5-forecasting-accuracy) Kaggle
competition: forecasting 28 days of unit sales for 30,490 Walmart item / store series, using sales, sell price and
calendar data.

Notebooks are numbered by stage: exploration (1.x), baselines (2.x - 3.x) and gradient boosted models (4.x - 5.x).
Notebooks with a `_kaggle` suffix are the versions that run on Kaggle (Kaggle input / output paths, lower memory use).
Submissions are logged in [SUBMISSIONS.md](SUBMISSIONS.md).

## Setup

Dependencies are managed with [uv](https://docs.astral.sh/uv/) (see [pyproject.toml](pyproject.toml)):

```bash
uv sync
```

Place the competition files in `data/raw/`. The feature engineering notebook writes `data/m5-acc-features-df.pq`,
which the model notebooks in sections 4 and 5 read.

## Notebooks

### 1. Exploration and feature engineering

| Notebook                                                                     | Description                                                                                                                                                                                                                    |
| ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [1.0_eda.ipynb](1.0_eda.ipynb)                                               | Exploratory analysis: sales per store / department, zero-sale periods, weekday and monthly seasonality, and missing prices (including when items enter and leave the assortment).                                              |
| [1.1_distribution_analysis.ipynb](1.1_distribution_analysis.ipynb)           | Checks whether a Poisson distribution is a sensible choice for daily sales: marginal and conditional dispersion, zero-inflation relative to Poisson and negative binomial fits, and an estimate of the Tweedie variance power. |
| [1.1_feature_engineering.ipynb](1.1_feature_engineering.ipynb)               | Builds the feature dataframe (lagged / rolling sales and price features, event, calendar and election (SNAP) features) and writes it to `data/m5-acc-features-df.pq`.                                                          |
| [1.1_feature_engineering_kaggle.ipynb](1.1_feature_engineering_kaggle.ipynb) | Kaggle version of the feature engineering notebook, with memory optimisations.                                                                                                                                                 |

### 2. - 3. Statistical baselines

| Notebook                                                             | Description                                                                                                                                                        |
| -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [2.0_ets_baseline.ipynb](2.0_ets_baseline.ipynb)                     | Per-series ETS baseline (statsmodels, additive error and weekly seasonality) with a Box-Cox scaler helper; forecasts are written to a submission file.             |
| [3.0_statsforecast_baseline.ipynb](3.0_statsforecast_baseline.ipynb) | Baselines from Nixtla's `statsforecast` (Naive, HistoricAverage, AutoARIMA, AutoETS) on a sample of series, with forecast plots and one submission file per model. |

### 4. scikit-learn gradient boosting

| Notebook                                                               | Description                                                                                                                                                        |
| ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [4.0_sklearn_histgrad.ipynb](4.0_sklearn_histgrad.ipynb)               | Global `HistGradientBoostingRegressor` trained on the engineered features (`item_id` target encoded), with a recursive 28 day forecast. Local development version. |
| [4.0_sklearn_histgrad_kaggle.ipynb](4.0_sklearn_histgrad_kaggle.ipynb) | Kaggle version using Poisson loss, in-place target encoding and explicit memory clean-up.                                                                          |

### 5. LightGBM

| Notebook                                                                                           | Description                                                                                                                                                         |
| -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [5.0_lightgbm.ipynb](5.0_lightgbm.ipynb)                                                           | Single global LightGBM model (Poisson objective) with early stopping on the last 28 days and a recursive 28 day forecast. Local development version.                |
| [5.0_lightgbm_kaggle.ipynb](5.0_lightgbm_kaggle.ipynb)                                             | Kaggle version of the global model, with target encoding, memory optimisations and a configurable objective (Tweedie / Poisson).                                    |
| [5.1_lightgbm_store_level_recursive_kaggle.ipynb](5.1_lightgbm_store_level_recursive_kaggle.ipynb) | One LightGBM model per store using sales lags shorter than the horizon; the forecast is **recursive**, feeding each day's prediction back in as sales history.      |
| [5.2_lightgbm_store_level_direct_kaggle.ipynb](5.2_lightgbm_store_level_direct_kaggle.ipynb)       | One LightGBM model per store using only **direct** features (sales lags of at least 28 days), so a single pass predicts all 28 days. Validates on the last 28 days. |

## Other

- `results/` - plots and forecasts written by the notebooks (`eda/`, `ets/`, `nixtla/`).
