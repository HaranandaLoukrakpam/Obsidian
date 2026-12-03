# [[Model Drift]]

[[Model Drift]] (also referred to as **model decay** or **model degradation**) is the deterioration of a deployed [[Machine Learning]] or [[Statistical Modeling]] system's predictive performance over time caused by changes in the underlying statistical properties of production data or real-world relationships relative to the original training distribution.

## Core Taxonomy

Given joint data distribution $P_t(X, Y) = P_t(Y \mid X) P_t(X)$ at time $t$, [[Model Drift]] manifests through distinct distributional shifts between the training window ($t_0$) and inference window ($t_1$):

* **[[Data Drift]] ([[Covariate Shift]]):** The marginal distribution of input features changes while the underlying conditional mapping remains invariant:
  $$P_{t_1}(X) \neq P_{t_0}(X), \quad P_{t_1}(Y \mid X) = P_{t_0}(Y \mid X)$$
  *Example:* A credit scoring model trained predominantly on urban applicants encounters a sudden influx of rural applicants with different income distributions.
* **[[Concept Drift]]:** The underlying relationship between input features $X$ and target variable $Y$ changes over time, invalidating learned decision boundaries even if $P(X)$ remains stable:
  $$P_{t_1}(Y \mid X) \neq P_{t_0}(Y \mid X)$$
  * **Sudden / Abrupt Drift:** Instantaneous regime change (e.g., emergency interest rate hikes, sudden supply chain shock).
  * **Gradual / Incremental Drift:** Slow structural evolution (e.g., shifting consumer preferences, inflation).
  * **Recurring / Seasonal Drift:** Cyclical patterns (e.g., holiday shopping spikes, fiscal quarter-end behavior).
* **[[Label Drift]] ([[Prior Probability Shift]]):** The marginal distribution of the target variable shifts while class-conditional feature distributions remain constant:
  $$P_{t_1}(Y) \neq P_{t_0}(Y), \quad P_{t_1}(X \mid Y) = P_{t_0}(X \mid Y)$$
  *Example:* Fraud prevalence spikes from $0.5\%$ to $4\%$ during a major promotional event.
* **[[Upstream Data Issues]] (Schema / Pipeline Drift):** Non-statistical engineering failures such as broken ETL pipelines, unit mismatches (e.g., INR vs. USD), null injections, or renamed categorical encodings.

## Detection Metrics & Formulations

* **[[Population Stability Index]] (PSI):** Measures univariate distributional shift between baseline ($B$) and current ($C$) binned proportions $p_i$:
  $$\text{PSI} = \sum_{i=1}^{k} (p_{C,i} - p_{B,i}) \ln\left(\frac{p_{C,i}}{p_{B,i}}\right)$$
  * $\text{PSI} < 0.10$: Insignificant shift.
  * $0.10 \le \text{PSI} < 0.25$: Moderate shift (investigation required).
  * $\text{PSI} \ge 0.25$: Significant drift (retraining triggered).
* **[[Kullback-Leibler Divergence]] ($D_{\text{KL}}$) & [[Jensen-Shannon Divergence]] ($D_{\text{JS}}$):** Quantify relative entropy between reference distribution $P$ and production distribution $Q$:
  $$D_{\text{KL}}(P \parallel Q) = \sum_{x \in \mathcal{X}} P(x) \log\left(\frac{P(x)}{Q(x)}\right), \quad D_{\text{JS}}(P \parallel Q) = \frac{1}{2} D_{\text{KL}}(P \parallel M) + \frac{1}{2} D_{\text{KL}}(Q \parallel M)$$
  where $M = \frac{1}{2}(P + Q)$ makes $D_{\text{JS}}$ symmetric and bounded within $[0, \ln 2]$.
* **[[Wasserstein Distance]] (Earth Mover's Distance):** Measures the minimum transportation cost required to transform continuous distribution $P$ into $Q$.
* **Statistical Hypothesis Tests:**
  * **[[Kolmogorov-Smirnov Test]] (KS Test):** Non-parametric test comparing empirical CDFs ($D = \sup_x |F_1(x) - F_2(x)|$) for continuous features.
  * **[[Chi-Square Test]]:** Evaluates frequency shifts across discrete categorical features.
  * **[[ADWIN]] (Adaptive Windowing) & [[Page-Hinkley Test]]:** Streaming change-point algorithms tracking sliding error rates for real-time [[Concept Drift]].

## Mitigation & Remediation Strategies

1. **Scheduled & Trigger-Based Retraining:** Re-fitting models on rolling recent time windows once [[PSI]] or validation loss crosses predefined thresholds within [[CI/CD/CT]] (Continuous Training) pipelines.
2. **Sample Weighting & Decay Functions:** Applying exponential temporal weights $w_i = e^{-\lambda(t_{\text{now}} - t_i)}$ during training to prioritize recent observations over stale historical data.
3. **[[Online Learning]] & Incremental Updates:** Updating model parameters continuously per incoming mini-batch using algorithms such as [[Stochastic Gradient Descent]] (SGD) or [[Hoeffding Trees]].
4. **[[Domain Adaptation]] & [[Importance Weighting]]:** Re-weighting training instances by the density ratio $w(x) = \frac{P_{\text{target}}(x)}{P_{\text{source}}(x)}$ to correct [[Covariate Shift]] prior to obtaining ground-truth labels.

## Standard Tooling

* **Open-Source Monitoring & Drift Libraries:** [[Evidently AI]], [[Alibi Detect]], [[River]] (online drift detection), [[NannyML]] (performance estimation without ground-truth labels), [[Great Expectations]] (schema validation).
* **Enterprise [[MLOps]] Platforms:** [[Amazon SageMaker Model Monitor]], [[Google Cloud Vertex AI Model Monitoring]], [[Arize AI]], [[WhyLabs]].

## Boundaries

* **[[Model Drift]] vs. [[Overfitting]]:** [[Overfitting]] is a static training-time failure where a model memorizes noise and fails immediately on unseen data drawn from the *same* distribution; [[Model Drift]] occurs when a previously well-generalizing model degrades over time because the *underlying data distribution itself* changes in production.