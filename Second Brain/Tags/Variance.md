# [[Variance]]

[[Variance]] ($\sigma^2$ or $s^2$) is a fundamental statistical measure of dispersion that quantifies the expected squared deviation of a [[Random Variable]] or observed dataset from its [[Mean]], capturing how widely values are spread out around their center.

## Core Formulations

* **Population Variance ($\sigma^2$):** For a finite population of size $N$ with population mean $\mu$:
  $$\sigma^2 = \frac{1}{N} \sum_{i=1}^{N} (x_i - \mu)^2$$
* **Sample Variance ($s^2$):** For a sample of size $n$ with sample mean $\bar{x}$, applying [[Bessel's Correction]] ($n - 1$) to eliminate downward estimation bias:
  $$s^2 = \frac{1}{n - 1} \sum_{i=1}^{n} (x_i - \bar{x})^2$$
* **Theoretical Variance of a [[Random Variable]] ($X$):**
  $$\text{Var}(X) = \mathbb{E}\big[(X - \mathbb{E}[X])^2\big] = \mathbb{E}[X^2] - \big(\mathbb{E}[X]\big)^2$$
  * **Discrete Case:** $\text{Var}(X) = \sum_{i} (x_i - \mu)^2 P(X = x_i)$
  * **Continuous Case:** $\text{Var}(X) = \int_{-\infty}^{\infty} (x - \mu)^2 f(x)\,dx$

## Key Algebraic Properties

* **Non-Negativity:** $\text{Var}(X) \ge 0$, with $\text{Var}(X) = 0$ if and only if $X$ is a constant almost surely.
* **Location Invariance:** Adding a constant $c$ shifts the distribution without changing its spread:
  $$\text{Var}(X + c) = \text{Var}(X)$$
* **Quadratic Scaling:** Multiplying by a constant $a$ scales variance by $a^2$:
  $$\text{Var}(aX + b) = a^2 \text{Var}(X)$$
* **Linear Combination of Random Variables:**
  $$\text{Var}(aX + bY) = a^2 \text{Var}(X) + b^2 \text{Var}(Y) + 2ab\,\text{Cov}(X, Y)$$
  If $X$ and $Y$ are independent ($\text{Cov}(X, Y) = 0$), variances add directly:
  $$\text{Var}(X \pm Y) = \text{Var}(X) + \text{Var}(Y)$$

## Role in Machine Learning & Statistics

* **[[Standard Deviation]] ($\sigma$):** Defined as $\sigma = \sqrt{\text{Var}(X)}$, restoring the original measurement units of the data.
* **[[Covariance]] & [[Correlation]]:** [[Variance]] is the diagonal self-covariance of a variable ($\text{Var}(X) = \text{Cov}(X, X)$) and forms the diagonal of a [[Covariance Matrix]] $\Sigma$.
* **[[Bias-Variance Tradeoff]]:** Measures a model's sensitivity to fluctuations in the training set; high-variance models memorize noise and suffer from [[Overfitting]].
* **[[ANOVA]] & [[Principal Component Analysis]] (PCA):** [[ANOVA]] partitions total variance into explained and residual components ($F$-test), while [[PCA]] identifies orthogonal axes that maximize retained data variance.

## Boundaries

* **Sensitivity to Outliers:** Squaring deviations amplifies extreme values disproportionately; for heavy-tailed or skewed distributions, use [[Interquartile Range]] (IQR) or [[Median Absolute Deviation]] (MAD).
* **Undefined Moments:** Certain heavy-tailed distributions (such as the [[Cauchy Distribution]]) have infinite or undefined variance.