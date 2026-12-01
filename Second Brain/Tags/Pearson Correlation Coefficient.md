# [[Pearson Correlation Coefficient]]

The [[Pearson Correlation Coefficient]] ($r$ or $\rho$) is a dimensionless statistical metric that measures the strength and direction of the **linear relationship** between two continuous variables, bounded strictly within $[-1, +1]$.

## Core Formulations

* **Population Pearson Correlation ($\rho_{X,Y}$):** Defined as the [[Covariance]] of two random variables $X$ and $Y$ normalized by the product of their [[Standard Deviations]]:
  $$\rho_{X,Y} = \frac{\text{Cov}(X, Y)}{\sigma_X \sigma_Y} = \frac{\mathbb{E}\big[(X - \mu_X)(Y - \mu_Y)\big]}{\sigma_X \sigma_Y}$$
* **Sample Pearson Correlation ($r$):** Computed from $n$ paired observations $\{(x_i, y_i)\}_{i=1}^n$:
  $$r = \frac{\sum_{i=1}^{n} (x_i - \bar{x})(y_i - \bar{y})}{\sqrt{\sum_{i=1}^{n} (x_i - \bar{x})^2}\sqrt{\sum_{i=1}^{n} (y_i - \bar{y})^2}}$$
* **Geometric Interpretation:** Equivalent to the [[Cosine Similarity]] between mean-centered vectors $\tilde{x} = x - \bar{x}\mathbf{1}$ and $\tilde{y} = y - \bar{y}\mathbf{1}$:
  $$r = \cos\theta = \frac{\langle \tilde{x}, \tilde{y} \rangle}{\|\tilde{x}\|_2 \, \|\tilde{y}\|_2}$$

## Interpretation & Properties

* **Value Bounds ($-1 \le r \le 1$):** Follows directly from the [[Cauchy-Schwarz Inequality]].
  * **$r = +1$:** Perfect positive linear relationship ($Y = aX + b$ with $a > 0$).
  * **$r = 0$:** No linear correlation (variables are linearly orthogonal).
  * **$r = -1$:** Perfect negative linear relationship ($Y = aX + b$ with $a < 0$).
* **Affine Scale Invariance:** Unchanged under positive linear transformations ($aX + b$, $cY + d$ for $a, c > 0$); flips sign if one variable is negated.
* **Connection to [[Simple Linear Regression]]:** The square of the Pearson correlation equals the [[Coefficient of Determination]] ($R^2 = r^2$), representing the proportion of variance in $Y$ linearly explained by $X$, with slope $\hat{\beta}_1 = r \frac{s_y}{s_x}$.

## Hypothesis Testing

To test $H_0: \rho = 0$ against $H_1: \rho \neq 0$ under bivariate normality, compute the [[Student's t-Test]] statistic with $n - 2$ degrees of freedom:

$$t = \frac{r\sqrt{n - 2}}{\sqrt{1 - r^2}} \sim t_{n-2}$$

## Boundaries & Pitfalls

* **Linearity Only:** $r = 0$ does not imply statistical independence—strong non-linear relationships (e.g., $y = x^2$ symmetric around zero) can yield $r = 0$.
* **Outlier Sensitivity:** Because it relies on sample means and squared deviations, a single extreme outlier can severely distort $r$ (see [[Anscombe's Quartet]]).
* **Alternatives:** Use [[Spearman Rank Correlation]] ($\rho_s$) or [[Kendall's Tau]] ($\tau$) for monotonic non-linear relationships, ordinal data, or heavy-tailed distributions, and [[Mutual Information]] for general non-linear dependence.