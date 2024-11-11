The Makefile in this repository provides commands for setting up, building, and running various stages of the Deeploans Data Lakehouse ETL Pipeline. This page explains each target, the variables, and how to use the commands for effective data pipeline management.

---

#### **Variables**

| Variable        | Description                                                                                         |
|-----------------|-----------------------------------------------------------------------------------------------------|
| `PROJECT_ID`    | Your Google Cloud project ID.                                                                       |
| `REGION`        | The GCP region where resources will be created.                                                     |
| `PROJECT_NUMBER`| The project number retrieved using `gcloud` for setting up resources.                               |
| `CODE_BUCKET`   | GCS bucket where the code and dependencies will be stored.                                          |
| `RAW_BUCKET`    | GCS bucket for storing raw data.                                                                    |
| `DATA_BUCKET`   | GCS bucket for storing processed data.                                                              |
| `PHS_BUCKET`    | GCS bucket for Spark history logs.                                                                  |
| `APP_NAME`      | Application name, retrieved from `pyproject.toml`.                                                  |
| `VERSION_NO`    | Application version, retrieved using `poetry`.                                                      |
| `SRC_WITH_DEPS` | Directory for the source code with dependencies.                                                    |
| `DELTA_JAR_FILE`| JAR file for Delta Lake compatibility.                                                              |
| `dl_code`       | Unique deal identifier for identifying specific datasets.                                           |

---

#### **Targets (Commands)**

| Target                      | Description                                                                                         |
|-----------------------------|-----------------------------------------------------------------------------------------------------|
| [`help`](https://github.com/Algoritmica-ai/deeploans/wiki/_new#help)                      | Displays a help menu listing all targets with descriptions.                                         |
| [`setup`](https://github.com/Algoritmica-ai/deeploans/wiki/_new#setup)                     | Creates necessary GCS buckets and initializes a Hive metastore.                                     |
| [`setup_phs`](https://github.com/Algoritmica-ai/deeploans/wiki/_new#setup_phs)                 | Sets up a Persistent History Server for Spark job tracking.                                         |
| [`clean`](https://github.com/Algoritmica-ai/deeploans/wiki/_new#clean)                     | Cleans up any previous builds by removing the `dist` and `src_with_deps` directories.               |
| [`build`](https://github.com/Algoritmica-ai/deeploans/wiki/_new#build)                     | Packages the code and dependencies for deployment.                                                  |
| [`run_amortisation_profile_bronze`](https://github.com/Algoritmica-ai/deeploans/wiki/_new#run_amortisation_profile_bronze) | Submits a Dataproc job to process amortization data for the Bronze layer with profiling checks.|
| [`run_amortisation_bronze`](https://github.com/Algoritmica-ai/deeploans/wiki/_new#run_amortisation_bronze)    | Submits a Dataproc job to process raw amortization data for the Bronze layer.                      |
| [`run_amortisation_silver`](https://github.com/Algoritmica-ai/deeploans/wiki/_new#run_amortisation_silver)    | Submits a Dataproc job to transform Bronze layer data into Silver layer amortization data.         |

---

### **Command Descriptions**

Each target command has specific purposes in the ETL pipeline process:

#### `help`
This target prints out a list of all Makefile commands along with brief descriptions.

#### `setup`
Sets up the initial environment by creating necessary GCS buckets and a Hive metastore service.

- **Usage**: Run this command before other commands to set up required resources.

#### `setup_phs`
Sets up a Persistent History Server in GCP to store Spark job logs and monitor job history.

#### `clean`
Cleans up prior build artifacts, including the `dist` and `src_with_deps` directories.

#### `build`
Builds the Python package with dependencies and prepares it for deployment to GCS.

- **Explanation**: This target uses `poetry` to export dependencies, packages the code, and uploads it to the specified `CODE_BUCKET`.

#### `run_amortisation_profile_bronze`
Submits a Dataproc Serverless job to process the amortization data in the **Bronze** layer, applying profiling checks to ensure data quality.

- **Parameters**:
  - `--project`: Specifies the GCP project ID.
  - `--raw-bucketname`: The raw data bucket.
  - `--data-bucketname`: The processed data bucket.
  - `--source-prefix`: The path to the source data.
  - `--file-key`: Specifies the file being processed (`Amortization`).
  - `--stage-name`: Defines the pipeline stage (`profile_bronze_amortisation`).

#### `run_amortisation_bronze`
Processes the amortization data from the raw format into the **Bronze** layer format, applying basic transformations.

#### `run_amortisation_silver`
Transforms Bronze layer amortization data into **Silver** layer format, where data is cleaned and normalized for more efficient querying.

---

### **Example Usage**

To build and deploy the pipeline, you can run the following commands in order:

1. **Setup Buckets and Environment**:
   ```sh
   make setup
   make setup_phs
   ```

2. **Clean and Build Code**:
   ```sh
   make clean
   make build
   ```

3. **Run Pipeline Stages**:
   - **Run Bronze Layer Profiling**:
     ```sh
     make run_amortisation_profile_bronze
     ```
   - **Process Bronze Layer Data**:
     ```sh
     make run_amortisation_bronze
     ```
   - **Transform Bronze to Silver Layer**:
     ```sh
     make run_amortisation_silver
     ```

---

### **Notes**
- Make sure to update the placeholders (e.g., `PROJECT_ID`, `REGION`, `RAW_BUCKET`) with your actual values.
- Ensure `gcloud` and `poetry` are installed and configured correctly.