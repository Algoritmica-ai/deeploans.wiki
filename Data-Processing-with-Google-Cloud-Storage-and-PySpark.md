Data Processing with Google Cloud Storage and PySpark

## Overview

This repository contains Python scripts that leverage **Google Cloud Storage** (GCS) and **PySpark** to process financial data. The primary purpose of this code is to manage large datasets, perform data profiling, transformation, and maintain a Bronze level data warehouse for financial assets, amortization, collaterals, and bond information. The code is designed to process CSV data, validate it, handle missing values, and apply Slowly Changing Dimension (SCD2) logic to maintain historical data.

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Functions](#functions)
    - [get_old_df](#get_old_df)
    - [create_dataframe](#create_dataframe)
    - [perform_scd2](#perform_scd2)
    - [get_csv_files](#get_csv_files)
    - [profile_data](#profile_data)
    - [replace_no_data](#replace_no_data)
    - [replace_bool_data](#replace_bool_data)
    - [cast_to_datatype](#cast_to_datatype)
3. [Schemas](#schemas)
    - [asset_schema](#asset_schema)
    - [amortisation_schema](#amortisation_schema)
4. [Data Types](#data-types)

## Prerequisites

Before running the code, ensure the following:

- Install necessary libraries:
    - **google-cloud-storage**: For interacting with Google Cloud Storage.
    - **pyspark**: For Spark-based data processing.
    - **csv**: For CSV file parsing.
    - **cerberus**: (Optional) For data validation.
  
- Set up Google Cloud Storage with appropriate credentials and permissions.
- Ensure that a **SparkSession** is available for PySpark operations.

---

## Functions

### get_old_df
```python
def get_old_df(spark, bucket_name, prefix, part_pcd, dl_code):
    """
    Fetch historical data (Bronze level) based on partition key and deal code.
    """
```

#### Parameters:
- `spark`: The active SparkSession.
- `bucket_name`: The name of the GCS bucket.
- `prefix`: The folder prefix within the bucket.
- `part_pcd`: The partition identifier for the data.
- `dl_code`: The deal code to filter data.

#### Description:
This function loads historical data from the specified partition and deal code from a GCS bucket into a PySpark DataFrame. It filters data based on partition and deal code.

---

### create_dataframe
```python
def create_dataframe(spark, csv_blob, data_type):
    """
    Creates a PySpark DataFrame from a CSV file in Google Cloud Storage.
    """
```

#### Parameters:
- `spark`: The active SparkSession.
- `csv_blob`: The GCS blob object for the CSV file.
- `data_type`: The type of data (e.g., amortisation, assets).

#### Description:
This function reads a CSV file from GCS and returns a PySpark DataFrame. The data is cleaned, enriched with new columns, and a checksum is calculated for future comparison.

---

### perform_scd2
```python
def perform_scd2(spark, source_df, target_df, data_type):
    """
    Perform Slowly Changing Dimension (SCD) Type 2 update logic to update legacy data.
    """
```

#### Parameters:
- `spark`: The active SparkSession.
- `source_df`: The source DataFrame containing the latest data.
- `target_df`: The target DataFrame containing the legacy data.
- `data_type`: Type of data (e.g., amortisation, assets).

#### Description:
This function performs an SCD Type 2 update to track changes over time. It compares source and target data, updating or inserting rows accordingly.

---

### get_csv_files
```python
def get_csv_files(bucket_name, prefix, file_key, data_type):
    """
    Returns a list of CSV files matching the provided key from a specified GCS bucket.
    """
```

#### Parameters:
- `bucket_name`: The GCS bucket name.
- `prefix`: The GCS prefix where the files are stored.
- `file_key`: A keyword to filter the files.
- `data_type`: The type of data to filter (e.g., amortisation, assets).

#### Description:
This function retrieves a list of CSV files from GCS, filtering them based on the `file_key` and `data_type`.

---

### profile_data
```python
def profile_data(bucket_name, csv_f, data_type, validator):
    """
    Profiles a CSV file to check if it meets data quality standards before storing in the bronze layer.
    """
```

#### Parameters:
- `bucket_name`: The GCS bucket name.
- `csv_f`: The CSV file to profile.
- `data_type`: The type of data (e.g., amortisation, assets).
- `validator`: A Cerberus validator object.

#### Description:
This function validates CSV files against a schema and returns clean and dirty content based on validation results.

---

### replace_no_data
```python
def replace_no_data(df):
    """
    Replace 'ND' values in a DataFrame with None.
    """
```

#### Parameters:
- `df`: The PySpark DataFrame containing the data.

#### Description:
This function replaces `ND` (No Data) values with `None` in the DataFrame.

---

### replace_bool_data
```python
def replace_bool_data(df):
    """
    Replace 'Y'/'N' values with boolean flags (True/False).
    """
```

#### Parameters:
- `df`: The PySpark DataFrame containing the data.

#### Description:
This function replaces `Y` and `N` values in a DataFrame with boolean flags `True` and `False`.

---

### cast_to_datatype
```python
def cast_to_datatype(df, columns):
    """
    Cast columns in the DataFrame to the specified data types.
    """
```

#### Parameters:
- `df`: The PySpark DataFrame containing the data.
- `columns`: A dictionary where the keys are column names and values are target data types.

#### Description:
This function casts specified columns in the DataFrame to the appropriate data type.

---

## Schemas

### asset_schema
```python
def asset_schema():
    """
    Returns the validation schema for ASSETS data type.
    """
```

#### Description:
Returns the validation schema for the `assets` data type, specifying rules for each column, including data types and constraints.

---

### amortisation_schema
```python
def amortisation_schema():
    """
    Returns the validation schema for AMORTISATION PROFILE data type.
    """
```

#### Description:
Returns the validation schema for the `amortisation` data type, which validates amortisation-related columns such as outstanding balances and dates.

---

## Data Types

The system processes various types of data, including:

- **Assets**: Information related to loan assets, such as loan identifiers, borrower details, and geographic information.
- **Amortisation**: Loan amortisation data, including outstanding balances and payment dates.
- **Collaterals**: Data related to collateralized assets.
- **Bond Info**: Information related to bonds, including interest rates, coupon rates, and shortfalls.
