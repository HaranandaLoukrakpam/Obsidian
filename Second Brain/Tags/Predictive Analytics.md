# [[Predictive Analytics]]

[[Predictive Analytics]] is the third stage of the [[Data Analytics]] maturity model that applies [[Statistical Modeling]], [[Machine Learning]], and [[Data Mining]] to historical and real-time [[Data]] to forecast **what is likely to happen** in the future or infer unknown outcomes for unseen observations.

## Core Techniques

* **[[Regression Analysis]]:** Predicts continuous numerical outcomes (e.g., demand, revenue, latency) using [[Linear Regression]], [[Ridge Regression]], [[Lasso Regression]], and [[Gradient Boosting]] regressors.
* **[[Classification]]:** Assigns categorical class labels or probability scores (e.g., customer churn, fraud detection, credit default) via [[Logistic Regression]], [[Random Forest]], [[XGBoost]], and [[Support Vector Machines]].
* **[[Time Series Forecasting]]:** Models temporal dependencies, trend, and seasonality using [[ARIMA]], [[SARIMA]], [[Exponential Smoothing]] (Holt-Winters), [[Prophet]], and sequence neural networks ([[LSTM]], [[Transformers]]).
* **[[Survival Analysis]]:** Estimates time-to-event distributions (e.g., equipment failure, subscription cancellation) under censored observations using [[Kaplan-Meier Estimator]] and [[Cox Proportional Hazards Model]].
* **[[Propensity Modeling]] & [[Risk Scoring]]:** Ranks entities by the estimated probability of executing a target behavior or incurring an adverse event.

## Foundational Formulations

* **General Predictive Mapping:** Estimates an expected target conditional on input features $x \in \mathbb{R}^d$:
  $$\hat{y} = \mathbb{E}[Y \mid X = x] = f(x; \hat{\theta})$$
* **[[Ordinary Least Squares]] (Linear Predictor):**
  $$\hat{y} = \beta_0 + \sum_{j=1}^d \beta_j x_j = x^\top \hat{\beta}$$
* **[[Logistic Regression]] (Binary Probability):**
  $$P(Y = 1 \mid X = x) = \sigma(x^\top \hat{\beta}) = \frac{1}{1 + e^{-x^\top \hat{\beta}}}$$
* **[[Root Mean Squared Error]] (RMSE — Forecasting Accuracy):**
  $$\text{RMSE} = \sqrt{\frac{1}{n} \sum_{i=1}^n (y_i - \hat{y}_i)^2}$$
* **[[Brier Score]] (Probability Calibration):**
  $$\text{BS} = \frac{1}{n} \sum_{i=1}^n (\hat{p}_i - y_i)^2$$

## Workflow & Validation

1. **[[Feature Engineering]] & [[Data Splitting]]:** Construct lag features, rolling aggregations, and domain encodings; partition data chronologically ([[Time Series Split]]) or via [[Stratified K-Fold Cross-Validation]] to prevent [[Data Leakage]].
2. **[[Model Training]] & [[Hyperparameter Tuning]]:** Fit candidate models and optimize parameters via [[GridSearchCV]] or [[Bayesian Optimization]].
3. **[[Model Evaluation]] & [[Calibration]]:** Assess out-of-sample generalization using [[ROC-AUC]], [[Precision-Recall AUC]], [[MAE]], or [[MAPE]].
4. **[[Deployment]] & [[Drift Monitoring]]:** Serve predictions via batch scoring or low-latency REST APIs while monitoring [[Data Drift]] and [[Concept Drift]].

## Standard Tooling

* **Python Ecosystem:** [[Scikit-learn]], [[XGBoost]], [[LightGBM]], [[CatBoost]], [[Statsmodels]], [[PyTorch]].
* **Enterprise & Cloud Platforms:** [[Databricks]], [[Snowflake ML]], [[Amazon SageMaker]], [[Google Cloud Vertex AI]].

## Boundaries

* **Predictive vs. [[Prescriptive Analytics]]:** [[Predictive Analytics]] estimates *what will happen* under existing conditions (e.g., predicting a 78% churn probability); [[Prescriptive Analytics]] determines *what action to take* to optimize the outcome (e.g., selecting the optimal retention discount under budget constraints).
* **Limitations:** Relies on the assumption that historical statistical patterns persist into the future; vulnerable to structural breaks, [[Extrapolation]] errors, and confounding biases without [[Causal Inference]].