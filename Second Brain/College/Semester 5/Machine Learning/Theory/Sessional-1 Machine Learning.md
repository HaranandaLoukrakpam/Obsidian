---

course: Machine Learning  
code: 24BCSM3102R  
exam: 1st Sessional Examination  
semester: 5th  
total_marks: 30  
tags:

- machine-learning
    
- artificial-intelligence
    
- model-evaluation
    
- exam-notes
    

---

# Machine Learning — 1st Sessional Examination

**Course:** Machine Learning (`24BCSM3102R`)  
**Semester:** 5th Semester  
**Total Marks:** 30

---

## Section A: Short Answer Questions (2 × 4 = 8 Marks)

### Q1. Why can a model with 99% accuracy still be considered a poor model? (2 Marks)

A model achieving 99% [[Accuracy]] is often misleading and ineffective when evaluated on [[Imbalanced Dataset]]s. This phenomenon is known as the [[Accuracy Paradox]].

For example, in a fraud detection or rare disease dataset where 99% of instances belong to the majority negative class and only 1% belong to the positive class, a naive classifier that always predicts the negative class achieves:

$$  
\text{Accuracy} = \frac{TP + TN}{TP + TN + FP + FN}  
$$

$$  
= \frac{0 + 99}{0 + 99 + 0 + 1} = 99%  
$$

Despite high accuracy, the model completely fails to detect the critical minority class ($[[Recall]] = 0$), rendering it useless for its intended task.

---

### Q2. Can feature scaling change the performance of a decision tree? Justify. (2 Marks)

**No**, [[Feature Scaling]] (such as [[Normalization]] or [[Standardization]]) does not change the performance or structure of a standard [[Decision Tree]].

**Justification:**

- Decision trees make splits based on monotonic threshold conditions of individual features (e.g., $x_j \leq t$) by optimizing impurity metrics like [[Gini Impurity]] or [[Information Gain]].
    
- Because monotonic transformations preserve the relative ordering (rank) of feature values, the optimal split points simply scale proportionally without altering the resulting subsets, tree topology, or predictions.
    

_Note: Scaling only affects regularized trees or gradient-based tree ensembles if numerical precision limits are hit, not standard CART/ID3 algorithms._

---

### Q3. Why is test data not used during model training, even if it improves the final accuracy? (2 Marks)

Using [[Test Data]] during model training causes [[Data Leakage]], which invalidates the evaluation of the model's [[Generalization]] capability.

**Key Reasons:**

- **Loss of Unbiased Evaluation:** The test set acts as a proxy for unseen real-world data. If the model learns patterns or tunes [[Hyperparameter]]s on test samples, the resulting accuracy measures memorization rather than true predictive performance.
    
- **Hidden Overfitting:** The model appears to perform exceptionally well on the compromised test set while failing drastically when deployed on genuinely new production data.
    

---

### Q4. A model performs very well on training data but poorly on unseen data. What does this indicate, and why? (2 Marks)

This behavior indicates **[[Overfitting]]** (a state of low [[Bias]] and high [[Variance]]).

**Why it happens:**

- The model possesses excessive capacity (e.g., too many parameters, excessive tree depth, or insufficient [[Regularization]]) relative to the size and complexity of the training dataset.
    
- Instead of learning the underlying generalizable signal $f(x)$, the model memorizes random [[Noise]] and specific anomalies present only in the training set:
    

$$  
y = f(x) + \epsilon  
$$

Because the noise term $\epsilon$ does not repeat in the same way on unseen data, the model's predictive error spikes on the test set.

---

## Section B: Medium Answer Questions (4 × 3 = 12 Marks)

### Q5. Why is Recall more important than Precision in some ML applications? Give one suitable example and justify. (4 Marks)

[[Recall]] (Sensitivity) measures the proportion of actual positive cases that the model correctly identifies, whereas [[Precision]] measures the proportion of predicted positive cases that are actually correct.

**Formulas:**

$$  
\text{Recall} = \frac{TP}{TP + FN}  
$$

$$  
\text{Precision} = \frac{TP}{TP + FP}  
$$

**Why Recall is prioritized:**

Recall becomes strictly more critical than Precision in domains where the cost of a **[[False Negative]] ($FN$)** is catastrophic, life-threatening, or irreversible compared to the cost of a **[[False Positive]] ($FP$)**.

**Example: Malignant Cancer Screening**

- **False Negative ($FN$):** A patient with malignant cancer is misdiagnosed as healthy. The patient misses early treatment, leading to disease progression and potential fatality.
    
