# [[Knowledge Discovery in Databases]]

[[Knowledge Discovery in Databases]] ([[KDD]]) is the end-to-end, iterative computational process of identifying valid, novel, potentially useful, and ultimately understandable patterns and actionable knowledge from large volumes of raw [[Data]].

## Core Formulation

Formally, [[KDD]] transforms a raw dataset $\mathcal{D}$ into a set of extracted patterns $\mathcal{P}$ and derived knowledge $\mathcal{K}$ through a sequence of preprocessing transformations $\mathcal{T}$ and a mining function $\mathcal{M}$, filtered by an interestingness threshold $\tau$:

$$\mathcal{P} = \big\{ p \in \mathcal{M}(\mathcal{T}(\mathcal{D})) \;\big|\; \mathcal{I}(p, \mathcal{D}) \ge \tau \big\}$$

where $\mathcal{I}(p, \mathcal{D})$ denotes an objective or subjective [[Interestingness Measure]] (such as [[Support]], [[Confidence]], [[Lift]], or [[Minimum Description Length]]).

## The Nine-Stage KDD Pipeline

1. **[[Domain Understanding]] & Goal Definition:** Establishing application-specific objectives, prior domain knowledge, and evaluation criteria from the end-user's perspective.
2. **[[Data Selection]]:** Creating a target dataset by querying, filtering, and isolating relevant tables, variables, and sample records from [[Relational Databases]] or [[Data Warehouses]].
3. **[[Data Cleaning]] & [[Data Preprocessing]]:** Handling [[Missing Data]], removing noise and duplicate records, correcting measurement errors, and accounting for time-sequence changes.
4. **[[Data Reduction]] & [[Data Transformation]]:** Projecting data into invariant or compact representations via [[Dimensionality Reduction]] ([[PCA]]), [[Feature Selection]], discretization, and [[Normalization]] ($\tilde{x} = \frac{x - \mu}{\sigma}$).
5. **[[Data Mining]] Task Selection:** Matching the KDD objective to an analytical paradigm—[[Classification]], [[Regression Analysis]], [[Clustering]], [[Association Rule Learning]], or [[Anomaly Detection]].
6. **[[Algorithm Selection]]:** Choosing specific algorithms and hyperparameters (e.g., [[Apriori Algorithm]], [[K-Means Clustering]], [[Random Forest]]) aligned with data scale and interpretability needs.
7. **[[Data Mining]] (Pattern Extraction):** Searching for patterns of interest in a particular representational form (rules, trees, clusters, manifolds).
8. **[[Pattern Evaluation]] & Interpretation:** Pruning redundant or spurious patterns using statistical significance, [[Cross-Validation]], and domain interestingness metrics; iterating back to earlier stages if patterns are invalid.
9. **[[Knowledge Consolidation]] & Deployment:** Incorporating discovered knowledge into operational decision systems, [[Business Intelligence]] reports, or automated software pipelines.

## Key Challenges

* **[[High Dimensionality]] ([[Curse of Dimensionality]]):** Exponentially growing search spaces that degrade distance metrics and inflate false-positive pattern discovery.
* **[[Data Quality]] & Heterogeneity:** Integrating noisy, incomplete, and multi-modal records across distributed sources.
* **[[Overfitting]] & Spurious Correlations:** Discovering coincidental patterns in large search spaces that fail to generalize out-of-sample (requiring [[Multiple Comparisons]] corrections).

## Boundaries

* **[[KDD]] vs. [[Data Mining]]:** [[KDD]] refers to the **entire end-to-end lifecycle** from raw data selection and cleaning to pattern validation and deployment, whereas [[Data Mining]] is strictly **Step 7**—the specific algorithmic extraction of patterns from prepared data.
* **[[KDD]] vs. [[CRISP-DM]]:** [[KDD]] originated in academic database and AI research with a focus on pattern discovery, while [[CRISP-DM]] is an industry-oriented process framework emphasizing business requirements, deployment, and project management.