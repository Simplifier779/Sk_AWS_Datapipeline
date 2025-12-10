# Sk_AWS_Datapipeline

# AWS Mega Project – End-to-End Real-Time + Batch Data Platform

## 🚀 Overview

This project implements a **production-ready, enterprise-grade data platform** built entirely on AWS. It combines **real-time streaming**, **batch ETL**, **machine learning**, and **analytics serving layers** using a fully decoupled, event-driven architecture.

The goal is to demonstrate a complete scalable system that handles:

* Real-time IoT & microservice events
* Batch uploads from vendors and logs
* On-prem database migrations via DMS
* Automated orchestration using EventBridge & Step Functions
* Streaming ETL using AWS Glue
* Batch ETL using Glue / EMR
* Real-time serving using DynamoDB
* Analytics through Athena, Redshift, Power BI, and QuickSight
* Machine Learning using Amazon SageMaker

---

# 📌 Architecture Diagram

<img width="4929" height="2060" alt="image" src="https://github.com/user-attachments/assets/b6377e9a-fe98-4d3d-ac07-e90de69b2b1e" />


---

# 📂 Architecture Breakdown

# 1️⃣ Data Sources

### **IoT Devices**

* Send **real-time telemetry** and occasional **batch logs**.
* Real-time → Kinesis Streams
* Batch telemetry → Firehose → S3 Raw

### **Microservices**

* Emit business events such as orders, payments, user actions.
* Real-time → Kinesis Streams
* Logs/error dumps → Firehose → S3 Raw
* External users go through API Gateway while internal users can push directly.

### **Vendor Systems (SFTP)**

* Upload CSV/Excel reports daily using AWS Transfer Family.
* Lands directly in S3 Raw.

### **On-Prem Databases (RDS/Oracle/MySQL)**

* Migrated via AWS DMS.
* Full table + CDC → S3 Raw

---

# 2️⃣ Ingestion Layer

### **Amazon Kinesis Data Streams** (Real-Time Path)

Handles:

* IoT real-time events
* Microservices real-time events

Kinesis ensures ordered, durable, scalable event streams.

### **Amazon Kinesis Firehose** (Batch/Logs Path)

Handles:

* Logs
* Batch telemetry

Outputs directly to **S3 Raw**.

### **AWS Transfer Family (SFTP)**

Vendor provides daily files → stored in **S3 Raw**.

### **AWS DMS**

On-prem RDS/Oracle → S3 Raw (full + CDC).

All raw, untransformed data lands in **S3 Raw**.

---

# 3️⃣ Streaming ETL Layer

### **AWS Glue Streaming**

Consumes from **Kinesis Data Streams**.
Performs:

* Schema validation
* Cleaning & transformation
* Enrichment
* Deduplication
* Timestamp normalization

Outputs to:

* **Amazon DynamoDB** → real-time serving store
* **S3 Curated** → historical analytics

This provides both live views and clean historical data.

---

# 4️⃣ Batch ETL Layer

### **AWS Glue ETL Jobs / Amazon EMR**

Process all batch data from **S3 Raw**:

* Vendor files
* Firehose logs
* DMS tables & CDC
* Batch IoT/microservice logs

Transformations:

* Schema normalization
* Data cleaning
* Type enforcement
* Joins & enrichments
* Parquet conversion
* Partitioning

Outputs to **S3 Curated** (Gold Zone).

---

# 5️⃣ Orchestration Layer

### **Amazon EventBridge**

Triggers on **S3 Raw ObjectCreated** events.
Rules kick off the appropriate Step Functions workflow.

### **AWS Step Functions**

Coordinates multi-step workflows:

* Start Glue ETL
* Branching logic
* Retries & error handling
* Notifications

This ensures automated, fault-tolerant batch processing. All data is pushed to the file S3 Curated Bucket.

---

# 6️⃣ Serving / Consumption Layer

### **Amazon DynamoDB** (Real-Time Serving)

Stores:

* Latest state of IoT devices
* Latest microservice event state
* ML predictions
* Counters & aggregates

Microservices consume this for low-latency reads.

### **Amazon Athena**

Ad-hoc SQL queries directly on **S3 Curated**.
Serverless, cost-effective analytics.

### **Amazon Redshift**

Used for high-performance BI reporting.
Supports star-schema models, dashboards, and joins.

### **Amazon SageMaker**

Uses curated data from S3 for ML training.
Outputs predictions to DynamoDB.

### **Amazon QuickSight** / **Power BI Embedded**

Quicksight/BI dashboards powered by:

* Athena
* Redshift

---

# 7️⃣ Data Lake Zones

### **Raw Zone (S3 Raw)**

* Untouched data
* Firehose, DMS, vendor files, logs
* Immutable storage

### **Staging Zone**

Used if intermediate transformations are required.

### **Curated Zone (S3 Curated)**

* Fully cleaned
* Query-ready
* Partitioned Parquet
* Used by Athena, Redshift, SageMaker

---

# 🧠 End-to-End Flow Summary

1. **Data arrives** from IoT, microservices, vendors, and on-prem.
2. **Streaming data** goes through Kinesis → Glue Streaming.
3. **Batch data** lands in S3 Raw → processed by Glue/EMR.
4. Glue Streaming outputs to **DynamoDB + Curated**.
5. Glue/EMR outputs to **Curated**.
6. EventBridge triggers workflows → Step Functions orchestrates.
7. Data is consumed by Athena, Redshift, SageMaker, and BI tools.

# 📝 Tech Stack Summary

### Compute & ETL

* AWS Glue
* EMR
* Lambda

### Streaming

* Kinesis Streams
* Kinesis Firehose

### Storage

* S3 Raw / Staging / Curated
* DynamoDB

### Integration

* EventBridge
* Step Functions
* API Gateway
* Transfer Family
* DMS

### Analytics & ML

* Athena
* Redshift
* QuickSight
* Power BI Embedded
* SageMaker

---

# 🎯 Key Features

* Real-time ingestion + transformation
* Batch ingestion + ETL
* Automated orchestration
* Data lake with curated Parquet
* Real-time serving layer using DynamoDB
* ML integration with SageMaker
* Complete analytics stack

---
