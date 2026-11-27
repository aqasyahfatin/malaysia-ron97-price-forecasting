# Malaysia RON97 Fuel Price Forecasting
### Machine Learning vs. ARIMA Benchmark

Evaluating whether supervised machine learning can improve monthly RON97 petrol price forecasting in Malaysia compared with traditional time-series modelling.

## Key Results

**Best Model: Ridge Regression (Phase 2)**

| Evaluation Metric | ARIMA(1,1,1) | Ridge Regression (Phase 2) |
|---|---:|---:|
| RMSE | RM0.0654 | **RM0.0353** |
| MAE | 0.0468 | **RM0.0308** |
| R² | -1.0913 | **0.4619** |

<img width="669" height="195" alt="Screenshot 2026-11-27 at 5 32 36 PM" src="https://github.com/user-attachments/assets/9a3fd6a4-8686-4b24-b2c3-210ed746b158" />

Ridge Regression (Phase 2) achieved a lower RMSE than the ARIMA baseline, reducing prediction error by approximately **46.0%**. It also achieved a positive R², indicating better predictive performance than simply predicting the test-set mean.

**Evaluation setup:** 36 months for training and 9 months for testing, using a chronological 80/20 split.

![Model Benchmark Comparison](benchmark_comparison_all_models.png)

## 1. Business Problem & Context

RON97 petrol prices in Malaysia are influenced by international oil market movements and other economic factors. Price fluctuations create uncertainty for consumers and businesses that rely on fuel expenditure for budgeting and financial planning.

This project investigates whether machine learning models can provide more accurate monthly RON97 price forecasts than traditional statistical approaches.

The objective is to evaluate different forecasting approaches, identify useful predictive features and understand how additional fuel price information affects model performance.

## 2. Data & Preparation

The analysis uses Malaysian fuel price data covering January 2020 to January 2024.

**Target variable:** Next-month RON97 price.

**Data preparation:**
- Removed irrelevant columns and duplicate observations.
- Filtered the dataset to the January 2020 – January 2024 period.
- Converted weekly observations into monthly average prices.
- Created three historical RON97 lag features (`ron97_lag1`, `ron97_lag2`, `ron97_lag3`).
- Constructed a next-month RON97 prediction target.

**Data leakage control:**

An 80/20 chronological split was applied, using the first 36 months for training and the final 9 months for testing. This preserves the time order and avoids randomly mixing future observations into the training data.

## 3. Baseline & Evaluation

The research benchmark is based on Syakinah & Noreha (2025), *Forecasting The Price of Research Octane Number 97 (RON97) In Malaysia: A Box-Jenkins Approach*, which applied a univariate ARIMA(1,1,1) model.

Our project evaluates whether supervised machine learning models can improve upon this classical forecasting approach.

**Models evaluated:**
- ARIMA(1,1,1) — Research baseline
- Ridge Regression — Regularised linear regression
- Support Vector Regression (SVR) — Non-linear regression approach

**Evaluation metrics:**
- **RMSE:** Measures the magnitude of prediction errors, with greater penalties for larger errors.
- **MAE:** Measures the average absolute prediction error in RM per litre.
- **R²:** Measures how much variation in the target variable is explained by the model.

## 4. Model Iterations & Key Findings

The experiments were conducted in two phases.

### Phase 1 — Univariate Forecasting

Only historical RON97 prices and their lag features were used.

| Model | R² |
|---|---:|
| Ridge Regression | 0.4456 |
| Support Vector Regression | 0.2675 |

Ridge Regression achieved better predictive performance than SVR in the univariate experiment. The first lag feature (`ron97_lag1`) was the dominant predictor in the Ridge Regression model.

### Phase 2 — Multivariate Forecasting

RON95 and Diesel prices were introduced as additional predictors to investigate whether cross-fuel information could improve forecasting performance.

| Model | R² |
|---|---:|
| Ridge Regression | **0.4619** |
| Support Vector Regression | -2.1034 |

**Key observations:**

- **Ridge Regression improved:** Adding cross-fuel features increased R² from 0.4456 to 0.4619, suggesting that the additional variables provided some useful predictive information.
- **SVR performance deteriorated:** Its R² dropped from 0.2675 to -2.1034 after multivariate expansion.
- **Feature variability matters:** RON95 and Diesel contained zero or low-variance periods in the observation window. Such features provide limited additional information and may affect model performance, particularly when using non-linear methods.

These results demonstrate that increasing the number of input features does not necessarily improve forecasting accuracy. Feature selection and model suitability remain important considerations.

## 5. Where the Model Fails & Operational Considerations

Although Ridge Regression achieved the best results in this experiment, the model has limitations that should be considered before practical implementation.

**Model limitations:**
- The dataset contains only 45 monthly observations, restricting the amount of historical information available for learning.
- The models do not fully incorporate external factors such as international crude oil prices, exchange rates and global supply disruptions.
- Performance may change when market conditions shift beyond the patterns observed during training.
- The SVR multivariate experiment highlights the importance of checking feature variance and suitability before introducing additional predictors.

**Operational considerations:**
- Retrain the forecasting model periodically as new monthly fuel price observations become available.
- Monitor prediction errors to identify deteriorating model performance.
- Evaluate changes in feature distributions and market conditions before relying on existing predictions.
- Compare forecasts against updated baseline models before selecting a model for practical use.

The results should be treated as experimental forecasting estimates rather than guaranteed future fuel prices.

## Technologies Used

- Python
- Google Colab / Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- Statsmodels
- Matplotlib
- Seaborn

## References

Syakinah & Noreha (2025). *Forecasting The Price of Research Octane Number 97 (RON97) In Malaysia: A Box-Jenkins Approach*. Malaysian Journal of Industrial and Applied Mathematics (MJII), Volume 4, Issue 6.
