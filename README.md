# Stockyy – Market Data Analytics & Forecasting Pipeline

An end-to-end big data analytics and predictive modeling pipeline built with **Apache Spark (PySpark)** and **Python** to ingest multi-year equity market data, compute rolling technical indicators at scale, and evaluate next-day price and directional forecasting models.

## Pipeline Overview

```text
[Yahoo Finance API] ──▶ [Raw CSV Ingestion] ──▶ [PySpark Window ETL] ──▶ [Partitioned Parquet] ──▶ [Spark MLlib Models]
