# [[Explanatory Modeling]]

[[Explanatory Modeling]] is the application of statistical and causal models to test theoretical hypotheses, identify underlying mechanisms, and quantify the structural relationships between explanatory variables ($X$) and an outcome variable ($Y$).

## Core Objective & Formulation

Unlike predictive models that optimize raw out-of-sample forecast accuracy, [[Explanatory Modeling]] seeks to recover the true data-generating structure $f$ and obtain unbiased, consistent estimates of structural parameters $\beta$:

$$Y = f(X; \beta) + \varepsilon, \quad \mathbb{E}[\varepsilon \mid X] = 0$$

* **Structural Interpretation:** Each parameter $\beta_j$ quantifies the isolated ceteris paribus effect of a unit change in $X_j$ on $Y$:
  $$\beta_j = \frac{\partial \mathbb{E}[Y \mid X]}{\partial X_j}$$
* **[[Causal Inference]] Potential Outcomes ([[Rubin Causal Model]]):** Measures the [[Average Treatment Effect]] (ATE) of an intervention $T \in \{0, 1\}$:
  $$\text{ATE} = \mathbb{E}[Y(1) - Y(0)]$$

## Primary Methodologies

* **[[Econometrics]] & Classical [[Regression Analysis]]:** Uses [[Ordinary Least Squares]] (OLS), [[Generalized Linear Models]] (GLMs), and [[Logistic Regression]] to estimate effect sizes, [[Standard Errors]], [[Confidence Intervals]], and [[P-Values]].
* **[[Experimental Design]]:** Employs [[Randomized Controlled Trials]] (RCTs) and [[A/B Testing]] to balance observed and unobserved confounders across treatment and control groups.
* **[[Quasi-Experimental Methods]]:** Isolates causal effects from observational data when randomization is infeasible:
  * **[[Difference-in-Differences]] (DiD):** Compares longitudinal outcome changes between treatment and control groups before and after an intervention.
  * **[[Instrumental Variables]] (IV) & [[Two-Stage Least Squares]] (2SLS):** Uses an exogenous instrument $Z$ affecting $X$ but not directly affecting $Y$ to eliminate [[Endogeneity]].
  * **[[Regression Discontinuity Design]] (RDD):** Exploits sharp treatment assignment cutoffs around a continuous running variable.
  * **[[Propensity Score Matching]] (PSM):** Balances covariates by matching treated and untreated units with similar treatment probabilities $P(T = 1 \mid X)$.
* **[[Structural Equation Modeling]] (SEM) & [[Directed Acyclic Graphs]] (DAGs):** Maps multi-stage causal pathways, mediators, and latent variables using [[Pearl's Do-Calculus]].

## Model Diagnostics & Threats to Validity

* **[[Omitted Variable Bias]] (OVB):** Occurs when a confounding variable correlated with both $X$ and $Y$ is excluded from the model, biasing $\hat{\beta}$:
  $$\mathbb{E}[\hat{\beta}_1] = \beta_1 + \beta_2 \frac{\text{Cov}(X_1, X_2)}{\text{Var}(X_1)}$$
* **[[Multicollinearity]]:** High linear correlation among predictors inflates parameter variance (diagnosed via [[Variance Inflation Factor]] / VIF), obscuring individual coefficient significance.
* **[[Heteroskedasticity]] & [[Autocorrelation]]:** Violates spherical error assumptions, requiring [[Huber-White Robust Standard Errors]] or [[Newey-West Standard Errors]] for valid inference.
* **[[Reverse Causality]] & [[Selection Bias]]:** Distorts parameter estimates when $Y$ influences $X$ or when sample inclusion depends on the outcome.

## Standard Tooling

* **Statistical & Econometric Libraries:** [[Statsmodels]] (`OLS`, `GLM`, `IV2SLS`), [[LinearModels]], [[DoWhy]], [[EconML]] (in [[Python]]), and [[R]] (`lm`, `lme4`, `fixest`, `lavaan`).
* **Domain Software:** [[Stata]], [[IBM SPSS]], [[SAS]].

## Boundaries

* **[[Explanatory Modeling]] vs. [[Predictive Modeling]] (Shmueli's Distinction):**
  * **[[Explanatory Modeling]]** prioritizes **interpretability, theoretical grounding, and unbiased parameter estimation** ($\hat{\beta} \approx \beta$)—often retaining weak predictors to control for confounding.
  * **[[Predictive Modeling]]** prioritizes **out-of-sample generalization accuracy** ($\hat{Y} \approx Y$)—freely using black-box algorithms ([[Random Forest]], [[Neural Networks]]) and [[Regularization]] ([[Ridge]], [[Lasso]]) that intentionally introduce parameter bias to reduce prediction variance.