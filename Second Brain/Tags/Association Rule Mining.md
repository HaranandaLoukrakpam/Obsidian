# [[Association Rule Mining]]

[[Association Rule Mining]] (ARM) is an unsupervised [[Data Mining]] technique that discovers strong, frequent co-occurrence relationships and conditional dependencies among discrete items within large transactional databases (commonly applied in [[Market Basket Analysis]]).

## Formal Definition

Let $I = \{i_1, i_2, \dots, i_m\}$ be a universal set of $m$ distinct items, and let $D = \{T_1, T_2, \dots, T_n\}$ be a database of $n$ transactions where each transaction $T_k \subseteq I$.

An **association rule** is an implication expression of the form:

$$X \Rightarrow Y \quad \text{where } X, Y \subset I, \; X \neq \emptyset, \; Y \neq \emptyset, \; \text{and } X \cap Y = \emptyset$$

* **$X$ ([[Antecedent]] / LHS):** The conditioning itemset found in a transaction.
* **$Y$ ([[Consequent]] / RHS):** The itemset inferred to co-occur alongside $X$.

## Core Evaluation Metrics

* **[[Support]]:** Measures the statistical frequency of an itemset or rule across the entire transaction database $D$:
  $$\text{Support}(X) = \frac{|\{T \in D : X \subseteq T\}|}{|D|}, \quad \text{Support}(X \Rightarrow Y) = P(X \cup Y) = \text{Support}(X \cup Y)$$
* **[[Confidence]]:** Measures the conditional probability of observing $Y$ given that $X$ is present (rule reliability):
  $$\text{Confidence}(X \Rightarrow Y) = P(Y \mid X) = \frac{\text{Support}(X \cup Y)}{\text{Support}(X)}$$
* **[[Lift]]:** Measures how much more frequently $X$ and $Y$ occur together than expected under [[Statistical Independence]]:
  $$\text{Lift}(X \Rightarrow Y) = \frac{P(Y \mid X)}{P(Y)} = \frac{\text{Support}(X \cup Y)}{\text{Support}(X) \cdot \text{Support}(Y)}$$
  * $\text{Lift} > 1$: Positive association (complementary items).
  * $\text{Lift} = 1$: Statistical independence.
  * $\text{Lift} < 1$: Negative association (substitutes).
* **[[Leverage]]:** Quantifies the absolute difference between observed joint probability and expected probability under independence:
  $$\text{Leverage}(X \Rightarrow Y) = P(X \cup Y) - P(X)P(Y) \in [-0.25, 0.25]$$
* **[[Conviction]]:** Measures directional implication strength by comparing expected frequency of $X$ occurring without $Y$ against observed violations:
  $$\text{Conviction}(X \Rightarrow Y) = \frac{1 - P(Y)}{1 - \text{Confidence}(X \Rightarrow Y)} \in [0, \infty)$$

## Two-Step Mining Pipeline & Algorithms

1. **[[Frequent Itemset Generation]]:** Identify all itemsets $Z \subseteq I$ satisfying $\text{Support}(Z) \ge \text{minsup}$ (computationally dominant step with $2^m - 1$ candidate subsets).
2. **[[Rule Generation]]:** Partition each frequent itemset $Z$ into non-empty subsets $X$ and $Y = Z \setminus X$, retaining rules where $\text{Confidence}(X \Rightarrow Y) \ge \text{minconf}$.

### Primary Algorithms

* **[[Apriori Algorithm]]:** Uses a breadth-first, level-wise candidate generation strategy relying on the **[[Downward Closure Property]]** (anti-monotonicity of support: all subsets of a frequent itemset must also be frequent) to prune the search space, requiring multiple database scans.
* **[[FP-Growth]] (Frequent Pattern Growth):** Compresses the transaction database into a compact prefix-tree structure ([[FP-Tree]]) in just two scans and recursively mines conditional pattern bases without explicit candidate generation.
* **[[Eclat Algorithm]]:** Uses a depth-first search over a **vertical data layout** (mapping each item to its transaction ID list, or `tidset`), computing itemset support via rapid set intersections.

## Standard Tooling

* **Python Ecosystem:** [[MLxtend]] (`apriori`, `fpgrowth`, `association_rules`), [[apyori]], [[Orange]].
* **R & Distributed Engines:** [[arules]] (R package), [[Apache Spark]] (`pyspark.ml.fpm.FPGrowth`).

## Boundaries

* **Association vs. Causality:** High [[Confidence]] and [[Lift]] identify co-occurrence patterns, not causal mechanisms; rules must be validated via [[A/B Testing]] or [[Causal Inference]] before operationalizing pricing or bundling interventions.
* **Limitations:** High-frequency baseline items (e.g., milk, bread) inflate [[Confidence]] artificially (requiring [[Lift]] or [[Conviction]] filtering), and continuous numerical attributes must first undergo [[Discretization]] before mining.