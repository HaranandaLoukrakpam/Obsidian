---

course: Predictive Analysis  
code: 24BCSM3105R  
exam: 2nd Sessional Examination  
month: November 2026  
semester: 5th  
section: A  
tags:

- predictive-analysis
    
- spss-modeler
    
- data-preparation
    
- examination
    
- sessional
    

---

# Predictive Analysis — 2nd Sessional Examination

**Examination:** November 2026  
**Course Code:** 24BCSM3105R  
**Semester:** 5th (Section A)

---

# Section A — Short Answer Questions

**2 × 4 = 8 Marks**

## Q1. Define a Super Node in IBM SPSS Modeler.

**Answer:**

A **[[Super Node]]** in [[IBM SPSS Modeler]] is an encapsulated sub-stream that groups multiple connected processing nodes into a single, reusable icon on the stream canvas.

It simplifies complex data mining workflows by hiding internal sub-operations behind a clean interface while preserving full execution functionality.

**Types of Super Nodes:**

1. [[Source Super Node]]
    
2. [[Process Super Node]]
    
3. [[Terminal Super Node]]
    

---

## Q2. Describe the role of CLEM in IBM SPSS Modeler.

**Answer:**

**[[CLEM]]** stands for **[[Control Language for Expression Manipulation]]**.

It is the built-in scripting and formula language used within [[IBM SPSS Modeler]] to analyze, manipulate, and transform data values inside streams.

It enables users to perform:

- Conditional logic.
    
- String operations.
    
- Date calculations.
    
- Mathematical expressions.
    

CLEM is commonly used within nodes such as:

1. [[Derive Node]]
    
2. [[Select Node]]
    
3. [[Filler Node]]
    

---

## Q3. List the key components used to calculate Precision and Recall.

**Answer:**

The four fundamental components derived from a **[[Confusion Matrix]]** used to calculate [[Precision]] and [[Recall]] are:

1. **[[True Positive]] (TP):** Actual positive instances correctly predicted as positive.
    
2. **[[False Positive]] (FP):** Actual negative instances incorrectly predicted as positive (Type I Error).
    
3. **[[False Negative]] (FN):** Actual positive instances incorrectly predicted as negative (Type II Error).
    
4. **[[True Negative]] (TN):** Actual negative instances correctly predicted as negative. It is used in calculating overall accuracy and specificity.
    

### Formulas

**Precision:**

$$Precision=\frac{TP}{TP+FP}$$

**Recall:**

$$Recall=\frac{TP}{TP+FN}$$

---

## Q4. Summarize the differences between the Append and Merge nodes in IBM SPSS Modeler.

**Answer:**

|Feature|[[Append Node]]|[[Merge Node]]|
|---|---|---|
|Direction of Combination|Vertical concatenation (stacks rows/records)|Horizontal combination (joins columns/fields)|
|Primary Requirement|Compatible field names and data types across inputs|A common [[Key Field]] or join condition|
|Record Count Impact|Increases total rows ($R_1+R_2$)|Changes columns while matching rows based on join type|
|Typical Use Case|Combining monthly sales tables with identical schemas|Joining customer demographic data with transaction records using `Customer_ID`|

**Conclusion:**

- Append combines datasets vertically by adding records.
    
- Merge combines datasets horizontally by matching records using common key fields.
    

---

# Section B — Descriptive Answer Questions

**4 × 3 = 12 Marks**

## Q5. Illustrate the user interface of IBM SPSS Modeler with a neat diagram and identify its major components.

**Answer:**

[[IBM SPSS Modeler]] provides a graphical user interface that allows users to construct, execute, and manage data mining workflows using connected processing nodes.

### Diagram of IBM SPSS Modeler Interface

```
+-----------------------------------------------------------------------------------+
| [ Menu Bar: File | Edit | Insert | View | Tools | SuperNode | Window | Help ]     |
| [ Toolbar: Open | Save | Run | Stop | Undo | Redo | Zoom | Stream Properties ]    |
+-------------------------------------------------------------+---------------------+
|                                                             |   Managers Pane     |
|                                                             | +-----------------+ |
|                     Stream Canvas                           | | Streams | Outputs| |
|         (Workspace for building & running streams)          | | Models          | |
|                                                             | +-----------------+ |
|     [Source] ---> [Record Ops] ---> [Modeling] ---> [Out]   |   Project Pane      |
|                                                             | (CRISP-DM / Classes)|
+-------------------------------------------------------------+---------------------+
| [ Favorites | Sources | Record Ops | Field Ops | Graphs | Modeling | Output ]     |
|                              Stream Node Palette                                  |
+-----------------------------------------------------------------------------------+
```

### Major Components

**1. [[Menu Bar]] and [[Toolbar]]**

Located at the top of the interface.

They provide access to:

- File operations.
    
- Stream execution controls (Run/Stop).
    
- Editing tools.
    
- System preferences.
    

**2. [[Stream Canvas]]**

The central workspace where users place, connect, and configure nodes to build visual data mining workflows called streams.

**3. [[Stream Node Palette]]**

