# 🧠 AWS Lambda ETL Pipeline (Serverless Data Transformation)

This project demonstrates a **serverless ETL (Extract, Transform, Load)** workflow using **AWS Lambda, Amazon S3, and Python**.  
The pipeline automatically processes CSV files uploaded to an S3 bucket, applies data cleaning and transformation logic, and writes the processed output into a separate S3 directory.

---

## 🏗️ Architecture Overview

This solution follows a fully serverless process:

- A CSV file is uploaded to an S3 bucket.
- The upload event triggers an AWS Lambda function.
- Lambda reads the file, transforms the data, and saves the cleaned file back to S3.

---

## ⚙️ How It Works

1. Upload a raw CSV file to the `input/` folder of the S3 bucket.  
2. An **S3 Event Trigger** automatically invokes the **AWS Lambda** function.  
3. The Lambda function reads the CSV using `boto3` and Python’s `csv` module.  
4. The script applies several transformations:
   - Converts `date` from `MM/DD/YYYY` → `YYYY-MM-DD`
   - Replaces all `volume < 100,000` values with `'N/A'`
   - Fixes `low = 0` by replacing it with `(open + close) / 2`
   - Adds `close_pct_change` (percentage difference between open and close)
   - Adds `created_at` timestamp
5. The transformed CSV is saved to the `output/` folder using the same filename.

---

## 🧮 Example Input File

**File:** `test_lambda.csv` (placed in `input/`)

```csv
date,open,high,low,close,volume
11/01/2024,100,120,0,110,50000
11/02/2024,110,130,105,125,200000
