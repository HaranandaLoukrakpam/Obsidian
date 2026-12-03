# [[Loss Function]]

A [[Loss Function]] (also referred to as a **cost function** or **error function**) is a mathematical function $\mathcal{L}: \mathcal{Y} \times \mathcal{Y} \rightarrow \mathbb{R}_{\ge 0}$ in [[Machine Learning]] and [[Mathematical Optimization]] that quantifies the discrepancy between a model's predicted output $\hat{y}$ and the true ground-truth target $y$, providing the scalar objective signal minimized during training.

## Core Formulations

Given a dataset $\mathcal{D} = \{(x_i, y_i)\}_{i=1}^n$ and parameterized model $f(x; \theta)$, the empirical risk (cost function) aggregates point-wise losses across all training instances:

$$J(\theta) = \frac{1}{n} \sum_{i=1}^{n} \mathcal{L}\big(y_i, f(x_i; \theta)\big) + \lambda \Omega(\theta)$$

where $\Omega(\theta)$ is a [[Regularization]] penalty controlled by hyperparameter $\lambda \ge 0$.

## Regression Loss Functions ($y, \hat{y} \in \mathbb{R}$)

* **[[Mean Squared Error]] (MSE / $L_2$ Loss):** Penalizes squared residuals; smooth and differentiable everywhere, but quadratically sensitive to [[Outliers]]:
  $$\mathcal{L}_{\text{MSE}}(y, \hat{y}) = \frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)^2$$
* **[[Mean Absolute Error]] (MAE / $L_1$ Loss):** Penalizes absolute residuals; robust to outliers (estimates the conditional median), but non-differentiable at $y_i = \hat{y}_i$ with constant gradient magnitude:
  $$\mathcal{L}_{\text{MAE}}(y, \hat{y}) = \frac{1}{n} \sum_{i=1}^{n} |y_i - \hat{y}_i|$$
* **[[Huber Loss]] (Smooth $L_1$ Loss):** Combines quadratic behavior near zero ($|y - \hat{y}| \le \delta$) with linear behavior for large residuals, achieving outlier robustness alongside smooth differentiability:
  $$\mathcal{L}_{\delta}(y, \hat{y}) = \begin{cases} \frac{1}{2}(y - \hat{y})^2 & \text{if } |y - \hat{y}| \le \delta \\ \delta \left(|y - \hat{y}| - \frac{1}{2}\delta\right) & \text{otherwise} \end{cases}$$
* **[[Log-Cosh Loss]] & [[Quantile Loss]] (Pinball Loss):** Smooth twice-differentiable outlier-robust regression loss ($\log(\cosh(\hat{y} - y))$) and asymmetric loss for [[Prediction Intervals]] at quantile $\tau \in (0, 1)$:
  $$\mathcal{L}_{\tau}(y, \hat{y}) = \max\big(\tau(y - \hat{y}), \, (\tau - 1)(y - \hat{y})\big)$$

## Classification Loss Functions

* **[[Binary Cross-Entropy]] (BCE / Log-Loss):** Derived via [[Maximum Likelihood Estimation]] under a [[Bernoulli Distribution]] for binary targets $y \in \{0, 1\}$ and predicted probability $\hat{p} \in (0, 1)$:
  $$\mathcal{L}_{\text{BCE}}(y, \hat{p}) = -\frac{1}{n} \sum_{i=1}^{n} \Big[ y_i \log(\hat{p}_i) + (1 - y_i) \log(1 - \hat{p}_i) \Big]$$
* **[[Categorical Cross-Entropy]] (CCE):** Generalizes log-loss across $K$ mutually exclusive classes with one-hot ground truth $y_{i,k}$ and [[Softmax]] probabilities $\hat{p}_{i,k}$:
  $$\mathcal{L}_{\text{CCE}}(y, \hat{p}) = -\frac{1}{n} \sum_{i=1}^{n} \sum_{k=1}^{K} y_{i,k} \log(\hat{p}_{i,k})$$
* **[[Focal Loss]]:** Down-weights well-classified easy examples via focusing parameter $\gamma \ge 0$ to address severe [[Class Imbalance]] in [[Object Detection]]:
  $$\mathcal{L}_{\text{Focal}}(p_t) = -\alpha_t (1 - p_t)^\gamma \log(p_t)$$
* **[[Hinge Loss]]:** Maximizes margin separation for [[Support Vector Machines]] with signed labels $y \in \{-1, +1\}$ and raw score $z = w^\top x + b$:
  $$\mathcal{L}_{\text{Hinge}}(y, z) = \max(0, 1 - y z)$$

## Metric Learning & Generative Losses

* **[[Triplet Loss]] & [[Contrastive Loss]]:** Pulls anchor-positive embeddings closer while pushing anchor-negative embeddings beyond margin $\alpha$:
  $$\mathcal{L}_{\text{Triplet}} = \max\Big(0, \|f(a) - f(p)\|_2^2 - \|f(a) - f(n)\|_2^2 + \alpha\Big)$$
* **[[Kullback-Leibler Divergence]] ($D_{\text{KL}}$):** Measures information lost when approximating target distribution $P$ with model distribution $Q$ (used in [[Variational Autoencoders]] and [[Knowledge Distillation]]):
  $$D_{\text{KL}}(P \parallel Q) = \sum_{x} P(x) \log\left(\frac{P(x)}{Q(x)}\right)$$

## Key Properties for Gradient Optimization

* **Differentiability & Smoothness:** Enables exact gradient computation $\nabla_\theta \mathcal{L}$ via [[Backpropagation]] for first-order optimizers ([[SGD]], [[Adam]]).
* **[[Convexity]]:** Guarantees a unique global minimum without spurious local minima (e.g., [[MSE]] and [[Cross-Entropy]] for linear models; non-convex in deep [[Neural Networks]]).
* **[[Proper Scoring Rules]]:** Losses such as [[Cross-Entropy]] and [[Brier Score]] incentivize models to output true calibrated posterior probabilities rather than distorted confidence scores.

## Boundaries

* **[[Loss Function]] vs. [[Evaluation Metric]]:** A [[Loss Function]] must be differentiable and computationally tractable to guide parameter updates during training (e.g., [[Cross-Entropy]], [[Hinge Loss]]), whereas an [[Evaluation Metric]] measures task-level performance for human assessment and model selection without requiring differentiability (e.g., [[Accuracy]], [[F1 Score]], [[ROC-AUC]], [[BLEU]]).
* **[[Loss Function]] vs. [[Reward Function]]:** In [[Reinforcement Learning]], a [[Reward Function]] evaluates environmental state-action desirability to be *maximized* over sequential trajectories, whereas a [[Loss Function]] measures supervised prediction error to be *minimized*.