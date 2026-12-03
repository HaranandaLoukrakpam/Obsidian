# [[Linear Regression]]

[[Linear Regression]] is a foundational [[Supervised Learning]] and [[Statistical Modeling]] algorithm that models the linear relationship between a continuous scalar response variable $y \in \mathbb{R}$ and one or more explanatory input features $x \in \mathbb{R}^d$ by fitting an affine hyperplane that minimizes prediction error.

## Mathematical Formulation

* **Simple Linear Regression ($d = 1$):** Models $y$ as a linear function of a single predictor $x$:
  $$y_i = \beta_0 + \beta_1 x_i + \varepsilon_i$$
* **Multiple Linear Regression ($d \ge 1$):** In compact matrix notation across $n$ observations with design matrix $X \in \mathbb{R}^{n \times (d+1)}$ (prepended with a column of ones for the intercept $\beta_0$):
  $$y = X\beta + \varepsilon, \quad \hat{y} = X\hat{\beta}$$
  where $\beta = [\beta_0, \beta_1, \dots, \beta_d]^\top \in \mathbb{R}^{d+1}$ is the parameter vector and $\varepsilon \in \mathbb{R}^n$ is the residual error vector.

## Parameter Estimation Methods

* **[[Ordinary Least Squares]] (OLS — Residual Sum of Squares Minimization):**
  $$\hat{\beta}_{\text{OLS}} = \arg\min_{\beta \in \mathbb{R}^{d+1}} \|y - X\beta\|_2^2 = \arg\min_{\beta} \sum_{i=1}^{n} (y_i - x_i^\top \beta)^2$$
* **Closed-Form Analytical Solution ([[Normal Equations]]):** Setting $\nabla_\beta \|y - X\beta\|_2^2 = -2X^\top(y - X\beta) = 0$ yields:
  $$\hat{\beta}_{\text{OLS}} = (X^\top X)^{-1} X^\top y$$
  Requires $X^\top X$ to be invertible (full column rank); otherwise solved via [[Moore-Penrose Pseudoinverse]] ($X^+ y$) or [[QR Decomposition]].
* **Iterative Optimization ([[Gradient Descent]]):** Updates parameters iteratively when $d$ is large and matrix inversion ($\mathcal{O}(d^3)$) is computationally prohibitive:
  $$\beta^{(t+1)} = \beta^{(t)} - \alpha \frac{2}{n} X^\top \big(X\beta^{(t)} - y\big)$$
* **[[Maximum Likelihood Estimation]] (MLE):** Under Gaussian noise $\varepsilon_i \stackrel{\text{i.i.d.}}{\sim} \mathcal{N}(0, \sigma^2)$, maximizing the log-likelihood is mathematically identical to [[OLS]].

## Classical Assumptions ([[Gauss-Markov Theorem]])

Under the following assumptions, $\hat{\beta}_{\text{OLS}}$ is the **[[BLUE]]** (Best Linear Unbiased Estimator)—achieving the lowest variance among all linear unbiased estimators:

1. **Linearity in Parameters:** $\mathbb{E}[y \mid X] = X\beta$.
2. **Strict Exogeneity:** $\mathbb{E}[\varepsilon \mid X] = 0$ (no [[Omitted Variable Bias]] or [[Endogeneity]]).
3. **Full Rank (No Perfect [[Multicollinearity]]):** $\operatorname{rank}(X) = d + 1$.
4. **[[Homoskedasticity]]:** Constant error variance across all observations ($\text{Var}(\varepsilon_i \mid X) = \sigma^2$).
5. **No [[Autocorrelation]]:** Uncorrelated errors across observations ($\text{Cov}(\varepsilon_i, \varepsilon_j \mid X) = 0$ for $i \neq j$).
6. **Normality of Errors (for finite-sample inference):** $\varepsilon \sim \mathcal{N}(0, \sigma^2 I)$, enabling exact [[Student's t-Test]] and [[F-Test]] hypothesis testing.

## Regularized Extensions

When features exhibit high [[Multicollinearity]] or $d \approx n$, penalty terms constrain coefficient magnitudes to reduce variance:

* **[[Ridge Regression]] ($L_2$ Penalty):** Shrinks coefficients smoothly toward zero and guarantees invertibility of $(X^\top X + \lambda I)$:
  $$\hat{\beta}_{\text{Ridge}} = \arg\min_{\beta} \|y - X\beta\|_2^2 + \lambda \|\beta\|_2^2 = (X^\top X + \lambda I)^{-1} X^\top y$$
* **[[Lasso Regression]] ($L_1$ Penalty):** Induces exact sparsity ($\hat{\beta}_j = 0$) for automatic [[Feature Selection]]:
  $$\hat{\beta}_{\text{Lasso}} = \arg\min_{\beta} \|y - X\beta\|_2^2 + \lambda \|\beta\|_1$$
* **[[Elastic Net]]:** Combines both penalties ($\lambda_1 \|\beta\|_1 + \lambda_2 \|\beta\|_2^2$) to select correlated feature groups.

## Evaluation Metrics

* **[[Mean Squared Error]] (MSE) & [[Root Mean Squared Error]] (RMSE):**
  $$\text{RMSE} = \sqrt{\frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)^2}$$
* **[[Mean Absolute Error]] (MAE):** $\frac{1}{n} \sum_{i=1}^{n} |y_i - \hat{y}_i|$ (robust to outliers).
* **[[Coefficient of Determination]] ($R^2$) & [[Adjusted R-Squared]]:**
  $$R^2 = 1 - \frac{\sum_{i=1}^{n} (y_i - \hat{y}_i)^2}{\sum_{i=1}^{n} (y_i - \bar{y})^2}, \quad R^2_{\text{adj}} = 1 - \frac{(1 - R^2)(n - 1)}{n - d - 1}$$

## Standard Tooling

* **Python Ecosystem:** [[Scikit-learn]] (`LinearRegression`, `Ridge`, `Lasso`, `ElasticNet`), [[Statsmodels]] (`OLS` for full statistical inference tables), [[NumPy]] (`np.linalg.lstsq`).

## Boundaries

* **[[Linear Regression]] vs. [[Logistic Regression]]:** Despite its name, [[Logistic Regression]] is a [[Classification]] algorithm that passes a linear predictor through a [[Sigmoid Function]] to bound probabilities within $(0, 1)$, whereas [[Linear Regression]] predicts unbounded continuous real values $y \in (-\infty, +\infty)$.
* **Limitations:** Highly sensitive to [[Outliers]] due to squared residual penalties (mitigated by [[Huber Regression]] or [[RANSAC]]), cannot capture non-linear relationships without explicit [[Polynomial Features]] or [[Spline Regression]], and degrades under severe [[Multicollinearity]].