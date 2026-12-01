# [[Analytical Modeling]]

[[Analytical Modeling]] is the use of closed-form mathematical equations, logical rules, and statistical formulations to describe, explain, and predict the behavior of a physical, economic, or data-generating system without relying purely on empirical trial-and-error or numerical simulation.

## Core Formulations

An analytical model maps input variables $x \in \mathbb{R}^d$ and structural parameters $\theta$ to an output state $y$ via an explicit functional relationship:

$$y = f(x; \theta) + \varepsilon$$

* **[[Deterministic Model]]:** Produces identical outputs for a given initial state and parameter set ($\varepsilon = 0$), governed by algebraic or [[Differential Equations]]:
  $$\frac{dy}{dt} = g(y, t; \theta)$$
* **[[Stochastic Model]] / [[Statistical Model]]:** Incorporates random variables and probability distributions ($\varepsilon \sim \mathcal{D}$) to quantify uncertainty, noise, and variance across outcomes.

## Primary Modeling Paradigms

* **[[Mechanistic Modeling]] (First-Principles):** Derives equations directly from domain laws (e.g., [[Conservation of Mass]], [[Newton's Laws of Motion]], queuing theory) where every parameter holds physical or economic meaning.
* **[[Empirical Modeling]] (Data-Driven):** Estimates functional relationships directly from observed historical data using [[Regression Analysis]], [[Time Series Analysis]], and [[Machine Learning]].
* **[[Prescriptive Modeling]] & [[Mathematical Optimization]]:** Combines predictive equations with an [[Objective Function]] and constraints to select optimal decisions via [[Linear Programming]] or [[Convex Optimization]]:
  $$\min_{x} f_0(x) \quad \text{subject to } g_i(x) \le 0, \; h_j(x) = 0$$

## Modeling Lifecycle

1. **[[Problem Formulation]]:** Define system boundaries, [[Decision Variables]], state variables, and simplifying assumptions.
2. **[[Model Specification]]:** Construct the governing equations or statistical structure.
3. **[[Parameter Estimation]] & [[Calibration]]:** Fit unknown parameters $\theta$ to historical observations using [[Maximum Likelihood Estimation]] (MLE) or [[Ordinary Least Squares]] (OLS).
4. **[[Model Validation]] & [[Sensitivity Analysis]]:** Test out-of-sample accuracy and measure how perturbations in input assumptions propagate to output predictions.

## Boundaries

* **Analytical vs. [[Numerical Simulation]]:** [[Analytical Modeling]] yields exact, closed-form mathematical solutions (fast to evaluate and directly interpretable), whereas [[Numerical Simulation]] (e.g., [[Monte Carlo Simulation]], [[Finite Element Analysis]]) approximates behavior iteratively when systems are too complex or non-linear to solve in closed form.