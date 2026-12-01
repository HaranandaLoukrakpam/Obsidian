# [[Probability]]

[[Probability]] is a branch of [[Mathematics]] that quantifies the likelihood of uncertain events occurring, assigning each event in a [[Sample Space]] a real number strictly bounded within $[0, 1]$ and forming the theoretical foundation for [[Statistics]], [[Information Theory]], and [[Machine Learning]].

## Axiomatic Foundation ([[Kolmogorov Axioms]])

Given a [[Sample Space]] $\Omega$ of all possible outcomes, an [[Event Space]] $\mathcal{F}$ (a $\sigma$-algebra of subsets of $\Omega$), and a probability measure $P: \mathcal{F} \rightarrow \mathbb{R}$:

1. **Non-Negativity:** For every event $A \in \mathcal{F}$,
   $$P(A) \ge 0$$
2. **Normalization:** The probability of the entire sample space is unity:
   $$P(\Omega) = 1$$
3. **Countable Additivity ([[Sigma-Additivity]]):** For any countable sequence of pairwise disjoint events $A_1, A_2, \dots \in \mathcal{F}$ ($A_i \cap A_j = \emptyset$ for $i \neq j$):
   $$P\left(\bigcup_{i=1}^{\infty} A_i\right) = \sum_{i=1}^{\infty} P(A_i)$$

## Foundational Rules & Formulations

* **Complement Rule:**
  $$P(A^c) = 1 - P(A)$$
* **Addition Rule ([[Inclusion-Exclusion Principle]]):**
  $$P(A \cup B) = P(A) + P(B) - P(A \cap B)$$
* **[[Conditional Probability]]:** The probability of event $A$ occurring given that event $B$ has occurred ($P(B) > 0$):
  $$P(A \mid B) = \frac{P(A \cap B)}{P(B)}$$
* **[[Statistical Independence]]:** Events $A$ and $B$ are independent if knowing one occurred provides no information about the other:
  $$P(A \cap B) = P(A)P(B) \iff P(A \mid B) = P(A)$$
* **[[Law of Total Probability]]:** For a partition $\{B_1, B_2, \dots, B_n\}$ of $\Omega$:
  $$P(A) = \sum_{i=1}^{n} P(A \mid B_i)P(B_i)$$
* **[[Bayes' Theorem]]:** Reverses conditional probabilities to update beliefs given observed evidence:
  $$P(B_k \mid A) = \frac{P(A \mid B_k)P(B_k)}{\sum_{i=1}^{n} P(A \mid B_i)P(B_i)}$$

## Random Variables & Distributions

A [[Random Variable]] $X: \Omega \rightarrow \mathbb{R}$ maps experimental outcomes to numerical values:

* **[[Discrete Random Variable]]:** Takes countable values; characterized by a [[Probability Mass Function]] (PMF) $p_X(x) = P(X = x)$ with $\sum_x p_X(x) = 1$ (e.g., [[Bernoulli Distribution]], [[Binomial Distribution]], [[Poisson Distribution]]).
* **[[Continuous Random Variable]]:** Takes uncountable real values; characterized by a [[Probability Density Function]] (PDF) $f_X(x) \ge 0$ such that:
  $$P(a \le X \le b) = \int_{a}^{b} f_X(x)\,dx, \quad \int_{-\infty}^{\infty} f_X(x)\,dx = 1$$
  (e.g., [[Normal Distribution]], [[Exponential Distribution]], [[Uniform Distribution]]).
* **[[Cumulative Distribution Function]] (CDF):** Unified representation for all random variables:
  $$F_X(x) = P(X \le x)$$
* **[[Expected Value]] & [[Variance]]:**
  $$\mathbb{E}[X] = \int_{-\infty}^{\infty} x f_X(x)\,dx, \quad \text{Var}(X) = \mathbb{E}\big[(X - \mathbb{E}[X])^2\big]$$

## Fundamental Limit Theorems

* **[[Law of Large Numbers]] (LLN):** The sample average $\bar{X}_n = \frac{1}{n}\sum_{i=1}^n X_i$ converges to the true expected value $\mu$ as $n \rightarrow \infty$.
* **[[Central Limit Theorem]] (CLT):** The standardized sum of $n$ independent and identically distributed ([[i.i.d.]]) random variables with finite mean $\mu$ and variance $\sigma^2$ converges in distribution to a [[Standard Normal Distribution]]:
  $$\frac{\bar{X}_n - \mu}{\sigma / \sqrt{n}} \xrightarrow{d} \mathcal{N}(0, 1)$$

## Boundaries & Interpretations

* **[[Frequentist Probability]] vs. [[Bayesian Probability]]:** Frequentism defines probability as the long-run relative frequency of an event across infinite repeated trials; Bayesianism interprets probability as a rational degree of belief updated via [[Bayes' Theorem]].
* **[[Probability Theory]] vs. [[Statistics]]:** [[Probability Theory]] deduces the likelihood of future sample outcomes from a known data-generating model, whereas [[Statistics]] infers the unknown underlying model from observed data.