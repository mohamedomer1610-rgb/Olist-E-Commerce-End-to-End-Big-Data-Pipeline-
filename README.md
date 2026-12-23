# Olist Brazilian E-Commerce Data Engineering Pipeline (PySpark, GCP & Hadoop/HDFS)

An end-to-end distributed data engineering pipeline built with **Apache Spark (PySpark)**, **Spark SQL**, and **Hadoop/HDFS** on **Google Cloud Platform (GCP)** to ingest, clean, integrate, optimize, and serve the [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (100k+ orders across multiple relational CSV files).

## Project Architecture & Modules

### Module 1: Data Integration & Exploration
- Ingested raw Olist relational datasets (`orders`, `order_items`, `payments`, `customers`, `products`) stored on **HDFS / GCP**.
- Performed initial schema inspection, data profiling, null checks, and exploratory analysis across entities.

### Module 2: Data Cleaning & Transformation
- Standardized timestamp columns (`to_date`) and enforced proper data types (e.g., casting `customer_zip_code_prefix` to `string` to preserve formatting).
- Removed duplicate customer records using `dropDuplicates` on `customer_id`.
- Identified and filtered extreme price outliers using percentile bounds (`approxQuantile` at the 1st and 99th percentiles).

### Module 3: Data Integration & Aggregation
- Integrated orders, line items, payments, and customer dimensions using sequential PySpark left joins.
- Aggregated payment values at the order level (`groupBy("order_id")`) to compute `total_order_value` for analytical reporting.

### Module 4: Spark Configuration Optimization
- Tuned `SparkSession` parameters for improved execution efficiency, including:
  - **Adaptive Query Execution (AQE)** with dynamic partition coalescing.
  - Custom shuffle and default parallelism (`64` partitions) and file sizing (`maxPartitionBytes`).
  - Elevated **auto-broadcast join threshold** (`20 MB`) for dimension tables.
  - Balanced executor/driver memory allocation (`spark.memory.fraction` and `storageFraction`).

### Module 5: Data Serving
- Persisted cleaned and transformed datasets in **Parquet** columnar format on **HDFS / GCP** for efficient compression and predicate pushdown.
- Exposed processed datasets as **Spark SQL external tables** ready for downstream BI querying and analytics.

## Tech Stack
- **Cloud & Distributed Storage:** Google Cloud Platform (GCP), Hadoop, HDFS
- **Processing:** Python, Apache Spark (PySpark), Spark SQL
- **Storage Format:** Apache Parquet
- **Dataset:** Brazilian E-Commerce Public Dataset by Olist (Kaggle)
