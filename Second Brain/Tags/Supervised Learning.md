# [[Supervised Learning]]

[[Supervised Learning]] is a [[Machine Learning]] paradigm in which an algorithm learns a predictive mapping function $f: \mathcal{X} \rightarrow \mathcal{Y}$ from a labeled dataset of input-output pairs $\mathcal{D} = \{(x_i, y_i)\}_{i=1}^n$, enabling accurate generalization to previously unseen inputs.

## Core Formulations

* **Empirical Risk Minimization (ERM):** Estimates optimal model parameters $\hat{\theta}$ by minimizing an average [[Loss Function]] $\mathcal{L}$ across the training dataset, stabilized by a [[Regularization]] penalty $\Omega(\theta)$:
  $$\hat{\theta} = \arg\min_{\theta \in \Theta} \frac{1}{n} \sum_{i=1}^{n} \mathcal{L}\big(f(x_i; \theta), y_i\big) + \lambda \Omega(\theta)$$
* **[[Mean Squared Error]] (MSE — Standard Regression Loss):**
  $$\mathcal{L}_{\text{MSE}}(y, \hat{y}) = \frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)^2$$
* **[[Binary Cross-Entropy]] (Log-Loss — Standard Classification Loss):**
  $$\mathcal{L}_{\text{BCE}}(y, \hat{p}) = -\frac{1}{n} \sum_{i=1}^{n} \Big[ y_i \log(\hat{p}_i) + (1 - y_i) \log(1 - \hat{p}_i) \Big]$$
* **[[Bias-Variance Tradeoff]] Decomposition:** Expected out-of-sample squared error decomposes into reducible bias, reducible variance, and irreducible noise $\sigma_\varepsilon^2$:
  $$\mathbb{E}\big[(y - \hat{f}(x))^2\big] = \Big(\text{Bias}\big[\hat{f}(x)\big]\Big)^2 + \text{Var}\big(\hat{f}(x)\big) + \sigma_\varepsilon^2$$

## Primary Task Paradigms

* **[[Classification]]:** Predicts discrete categorical class labels $y \in \{1, 2, \dots, K\}$ or calibrated class probabilities:
  * **[[Binary Classification]]:** Two mutually exclusive outcomes (e.g., spam vs. non-spam, fraud detection).
  * **[[Multi-Class Classification]]:** Exactly one label chosen from $K > 2$ classes (e.g., digit recognition).
  * **[[Multi-Label Classification]]:** Multiple non-exclusive labels assigned simultaneously to a single instance (e.g., document tagging).
* **[[Regression Analysis]]:** Predicts continuous real-valued quantities $y \in \mathbb{R}$ (e.g., housing prices, demand forecasting, sensor calibration).
* **[[Ordinal Regression]] & [[Structured Prediction]]:** Predicts ordered discrete ranks or structured outputs such as sequences, trees, and bounding boxes (e.g., [[Named Entity Recognition]], [[Object Detection]]).

## Representative Algorithms

* **Linear & Generalized Linear Models:** [[Linear Regression]], [[Ridge Regression]], [[Lasso Regression]], [[Logistic Regression]], [[Support Vector Machines]] (SVM).
* **Tree-Based & Ensemble Methods:** [[Decision Trees]] ([[CART]]), [[Random Forest]], [[Gradient Boosting]], [[XGBoost]], [[LightGBM]], [[CatBoost]].
* **Instance-Based & Probabilistic Models:** [[K-Nearest Neighbors]] (KNN), [[Naive Bayes]], [[Gaussian Processes]].
* **[[Neural Networks]] & [[Deep Learning]]:** [[Multilayer Perceptrons]] (MLP), [[Convolutional Neural Networks]] (CNN), [[Transformers]].

## Training & Evaluation Pipeline

1. **[[Data Splitting]]:** Partitioning labeled records into **Training**, **Validation**, and **Test** sets (or applying [[K-Fold Cross-Validation]]) to prevent [[Data Leakage]].
2. **[[Feature Engineering]] & [[Feature Scaling]]:** Applying standardization, one-hot encoding, and imputation strictly fitted on training folds.
3. **[[Optimization]]:** Fitting parameters via closed-form normal equations, [[Gradient Descent]], [[Adam]], or greedy split search.
4. **[[Model Evaluation]]:**
   * **Regression Metrics:** [[RMSE]], [[MAE]], [[Coefficient of Determination]] ($R^2$).
   * **Classification Metrics:** [[Accuracy]], [[Precision]], [[Recall]], [[F1 Score]], [[ROC-AUC]], [[Log-Loss]].

## Standard Tooling

* **Tabular & Classical ML:** [[Scikit-learn]], [[XGBoost]], [[LightGBM]], [[CatBoost]], [[Statsmodels]].
* **Deep Learning:** [[PyTorch]], [[TensorFlow]], [[Keras]], [[JAX]].

## Boundaries

* **[[Supervised Learning]] vs. [[Unsupervised Learning]]:** [[Supervised Learning]] requires explicit ground-truth target labels ($y_i$) to optimize prediction error, whereas [[Unsupervised Learning]] discovers latent structure (e.g., [[Clustering]], [[Dimensionality Reduction]]) from unlabeled inputs ($x_i$) alone.
* **[[Supervised Learning]] vs. [[Semi-Supervised Learning]] & [[Self-Supervised Learning]]:** [[Semi-Supervised Learning]] combines a small labeled set with a large unlabeled pool, while [[Self-Supervised Learning]] generates supervisory signals automatically from the input structure itself (e.g., masked token prediction).
* **Limitations:** Constrained by the high financial and labor cost of manual data annotation, vulnerability to [[Label Noise]], and performance degradation under [[Distributional Shift]] or [[Overfitting]].