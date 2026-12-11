# 🚲 Bicycle Data ETL & Analytics with Apache Pig and Hive

Big Data project focused on **ETL (Extract, Transform, Load)**, data quality and analytical processing using **Apache Pig, Apache Hive and Hadoop**.

Developed as part of my MSc in Big Data & Artificial Intelligence.

## 📌 Project Overview

This project explores the processing and analysis of bicycle trip data using technologies from the Hadoop ecosystem.

The workflow combines data cleaning and transformation with Apache Pig and analytical queries with Apache Hive.

The objective is to transform raw trip records into structured, validated data suitable for analysis.

## 🛠️ Technologies & Tools

- Apache Pig
- Apache Hive
- Apache Hadoop
- HDFS
- Pig Latin
- HiveQL
- SQL
- Linux

## 🔄 ETL Pipeline

### 1. Data Extraction

- Loading raw bicycle trip data
- Exploring the structure of the original dataset
- Identifying relevant fields for processing

### 2. Data Cleaning & Transformation

Using Apache Pig:

- Cleaning inconsistent records
- Handling invalid or incomplete values
- Normalizing data fields
- Applying data quality rules
- Separating rejected records
- Preparing structured datasets for analysis

### 3. Data Analysis with Apache Hive

Using HiveQL to analyze the processed bicycle trip data.

The analysis covers:

- Bicycle trips by station
- Most frequently used routes
- Trip patterns by user type
- Temporal patterns and time slots
- Aggregations and grouped statistics

## 🔍 Data Quality

Data quality is an important part of the project.

The workflow includes:

- Validation of input records
- Detection of invalid data
- Identification of rejected records
- Quality control of the transformed dataset

## 📂 Project Structure

```text
pig-hive-bike-data-pipeline/
├── README.md
├── scripts/
│   ├── etl_bicicletas.pig
│   └── analisis_bicicletas.hql
├── resultados/
│   ├── resultados_hive.txt
│   ├── control_calidad.txt
│   └── registros_rechazados_muestra.txt
└── memoria/
    └── memoria_Amenedo_Penamaria_Carmen.pdf
```

## 🎯 Learning Objectives

Through this project I practiced:

- Building ETL workflows with Apache Pig
- Data cleaning and transformation
- Applying data validation rules
- Working with structured datasets in Hadoop
- Querying data using Apache Hive
- Aggregating and analyzing bicycle trip data
- Understanding data quality in Big Data pipelines
- Combining ETL and analytics technologies

## 🧠 Key Takeaway

This project demonstrates the importance of data preparation before analytical processing.

By combining **Apache Pig for ETL** and **Apache Hive for analysis**, the workflow separates data transformation from analytical queries.

This approach helps organize data processing tasks and makes the resulting datasets easier to analyze.

## 👩‍💻 Author

Developed as part of my MSc in Big Data & Artificial Intelligence.
