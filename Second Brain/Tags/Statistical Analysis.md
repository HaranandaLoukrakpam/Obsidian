# [[Statistical Analysis]]

[[Statistical Analysis]] is the scientific discipline of collecting, exploring, modeling, and interpreting data to uncover underlying patterns, quantify uncertainty, and support data-driven decisions using [[Probability Theory]].

## Core Branches

* **[[Descriptive Statistics]]:** Summarizes and visualizes observed sample properties without generalizing beyond the dataset.
  * **Central Tendency:** [[Mean]] ($\mu$), [[Median]], and [[Mode]].
  * **Dispersion:** [[Variance]] ($\sigma^2$), [[Standard Deviation]] ($\sigma$), and [[Interquartile Range]] (IQR).
  * **Shape:** [[Skewness]] (asymmetry) and [[Kurtosis]] (tail heaviness).
* **[[Inferential Statistics]]:** Draws conclusions about an unobservable [[Population]] from a representative [[Sample]] using [[Sampling Distributions]] and estimation theory.
  * **[[Point Estimation]] & [[Confidence Intervals]]:** Estimates unknown parameters ($\theta$) alongside plausible error bounds.
  * **[[Hypothesis Testing]]:** Evaluates a [[Null Hypothesis]] ($H_0$) against an [[Alternative Hypothesis]] ($H_1$) using a [[Test Statistic]] and [[P-Value]] relative to a significance threshold ($\alpha$).

## Foundational Formulations

* **Sample Variance ($s^2$):** Uses [[Bessel's Correction]] ($n - 1$) for an unbiased population variance estimate:
  $$s^2 = \frac{1}{n - 1} \sum_{i=1}^n (x_i - \bar{x})^2$$
* **Standard Error of the Mean ([[SEM]]):** Quantifies sample mean variability across repeated samples:
  $$\text{SE} = \frac{s}{\sqrt{n}}$$
* **[[Bayes' Theorem]]:** Updates the posterior probability of a hypothesis given observed evidence:
  $$P(A \mid B) = \frac{P(B \mid A)P(A)}{P(B)}$$
* **[[Pearson Correlation Coefficient]] ($r$):** Measures linear association between two continuous variables in $[-1, 1]$:
  $$r = \frac{\sum_{i=1}^n (x_i - \bar{x})(y_i - \bar{y})}{\sqrt{\sum_{i=1}^n (x_i - \bar{x})^2}\sqrt{\sum_{i=1}^n (y_i - \bar{y})^2}}$$

## Common Methods & Tests

* **Parametric Tests:** Assume underlying [[Normal Distribution]] properties—includes [[Student's t-Test]], [[ANOVA]] (Analysis of Variance), and [[Linear Regression]].
* **Non-Parametric Tests:** Distribution-free methods operating on ranks—includes [[Mann-Whitney U Test]], [[Wilcoxon Signed-Rank Test]], and [[Kruskal-Wallis Test]].
* **Categorical Association:** [[Chi-Square Test]] ($\chi^2$) and [[Fisher's Exact Test]] for contingency tables.
* **[[Bayesian Inference]]:** Treats model parameters as probability distributions rather than fixed constants, combining [[Prior Distributions]] with [[Likelihood Functions]] via [[Markov Chain Monte Carlo]] (MCMC).

## Boundaries & Pitfalls

* **[[Correlation vs. Causation]]:** Statistical association alone cannot establish causal direction without [[Randomized Controlled Trials]] (RCTs) or [[Causal Inference]] frameworks.
* **[[P-Hacking]] & [[Multiple Comparisons]]:** Running repeated tests inflates [[Type I Error]] (false positives), requiring adjustments such as [[Bonferroni Correction]] or [[False Discovery Rate]] (FDR).
* **Ecosystem:** Implemented in [[Python]] via [[SciPy]] (`scipy.stats`), [[Statsmodels]], [[Pandas]], and [[PyMC]], or natively in [[R]].