Located at the bottom of the interface. It contains categorized tabs of processing nodes, including:

- [[Sources]]
    
- [[Record Ops]]
    
- [[Field Ops]]
    
- [[Graphs]]
    
- [[Modeling]]
    
- [[Output]]
    
- [[Export]]
    

**4. [[Managers Pane]]**

Located at the top-right of the interface. It organizes:

- **Streams:** Open streams.
    
- **Outputs:** Generated tables, charts, and audit reports.
    
- **Models:** Trained models or model nuggets.
    

**5. [[Project Pane]]**

Located at the bottom-right of the interface. It organizes project artifacts either by:

- File type using the **Classes View**.
    
- Phases of the [[CRISP-DM]] methodology.
    

---

## Q6. Examine the relationship between two fields in SPSS data modeling and explain its significance with a suitable example.

**Answer:**

In [[IBM SPSS Modeler]], examining the relationship between two fields is known as **[[Bivariate Analysis]]**.

It involves evaluating how variations in one variable correspond to changes in another, depending on their [[Measurement Level]], such as:

- [[Continuous]]
    
- [[Categorical]]
    
- [[Nominal]]
    
- [[Ordinal]]
    
- [[Flag]]
    

### Statistical Methods by Field Type

**1. Continuous vs. Continuous**

Evaluated using [[Pearson Correlation]] ($r$) and [[Scatterplots]].

**Pearson Correlation Formula:**

$$r=\frac{\sum(x_i-\bar{x})(y_i-\bar{y})}{\sqrt{\sum(x_i-\bar{x})^2\sum(y_i-\bar{y})^2}}$$

**2. Categorical vs. Categorical**

Evaluated using:

- [[Cross-Tabulation]] (Contingency Tables).
    
- [[Chi-Square Test]] ($\chi^2$).
    

**3. Categorical vs. Continuous**

Evaluated using:

- [[Means Node]] (comparing group averages).
    
- [[ANOVA]] ($F$-test).
    

### Significance in Data Modeling

**1. [[Feature Selection]]**

Identifies predictors strongly associated with the target variable, helping improve model accuracy.

**2. Detecting [[Multicollinearity]]**

Identifies highly correlated input predictors (e.g., $|r|>0.85$) that can destabilize regression weights.

**3. Data Quality and Validation**

Reveals hidden anomalies, non-linear trends, or logical inconsistencies before training models.

### Example

Consider a retail customer churn dataset.

We analyze the relationship between:

- **Monthly Charges:** Continuous variable.
    
- **Churn Status:** Yes/No (Flag variable).
    

Using the [[Means Node]] or [[Distribution Node]], we discover that customers paying above ₹2,500 per month have a significantly higher churn rate ($p<0.01$).

This confirms that `Monthly_Charges` is a high-value predictor for downstream classification models such as:

- [[Decision Trees]]
    
- [[Logistic Regression]]
    

---

## Q7. Demonstrate the functions of the Distinct, Aggregate, and SetToFlag nodes in IBM SPSS Modeler with suitable examples.

**Answer:**

All three nodes are used for data restructuring and feature engineering. They belong to the [[Record Ops]] or [[Field Ops]] tabs in [[IBM SPSS Modeler]].

### 1. [[Distinct Node]] (Record Ops)

**Function:**

Identifies and removes duplicate records based on one or more specified key fields, retaining only unique entries or outputting only duplicates.

**Example:**

A customer transaction log contains multiple purchases per user (`Customer_ID`).

Applying the Distinct Node with `Customer_ID` as the key retains only the first record per customer, producing a unique customer list.

### 2. [[Aggregate Node]] (Record Ops)

**Function:**

Groups records by one or more key fields and computes summary statistics for specified numeric fields.

Common aggregation operations include:

- Sum
    
- Mean
    
- Minimum
    
- Maximum
    
- Count
    
- Standard Deviation
    

**Example:**

A `Sales` table contains thousands of individual invoices.

Grouping the table by `Region` and aggregating `Revenue` using Sum and Mean produces a summarized table showing total and average revenue for each region.

### 3. [[SetToFlag Node]] (Field Ops)

**Function:**

Converts a nominal or categorical field (Set) containing $k$ distinct categories into $k$ separate binary indicator fields (Flags), coded as `1/0` or `T/F`.

This technique is known as **[[One-Hot Encoding]]**.

**Example:**

Consider a nominal field named `Payment_Mode` containing:

```
UPI, Card, Cash
```

The SetToFlag Node transforms it into three binary fields:

|Payment_Mode|Payment_Mode_UPI|Payment_Mode_Card|Payment_Mode_Cash|
|---|---|---|---|
|UPI|1|0|0|
|Card|0|1|0|
|Cash|0|0|1|

This enables algorithms such as [[K-Means Clustering]] and [[Neural Networks]] to process categorical data.

---

# Section C — Long Answer Question

**10 × 1 = 10 Marks**

## Q8. Analyze the concepts of internal join, outer join, partial outer join, and anti join in data merging, with suitable examples.

**Answer:**

