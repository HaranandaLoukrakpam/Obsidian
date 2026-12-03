# [[SQL]]

[[SQL]] (Structured Query Language) is a declarative, domain-specific programming language designed for defining, querying, manipulating, and controlling access to structured data stored in [[Relational Database Management Systems]] (RDBMS).

## Theoretical Foundation ([[Relational Algebra]])

[[SQL]] operations map directly to formal [[Relational Algebra]] expressions over relations (tables) $R$ and $S$:

* **Selection ($\sigma_{P}(R)$):** Filters rows satisfying predicate $P$ (`WHERE`).
* **Projection ($\pi_{A}(R)$):** Extracts specific attribute columns $A$ (`SELECT`).
* **Join ($R \bowtie_{\theta} S$):** Combines tuples from $R$ and $S$ matching join condition $\theta$ (`JOIN ... ON`).
* **Aggregation ($\gamma_{G, F(A)}(R)$):** Partitions rows by grouping attributes $G$ and applies aggregate functions $F$ (`GROUP BY`).
* **Set Operations:** Union ($R \cup S$), Intersection ($R \cap S$), and Difference ($R - S$) (`UNION`, `INTERSECT`, `EXCEPT`).

## Core Sub-Languages

* **[[DDL]] (Data Definition Language):** Defines and modifies database schemas and objects (`CREATE`, `ALTER`, `DROP`, `TRUNCATE`).
* **[[DML]] (Data Manipulation Language):** Inserts, updates, and deletes table records (`INSERT`, `UPDATE`, `DELETE`, `MERGE`).
* **[[DQL]] (Data Query Language):** Retrieves and transforms records using `SELECT` statements, [[Joins]] (`INNER`, `LEFT`, `RIGHT`, `FULL OUTER`, `CROSS`), [[Common Table Expressions]] (`WITH`), and [[Window Functions]] (`OVER (PARTITION BY ... ORDER BY ...)`).
* **[[DCL]] (Data Control Language):** Manages user privileges and access security (`GRANT`, `REVOKE`).
* **[[TCL]] (Transaction Control Language):** Enforces [[ACID]] properties across atomic operation blocks (`BEGIN`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`).

## Logical Execution Order

Unlike its written syntax order, an [[SQL]] query engine evaluates clauses in the following logical sequence:

1. `FROM` / `JOIN` (Assemble source tables and Cartesian/join products)
2. `WHERE` (Filter individual rows prior to grouping)
3. `GROUP BY` (Partition filtered rows into groups)
4. `HAVING` (Filter aggregated groups)
5. `SELECT` (Evaluate expressions, aliases, and [[Window Functions]])
6. `DISTINCT` (Deduplicate result rows)
7. `ORDER BY` (Sort final output tuples)
8. `LIMIT` / `OFFSET` (Restrict returned row count)

## Standard Dialects & Tooling

* **Open-Source Engines:** [[PostgreSQL]], [[MySQL]], [[MariaDB]], [[SQLite]], [[DuckDB]] (in-process OLAP).
* **Enterprise & Cloud Warehouses:** [[Microsoft SQL Server]], [[Oracle Database]], [[Snowflake]], [[Google BigQuery]], [[Amazon Redshift]].
* **Programmatic Interfaces:** [[SQLAlchemy]], [[Psycopg]], [[DBeaver]].

## Boundaries

* **Declarative vs. Procedural:** Standard [[SQL]] specifies *what* data to retrieve rather than *how* the [[Query Optimizer]] executes physical index scans or hash joins; procedural extensions (e.g., [[PL/pgSQL]], [[T-SQL]]) add loops, variables, and stored procedures.
* **[[SQL]] vs. [[NoSQL]]:** [[SQL]] enforces rigid schemas, normalization, and strong [[ACID]] transactional consistency, whereas [[NoSQL]] databases (e.g., [[MongoDB]], [[Redis]], [[Cassandra]]) prioritize horizontal scalability and flexible document, key-value, or wide-column storage.