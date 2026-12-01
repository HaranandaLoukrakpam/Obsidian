# [[Data]]

[[Data]] consists of discrete, recorded symbols, measurements, observations, or facts collected from the real world that represent qualitative or quantitative attributes of entities and serve as the raw input for [[Information]], [[Statistical Analysis]], and [[Machine Learning]].

## Taxonomy & Structure

* **By Data Type ([[Levels of Measurement]]):**
  * **[[Qualitative Data]] (Categorical):** Non-numeric labels grouped into [[Nominal Data]] (unordered categories, e.g., color, country) or [[Ordinal Data]] (ranked categories, e.g., low/medium/high).
  * **[[Quantitative Data]] (Numerical):** Measurable values divided into [[Discrete Data]] (countable integers, e.g., click counts) and [[Continuous Data]] (real-valued measurements on an interval or ratio scale, e.g., temperature, latency).
* **By Storage Format:**
  * **[[Structured Data]]:** Conforms to a rigid, predefined [[Schema]] of rows and columns (e.g., [[Relational Databases]], [[SQL]] tables, [[CSV]], [[Apache Parquet]]).
  * **[[Semi-Structured Data]]:** Self-describing hierarchical formats with flexible tags or key-value pairs (e.g., [[JSON]], [[XML]], [[YAML]]).
  * **[[Unstructured Data]]:** Raw binary or natural formats lacking an explicit data model (e.g., natural language text, images, audio waveforms, video streams).

## Mathematical Representation

In computational workflows, structured datasets of $n$ observations and $d$ features are represented as a [[Feature Matrix]] $X$ paired with a target vector $y$:

$$X \in \mathbb{R}^{n \times d}, \quad y \in \mathcal{Y}^n$$

* **[[Big Data]] Dimensions (The 5 Vs):** Characterized by **Volume** (scale), **Velocity** (streaming ingestion rate), **Variety** (heterogeneous formats), **Veracity** (noise and trustworthiness), and **Value** (actionable utility).

## Lifecycle & Engineering

1. **[[Data Collection]] & [[Data Ingestion]]:** Capturing raw records via sensors, logs, APIs, or scraping in batch or real-time streaming pipelines.
2. **[[Data Storage]]:** Persisting datasets across operational [[OLTP]] databases, analytical [[Data Warehouses]], or raw [[Data Lakes]] and [[Data Lakehouses]].
3. **[[ETL]] / [[ELT]] & [[Data Cleaning]]:** Transforming raw inputs by handling [[Missing Data]], deduplicating records, enforcing schema constraints, and resolving outliers.
4. **[[Data Governance]] & [[Data Privacy]]:** Enforcing access control, [[Data Lineage]], encryption, and regulatory compliance (e.g., [[GDPR]], [[DPDP Act]]).

## Boundaries

* **Data vs. [[Information]] vs. [[Knowledge]]:** [[Data]] is raw, unprocessed symbols; [[Information]] is data structured with context; [[Knowledge]] is synthesized, actionable insight derived from patterns in information.