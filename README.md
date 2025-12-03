# aws-portfolio-project-13-athena-datalake

AWS Athena Data Lake — Serverless SQL on S3
## 🎯 Project Objective
Build a lightweight **serverless data lake** using Amazon S3 and query structured data directly with **Amazon Athena** — no servers or databases required. This pattern enables rapid analytics with low cost and minimal operational overhead.
---
## 🏢 Business Context
A data engineering team needs to quickly explore customer event data stored in S3. Rather than provisioning a database or ETL pipelines, they use **Athena** to run SQL queries directly on the raw files — delivering insights within seconds.
---
## 🧱 Architecture Overview
+-------------------------+
 | AWS Cloud |
 | |
 | +-------------------+ |
 | | Amazon Athena | |
 | | Serverless SQL | |
 | +---------+---------+ |
 | | Query Data |
 | +------+-------+ |
 | | Amazon S3 | |
 | | Data Storage | |
 | +--------------+ |
 +-------------------------+
---
## 🛠 AWS Services Used
| Service | Purpose |
|--------|---------|
| Amazon S3 | Secure storage location for CSV files |
| Amazon Athena | Run SQL queries on S3 data |
| AWS Glue Data Catalog | Stores table metadata for queries |
---
## 🚀 Deployment Steps
### Step 1 — Create S3 Bucket & Upload Dataset
1. Open **S3 Console**
2. Create bucket:
athena-data-lake-<yourname>-us-east-2
3. Leave **Block Public Access = ON**
4. Upload dataset to:
/raw/customers.csv
---
### Step 2 — Create Athena Table from S3 Data
1. Open **Athena Console**
2. Select **Athena Engine v3**
3. Create a database:
```sql
CREATE DATABASE datalake;
Use Create Table from S3 wizard
Choose CSV format & map columns
Step 3 — Run SQL Queries
Example screenshots to capture:
SELECT * FROM datalake.customers LIMIT 10;
SELECT city, COUNT(*) AS total
FROM datalake.customers
GROUP BY city
ORDER BY total DESC;
SELECT AVG(age) FROM datalake.customers;
📸 Deployment Proof
Screenshots to include in /screenshots folder:
Proof Item
Screenshot
S3 bucket created
s3-bucket.png
CSV uploaded
customers-file.png
Athena DB + table created
athena-db.png
SQL query results
query-results.png

🧹 Cleanup Resources (Prevent Charges)
Delete tables & database:



 DROP TABLE datalake.customers;
DROP DATABASE datalake;




Empty & delete your S3 bucket
Delete Athena query results:



 s3://aws-athena-query-results-<account-id>-region/




📁 Repository Structure
aws-portfolio-project-12-athena-data-lake
├── README.md
├── sample-data/
│   └── customers.csv
├── screenshots/
│   ├── s3-bucket.png
│   ├── athena-db.png
│   ├── query-results.png
├── diagrams/
│   └── athena-architecture.png
└── cleanup.sh   (optional)
👤 Author
Andrew Kremmidas
 AWS Certified Solutions Architect – Associate
🏆 Skills Demonstrated
✔ Serverless analytics
 ✔ Data lake fundamentals
 ✔ SQL query layering
 ✔ AWS Glue Catalog usage
 ✔ Access security best practices
 ✔ Cost-aware cloud operations
---
### Next Uploads I Can Provide You
I will now send:
🟦 `customers.csv` dataset (so you can upload data to S3)  
🟦 `athena-architecture.png` diagram (ready for README diagrams folder)  
You can then upload screenshots as you complete the lab.
---
### Quick Confirmation
Where do you want the next 2 files delivered?
A️⃣ As downloadable attachments here  
B️⃣ Pre-staged in your GitHub repo via PR instructions  
C️⃣ Both A + B
Reply **A, B, or C** and I’ll deliver instantly.
AWS Athena Data Query — S3 Data Lake Mini-Project
🎯 Project Goal
Query structured data stored in Amazon S3 using Amazon Athena — without managing any servers. Demonstrates a modern serverless data lake pattern used in analytics workloads.
🏢 Business Scenario (Rewritten Professionally)
A data engineering team needs to analyze customer data stored in Amazon S3. Instead of loading data into a database or provisioning infrastructure, the team uses Amazon Athena to query S3 objects directly with SQL.
This enables low-cost, fast exploration of large datasets.
🧱 Architecture Overview
+-------------------------+
|      AWS Cloud          |
|                         |
|  +-------------------+  |
|  | Amazon Athena     |  |
|  | (Serverless SQL)  |  |
|  +---------+---------+  |
|            | Query the Data
|     +------+-------+
|     |   S3 Bucket  |
|     |   (Data)     |
|     +--------------+
|
+-------------------------+
Data stays in S3 — Athena simply reads it when you run queries. You only pay per query.
🛠 AWS Services Used
Service
Why
Amazon S3
Store dataset files
Amazon Athena
Run SQL queries directly on S3
AWS Glue Data Catalog
Table metadata storage

🚀 Deployment Steps
Step 1 — Create the S3 Bucket & Upload Data
Open AWS Console → S3
Click Create bucket
Name example:



 athena-data-lake-<yourname>-us-east-2




Block public access (keep default ON)
Upload a sample dataset — you can download the provided file:



 sample-data/customers.csv




📌 Recommended: Keep all data in a folder like:
/raw/customers.csv
Step 2 — Create Athena Table (via “Create Table from S3” Wizard)
Open Athena
Choose/query engine: Athena engine v3
Create database:



 CREATE DATABASE datalake;




New table → Create from S3 bucket data
Point to the path:



 s3://athena-data-lake-<yourname>-us-east-2/raw/




Choose CSV format
Define columns to match your dataset
Save & finish
Step 3 — Run SQL Queries
Example queries you should screenshot:
SELECT * FROM datalake.customers LIMIT 10;
SELECT city, COUNT(*) AS total
FROM datalake.customers
GROUP BY city
ORDER BY total DESC;
SELECT AVG(age) FROM datalake.customers;
📝 Screenshot Checklist
Upload into /screenshots/ folder:
Screenshot
Example
S3 bucket created
bucket list view
File in S3 (/raw/customers.csv)
upload success
Athena database creation
successful query
Query results table
table preview
Aggregation query
COUNT() / AVG() results

🧹 Cleanup (Avoid Charges)
Run after testing:
Delete Athena tables & database:



 DROP TABLE datalake.customers;
DROP DATABASE datalake;




Empty and delete S3 bucket
Delete unused Athena query results in:



 s3://aws-athena-query-results-<acct>/...




No other paid resources used. 💸
📁 Repository Structure
aws-athena-data-lake
├── README.md
├── sample-data/
│   └── customers.csv  ← upload to S3
├── screenshots/
│   ├── s3-bucket.png
│   ├── athena-database.png
│   └── query-result.png
└── diagrams/
    └── athena-architecture.png
👤 Author
Andrew Kremmidas
 AWS Certified Solutions Architect – Associate