- **False Positive ($FP$):** A healthy patient is flagged as potentially having cancer. This leads to follow-up diagnostic tests (e.g., biopsy or MRI) and temporary anxiety, which is manageable and non-fatal.
    
- **Justification:** Maximizing Recall ensures almost all true cancer cases are caught early, accepting a higher rate of false alarms that can be filtered out by secondary medical verification.
    

---

### Q6. Two models have the same test accuracy, but one is much more interpretable. Which model would you prefer for a high-stakes application? Justify your answer. (4 Marks)

For a high-stakes application (such as healthcare diagnostics, criminal justice, or credit lending), the **more [[Interpretability|interpretable]] model** (e.g., [[Logistic Regression]], [[Decision Tree]], or [[Generalized Additive Model]]) should be preferred over a black-box model (e.g., deep [[Neural Network]]).

**Justification:**

1. **Trust and Accountability:** Domain experts (doctors, judges, regulators) require transparent reasoning to trust and act upon automated predictions rather than blindly following opaque outputs.
    
2. **Debugging and Bias Detection:** Interpretability reveals _why_ a decision was made, allowing engineers to detect spurious correlations, [[Data Leakage]], or discriminatory biases (e.g., relying on race or zip code) that may still yield high accuracy on flawed test sets.
    
3. **Regulatory Compliance:** Legal frameworks (such as GDPR's "right to explanation" or financial lending laws) legally mandate auditable explanations for automated decisions affecting human lives.
    
4. **Actionable Recourse:** An interpretable model tells a rejected loan applicant or patient exactly which feature values need to change to achieve a favorable outcome.
    

---

### Q7. Why does regularization reduce overfitting? Explain the connection between regularization and the bias-variance trade-off. (4 Marks)

**Why Regularization Reduces Overfitting:**

[[Regularization]] discourages model complexity by adding a penalty term $\Omega(\theta)$ to the original [[Loss Function]] $L(y, \hat{y})$, constraining the magnitude of model weights $\theta$.

$$  
J(\theta) = L(y, \hat{y}) + \lambda \Omega(\theta)  
$$

**Types of Regularization:**

- **[[L2 Regularization]] (Ridge):** Adds $\lambda \sum_{j=1}^{p} \theta_j^2$, shrinking weights smoothly toward zero so no single feature dominates predictions.
    
- **[[L1 Regularization]] (Lasso):** Adds $\lambda \sum_{j=1}^{p} |\theta_j|$, forcing irrelevant feature weights to exact zero and performing automatic [[Feature Selection]].
    

By restricting parameter magnitudes, the hypothesis space shrinks, preventing the model from fitting high-frequency [[Noise]] in the training data.

**Connection to the Bias-Variance Trade-off:**

Expected generalization error decomposes into squared [[Bias]], [[Variance]], and irreducible error $\sigma^2$.

$$  
\text{Expected Error} = \text{Bias}^2 + \text{Variance} + \sigma^2  
$$

- **Without Regularization ($\lambda = 0$):** The model is overly flexible, resulting in low bias (fits training data closely) but **high variance** (predictions fluctuate wildly across different training samples).
    
- **Increasing $\lambda$:** The penalty restricts model flexibility, which **slightly increases bias** (underfitting the training noise) while **drastically reducing variance** (stabilizing predictions across unseen datasets).
    
- **Optimal Balance:** At an optimal $\lambda^*$, the substantial drop in variance outweighs the minor increase in bias, minimizing total test error.
    

---

## Section C: Long Answer Question (10 × 1 = 10 Marks)

### Q8. An ML model performs exceptionally well during development but fails after deployment. Explain why this can happen and propose an end-to-end solution covering data preprocessing, validation, model selection, XAI, and MLOps. (10 Marks)

#### Part 1: Root Causes of Post-Deployment Failure

1. **[[Data Drift]] (Covariate Shift):** The input feature distribution $P(X)$ changes in production compared to training data ($P_{\text{train}}(X) \neq P_{\text{prod}}(X)$) due to seasonality, user behavior shifts, or sensor degradation.
    
2. **[[Concept Drift]]:** The underlying relationship between inputs and target labels changes over time ($P_{\text{train}}(Y \mid X) \neq P_{\text{prod}}(Y \mid X)$), such as evolving fraud patterns or economic inflation.
    
3. **[[Training-Serving Skew]]:** Discrepancies between offline feature engineering pipelines (e.g., batch Python scripts) and real-time production inference pipelines (e.g., missing value handling, timezone mismatches, or stale lookups).
    
4. **[[Data Leakage]] in Development:** Target information or future timestamps inadvertently leaked into training features, inflating offline metrics while failing when future data is unavailable at inference time.
    
5. **Selection Bias:** Training data was collected from a non-representative subset of production traffic.
    

---

#### Part 2: End-to-End Solution Architecture

**1. Data Preprocessing & Pipeline Standardization**

- **Unified Feature Pipelines:** Encapsulate all transformations (imputation, encoding, scaling) inside deterministic pipeline objects (e.g., `scikit-learn` `Pipeline` or a centralized [[Feature Store]]) shared identically between training and inference to eliminate [[Training-Serving Skew]].
    
- **Strict Leakage Prevention:** Fit scalers, imputers, and encoders strictly on training folds before transforming validation/test splits. Enforce strict point-in-time joins for temporal features.
    
- **Schema & Anomaly Validation:** Integrate automated data validation gates (e.g., Great Expectations or TensorFlow Data Validation) to reject malformed, null-heavy, or out-of-range inputs before inference.
    

**2. Validation Strategy**

- **Distribution-Aware Splitting:** Replace naive random splits with:
    
    - [[Stratified K-Fold]] for imbalanced targets.
        
    - [[Group K-Fold]] when entities repeat across rows (e.g., multiple records per user).
        
    - **Time-Series Rolling/Expanding Window Splits** for temporal data to prevent look-ahead bias.
        
- **Adversarial Validation:** Train a binary classifier to distinguish between training and production/test samples. If the classifier achieves $\text{AUC} \gg 0.5$, identify and drop drifting features that separate the two distributions.
    
- **Slice-Based Evaluation:** Evaluate metrics across critical subgroups (e.g., demographics, device types, regions) rather than relying solely on global averages.
    

**3. Model Selection & Robustness**

- **Parsimony Principle:** Prefer simpler, regularized models (e.g., [[Gradient Boosted Decision Trees]] with depth constraints or regularized linear models) over high-capacity models if validation performance is comparable, as simpler models generalize better under mild distribution shifts.
    
- **Uncertainty Calibration:** Apply probability calibration (e.g., [[Platt Scaling]] or [[Isotonic Regression]]) and set confidence thresholds so low-confidence predictions fall back to rule-based systems or human review.
    
- **Shadow & Canary Deployments:** Deploy new models in:
    
    - **Shadow Mode:** Logging live predictions without affecting users.
        
    - **Canary Rollouts:** Exposing 1–5% of traffic before full promotion.
        

**4. Explainable AI ([[XAI]])**

- **Global & Local Explanations:** Integrate [[SHAP]] (SHapley Additive exPlanations) or [[LIME]] into both pre-deployment auditing and production logging.
    
- **Spurious Correlation Auditing:** Inspect global SHAP feature importance before deployment to confirm the model relies on causal domain signals rather than leakage artifacts.
    
- **Runtime Explanation Monitoring:** Track shifts in feature attribution distributions in production; sudden spikes in reliance on secondary features signal silent degradation even before ground-truth labels arrive.
    

**5. [[MLOps]] & Continuous Lifecycle Management**

- **Automated Drift Monitoring:** Continuously compute statistical distance metrics—such as [[Population Stability Index]] ($PSI$), [[Kolmogorov-Smirnov Test]], or [[Jensen-Shannon Divergence]]—comparing live input distributions against training baselines.
    

$$  
PSI = \sum_{i=1}^{k}  
\left(P_{\text{prod},i} - P_{\text{train},i}\right)  
\ln\left(  
\frac{P_{\text{prod},i}}{P_{\text{train},i}}  
\right)  
$$

Trigger alerts when:

$$  
PSI > 0.2  
$$

- **Model & Data Versioning:** Version all datasets, code, hyperparameters, and model artifacts (using tools like [[MLflow]] or [[DVC]]) to enable instant rollback to a stable model version if production KPIs drop.
    
- **Automated Retraining Loop (CT/CI/CD):** Establish event-driven or scheduled [[Continuous Training]] pipelines triggered by drift thresholds or performance decay, automatically validating retrained models against champion baselines before promotion.
    

---

## Important Topics for Revision

- [[Accuracy]] and [[Accuracy Paradox]]
    
- [[Precision]] and [[Recall]]
    
- [[Overfitting]] and [[Bias-Variance Trade-off]]
    
- [[Feature Scaling]]
    
- [[Decision Tree]]
    
- [[Data Leakage]]
    
- [[Regularization]]
    
- [[L1 Regularization]] and [[L2 Regularization]]
    
- [[Data Drift]] and [[Concept Drift]]
    
- [[Training-Serving Skew]]
    
- [[MLOps]]
    
- [[Explainable AI]]
    
- [[SHAP]] and [[LIME]]
    
- [[Population Stability Index]]