# Big Data Analytics Platform using Apache Spark

This repository contains a full big data analytics and machine learning pipeline implemented in Apache Spark (PySpark). The project utilizes a retail dataset (`online_retail_II`) to demonstrate end-to-end data processing capabilities including data cleaning, low-level RDD transformations, high-level Spark SQL queries, structured ETL partitioning, and predictive customer modeling.

## Project Architecture & Core Tasks

The notebook is structurally organized into 7 key questions/modules:

### 1. Spark Initialization & Data Loading (`Q1`)
* Configures a local Spark Session (`local[*]`) leveraging all available CPU cores.
* Sets logs to `ERROR` to eliminate console clutter.
* Ingests the raw transaction schema mapping metrics such as Invoice, StockCode, Quantity, InvoiceDate, Price, Customer ID, and Country.

### 2. Low-Level RDD Transformations (`Q2`)
* Extracts performance benchmarks by dropping down to the RDD API.
* Uses key-value pair mapping (`map`) and aggregation (`reduceByKey`) to calculate total monetary value per customer.
* Sorts and extracts the Top 5 grossing customer IDs and maps total unique invoice distributions.

### 3. RDD Optimization & Persistence (`Q3`)
* Aggregates total country revenues using low-level transformations.
* Demonstrates performance optimization techniques using explicit cache management (`persist(StorageLevel.MEMORY_ONLY)` and `unpersist()`) to prevent redundant RDD re-computation.

### 4. Spark DataFrame Operations (`Q4`)
* Evaluates structured datasets using declarative high-level DataFrames.
* Applies complex column transformations, filters out cancellation codes, isolates United Kingdom markets, and groups operational performance profiles.

### 5. Advanced Business Analytics via Spark SQL (`Q5`)
Registers the cleaned transaction pipeline into temporary SQL views to execute high-performance analytical queries:
* **Customer Lifetime Spending:** Total spend, absolute order counts, and quantities purchased per user.
* **Inventory Demand:** Top 10 best-selling items grouped by unique stock codes.
* **Product Revenue Drivers:** Highest grossing physical items sold.
* **Time-Series Analysis:** Chronological progression of monthly sales trends across 2009–2011.

### 6. Modular ETL Pipeline (`Q6`)
Implements a clean, decoupled **Extract-Transform-Load (ETL)** pattern architecture:
* **Extract:** Standardized ingestion layer using inferred schemas.
* **Transform:** Strong type casting, null verification, calculation of gross margins (`Quantity * Price`), and string normalization (`trim`, `upper`).
* **Load:** Overwrites and writes high-performance compressed columnar data (`Parquet`), horizontally partitioned across disk paths by **`Country`**.

### 7. Customer Machine Learning Pipeline (`Q7`)
Builds an automated, scalable classification framework using `pyspark.ml`:
* **Feature Engineering:** Summarizes transactional footprints into RFM metrics (**Recency**, **Frequency**, **Monetary** value).
* **Target Labeling:** Dynamically splits customers into high-value cohorts (`label = 1`) or standard tiers (`label = 0`) using a median spending baseline.
* **Pipeline Processing:** Orchestrates data flow through sequential stages:
  1. `VectorAssembler`: Packs isolated raw performance features into single dense arrays.
  2. `StandardScaler`: Normalizes feature distributions across variance dimensions.
  3. `LogisticRegression`: Predictive model fitting.
* **Model Validation:** Evaluates performance via a `BinaryClassificationEvaluator` achieving a robust **AUC (Area Under ROC) of 0.9368**.

---

## Technical Stack & Dependencies

* **Language:** Python 3
* **Framework:** Apache Spark 3.x (PySpark)
* **Storage Protocols:** Parquet (Columnar, Partitioned)
* **ML Libraries:** Spark MLlib (`pyspark.ml`)

## Getting Started

1. **Environment Setup:** Ensure Java 8/11 and Apache Spark are configured locally or run directly via the provided Google Colab runtime.
2. **Dataset:** Place the target transactional file at `/content/data_online_retail.csv`.
3. **Execution:** Run the blocks sequentially. The framework will clean the inputs, evaluate datasets, dump the optimized parquet file structures into `output/cleaned_transactions_parquet`, and output model metrics automatically.
