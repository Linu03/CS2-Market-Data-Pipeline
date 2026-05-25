# 🎮 CS2 Market Medallion Pipeline

A small data engineering project built around the CS2 skin market using the Skinport API and the Medallion Architecture approach.

The pipeline collects raw market data, cleans and transforms it with PySpark, then identifies potential trading opportunities based on pricing patterns.

---

## 📌 Project Overview

This notebook follows the classic **Bronze → Silver → Gold** architecture:

| Layer | Purpose |
|---|---|
| 🥉 Bronze | Collect raw data directly from the API |
| 🥈 Silver | Clean and standardize the dataset |
| 🥇 Gold | Apply business logic and generate insights |

The project was created in Databricks using PySpark.

---

# Bronze Layer — Raw Data Ingestion

The Bronze layer is responsible for:

- downloading data from the Skinport API
- storing the raw response without modifications
- adding ingestion timestamps for tracking

### Source
- Skinport API
- CS2 items (`app_id = 730`)
- Currency: EUR

### Stored Information
Some of the collected fields include:

- market hash name
- suggested price
- min / max price
- median price
- quantity available
- timestamps

The goal here is reliability and traceability.

---

# Silver Layer — Data Cleaning & Transformation

In this stage the raw data is cleaned and normalized.

### Transformations

- selecting only useful columns
- converting Unix timestamps into readable dates
- preparing structured data for analysis
- removing unnecessary fields

This layer creates a cleaner dataset that is easier to query and analyze.

---

# Gold Layer — Opportunity Detection

The Gold layer contains the business logic.

The pipeline searches for potential market opportunities using simple filtering rules.

## Filtering Criteria

An item is considered interesting if:

- quantity is greater than 5
- data was updated recently
- minimum price is significantly below the median price

## Calculated Metrics

The notebook also estimates:

- possible profit
- discount percentage
- price spread
- safer trading opportunities

This layer is focused on analytics and decision making.

---

# ⚙️ Technologies Used

- Python
- PySpark
- Pandas
- Databricks
- REST API

---

# 🚀 Possible Improvements

Some ideas for future development:

- track historical price evolution
- send alerts for high-profit opportunities
- add machine learning predictions

---

# 📖 Notes

This project was built mainly for learning purposes and focuses on:

- data engineering concepts
- ETL pipelines
- PySpark transformations
- medallion architecture design
- working with external APIs