In [[IBM SPSS Modeler]], using the [[Merge Node]], and in relational database operations, **[[Data Merging]]** combines records from two or more input datasets horizontally using a shared [[Key Field]].

### Example Dataset

Consider two input tables merged using the common key field `Emp_ID`.

**Table A — Employees**

|Emp_ID|Name|
|---|---|
|101|Aarav|
|102|Diya|
|103|Kabir|

**Table B — Departments**

|Emp_ID|Dept|
|---|---|
|102|IT|
|103|HR|
|104|Finance|

### 1. [[Inner Join]] (Internal Join)

**Concept:**

An Inner Join retains only those records whose key field values exist in both input tables ($A\cap B$).

Unmatched records from either table are discarded.

**Result:**

|Emp_ID|Name|Dept|
|---|---|---|
|102|Diya|IT|
|103|Kabir|HR|

**Use Case:**

Generating a clean dataset of active employees who have valid department assignments without missing values.

### 2. [[Full Outer Join]] (Outer Join)

**Concept:**

A Full Outer Join retains all records from both input tables ($A\cup B$).

- Where a key matches, fields from both tables are combined.
    
- Where no match exists, missing fields are populated with system null values (`$null$`).
    

**Result:**

|Emp_ID|Name|Dept|
|---|---|---|
|101|Aarav|`$null$`|
|102|Diya|IT|
|103|Kabir|HR|
|104|`$null$`|Finance|

**Use Case:**

Complete data reconciliation and auditing across two systems where no records from either source should be lost.

### 3. [[Partial Outer Join]] (Left / Right Outer Join)

**Concept:**

A Partial Outer Join designates one dataset as the **master (primary) table** and retains all records from that master table while appending matching records from secondary tables.

- Unmatched secondary fields receive `$null$` values.
    
- Records existing only in secondary tables are excluded.
    

**Result: Left Partial Outer Join**

Using `Employees` as the master table:

|Emp_ID|Name|Dept|
|---|---|---|
|101|Aarav|`$null$`|
|102|Diya|IT|
|103|Kabir|HR|

**Use Case:**

Enriching a master customer table with optional loyalty program attributes without dropping customers who have not enrolled.

### 4. [[Anti Join]]

**Concept:**

An Anti Join retains only records from one input table that have no matching key in the other input table ($A\setminus B$).

It isolates non-overlapping records.

**Result:**

Anti Join of `Employees` against `Departments`:

|Emp_ID|Name|
|---|---|
|101|Aarav|

**Use Case:**

Exception reporting and data cleaning, such as:

- Identifying newly onboarded employees who have not yet been assigned to a department.
    
- Detecting inactive customers who made zero purchases during a campaign period.
    

---

# Quick Revision — Important Differences

## Append vs Merge

|Append|Merge|
|---|---|
|Vertical combination|Horizontal combination|
|Adds rows|Combines columns|
|Requires compatible fields|Requires common key fields|
|Used to stack datasets|Used to join related datasets|

## Four Types of Joins

|Join Type|Records Retained|
|---|---|
|[[Inner Join]]|Matching records from both tables|
|[[Full Outer Join]]|All records from both tables|
|[[Partial Outer Join]]|All records from the master table and matching secondary records|
|[[Anti Join]]|Unmatched records from one selected table|

## Important Formulas

**Precision:**

$$Precision=\frac{TP}{TP+FP}$$

**Recall:**

$$Recall=\frac{TP}{TP+FN}$$

**Pearson Correlation:**

$$r=\frac{\sum(x_i-\bar{x})(y_i-\bar{y})}{\sqrt{\sum(x_i-\bar{x})^2\sum(y_i-\bar{y})^2}}$$

**Join Operations:**

- Inner Join: $A\cap B$
    
- Full Outer Join: $A\cup B$
    
- Anti Join: $A\setminus B$
    

---

# Important Topics for Revision

- [[Super Node]]
    
- [[Source Super Node]]
    
- [[Process Super Node]]
    
- [[Terminal Super Node]]
    
- [[CLEM]]
    
- [[Control Language for Expression Manipulation]]
    
- [[Confusion Matrix]]
    
- [[True Positive]]
    
- [[False Positive]]
    
- [[False Negative]]
    
- [[True Negative]]
    
- [[Precision]]
    
- [[Recall]]
    
- [[Append Node]]
    
- [[Merge Node]]
    
- [[Stream Canvas]]
    
- [[Stream Node Palette]]
    
- [[Managers Pane]]
    
- [[Project Pane]]
    
- [[CRISP-DM]]
    
- [[Bivariate Analysis]]
    
- [[Pearson Correlation]]
    
- [[Cross-Tabulation]]
    
- [[Chi-Square Test]]
    
- [[ANOVA]]
    
- [[Feature Selection]]
    
- [[Multicollinearity]]
    
- [[Distinct Node]]
    
- [[Aggregate Node]]
    
- [[SetToFlag Node]]
    
- [[One-Hot Encoding]]
    
- [[Data Merging]]
    
- [[Inner Join]]
    
- [[Full Outer Join]]
    
- [[Partial Outer Join]]
    
- [[Anti Join]]