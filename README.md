# Azure Data Factory: End-to-End Data Engineering Project

## Overview

This repository contains the ARM templates and JSON definitions for an Azure Data Factory (ADF) project. The pipeline is designed to orchestrate data ingestion from both on-premises file servers and external APIs, process the data through Silver and Gold transformation layers, and ultimately load the refined data into an Azure SQL Database.

---

## Architecture

This project follows a **Medallion data architecture pattern**:

- **Bronze (Raw):** Ingests raw data from APIs and On-Premise environments.
- **Silver (Cleansed):** Cleans, filters, and standardizes the data.
- **Gold (Curated):** Aggregates and models the data for business intelligence and reporting.

---

## Project Components

### Pipelines

The orchestration logic is broken down into the following pipelines:

- **parent.json:** The master pipeline that triggers and orchestrates the execution of underlying child pipelines.
- **api_ingestion.json:** Handles the extraction of data from external REST APIs.
- **onprem_ingestion.json:** Extracts CSVs and other flat files from on-premises file servers.
- **silverlayer.json:** Orchestrates the data flow to clean and transform raw data into the Silver tier.
- **goldlayer.json:** Orchestrates the data flow to aggregate Silver data into business-ready Gold datasets.
- **sqltodatabase.json:** Loads the final curated datasets into the Azure SQL Database.

---

### Data Flows

Mapping Data Flows are used for code-free data transformation:

- **ds_silver_src.json:** Data transformations applied to bring raw ingestion data up to Silver-layer standards.
- **gold_flow.json:** Business logic, joins, and aggregations applied to create the Gold-layer reporting tables.

---

### Linked Services

Connection strings and authentication for external resources:

- **FileServer1:** Connection to the on-premises file server.
- **adfhrdiaystorageaccount:** Azure Data Lake Storage / Blob Storage for staging data between layers.
- **adfprojectsql:** Azure SQL Database connection for the final data warehouse.
- **hridaygithub:** GitHub integration for source control.

---

### Integration Runtimes

- **hridayspc.json:** A Self-Hosted Integration Runtime (SHIR) configured to securely bridge the on-premises network (FileServer1) with Azure.

---

### Datasets

Defines the data structures across the pipeline, including:

#### Source Data

- ds_airlines_src
- ds_airport_src
- ds_flight_src
- ds_passenger_src
- onpremCSVs

#### Transactional Data

- ds_factbookings
- ds_factbookings_src

#### SQL Destinations

- sqldata
- sqldatacsv
- sqlempty

#### Metadata & Lookups

- csvmeta
- dslookup
- gitjson

---

## Deployment Instructions

### Prerequisites

- An active Azure Subscription.
- An existing Azure Data Factory instance.
- A configured Self-Hosted Integration Runtime installed on your local/on-premise machine matching the **hridayspc** configuration.

### Source Control Integration

Connect your ADF instance to this GitHub repository using the **hridaygithub** linked service settings.

Alternatively, import the JSON files directly into your ADF authoring canvas.

### Update Linked Services

Navigate to:

**Manage > Linked Services**

Update the credentials, endpoints, and authentication methods for your:

- Storage Account
- SQL Database
- File Server

### Publish

Validate the components and click **Publish All** to save the resources to your Data Factory service.
