
# **1️⃣ Project 1: Sales Data Ingestion and Reporting Pipeline**

# **Data Ingestion and Processing Architecture for Sales Analytics**

A robust Sales Data Processing architecture enables retailers to transform raw transactional, inventory, and product data into accurate, business-ready insights. This project implements a modern, scalable Azure-based data engineering solution designed for batch and streaming data, ensuring timely and trusted reporting.

---

## **Understanding the Sales Data Landscape**

Sales operations generate large volumes of data from across multiple systems:

* **POS transactions** from stores
* **Inventory updates** from warehouses
* **Product master data** from ERP
* **Promotions & pricing** from business teams
* **Online orders** from ecommerce platforms

To process this diverse data, the architecture integrates **Azure Data Factory, Event Hub, Databricks, ADLS Gen2, and Synapse Analytics**.

---

## **High-Level Architecture**

```mermaid
graph TD
    A[Sales Data Sources] --> B[Bronze Layer]
    B --> C[Silver Layer]
    C --> D[Gold Layer]

    subgraph "Sales Data Sources"
    E[POS Transactions]
    F[Product Master]
    G[Inventory Updates]
    H[Pricing & Discounts]
    I[Online Orders]
    end

    subgraph "Processing Layers"
    B
    C
    D
    end
```

---

# **Data Sources and Their Characteristics**

### **1. POS Transactions**

* Source: SQL Server / MySQL
* Highly structured, high volume
* Requires watermark-based incremental loading
* Used for store-level sales reporting

### **2. Inventory System**

* Source: Oracle / PostgreSQL
* Contains stock levels, movements, warehouse transfers
* Batch load every 2–4 hours

### **3. Product Master**

* Source: REST APIs / ERP system
* Semi-structured JSON
* Updated daily

### **4. Online Orders**

* Source: Web APIs
* Real-time event-based ingestion

---

# **Data Ingestion Architecture**

```mermaid
flowchart LR
    A[Batch Sources] --> B[Azure Data Factory]
    C[Streaming Sources] --> D[Event Hub]
    B --> E[ADLS Gen2]
    D --> F[Stream Analytics]
    F --> E
```

---

## **Bronze Layer Implementation (Raw Layer)**

### **Data Organization**

```
/bronze
    /pos
        /yyyy/mm/dd/file.snappy.parquet
    /inventory
        /yyyy/mm/dd/file.parquet
    /product_master
        /yyyy/mm/dd/file.json
    /online_orders
        /yyyy/mm/dd/file.json
```

### **File Formats**

* Structured – **Parquet**
* Semi-Structured – **JSON**
* Logs – **CSV**

---

# **Azure Data Factory Pipeline Architecture**

```mermaid
graph TD
    S1[SQL Server] --> P1[Copy Activity]
    S2[Oracle DB] --> P1
    S3[REST API] --> P1

    P1 --> ST1[Landing Zone - Blob]
    ST1 --> P2[Data Flow / Transform]
    P2 --> D1[ADLS Bronze/Silver]

    P3[Lookup Tables] --> P4[ForEach Table Loop]
    P4 --> D2[Synapse Analytics]
```

---

# **Silver Layer: Cleansing & Transformations**

```mermaid
flowchart TB
    A[Raw Bronze Data] --> B[Schema Validation]
    B --> C[Null Handling]
    C --> D[Deduplication]
    D --> E[Standardization]
    E --> F[Processed Silver Data]
```

### **Transformations performed**

* Null and error value handling
* Deduplication using POS transaction keys
* Data type normalization
* Currency, timestamp, and pricing standardization

---

# **Gold Layer – Business Ready Sales Models**

```mermaid
flowchart LR
    A[Silver Data] --> B[Aggregation Engine]
    B --> C[Sales Business Model]
    C --> D[Power BI Reports]
```

### **Fact & Dimension Models**

* **FactSales**
* **FactInventoryMovement**
* **DimStore**
* **DimCustomer**
* **DimProduct**
* **DimDate**

---

# **Use Cases Delivered**

* Daily Sales Reporting
* Weekly Store-wise Performance
* Trending Analysis & YoY Growth
* Inventory vs Sales Correlation
* Online vs Offline Sales Dashboard

---

---

# **2️⃣ Project 2: Customer Data Platform Enhancement**

# **Modern Customer Data Processing & 360° Profiling Architecture**

This project focuses on enhancing the **Customer Data Platform (CDP)** to unify customer information from multiple sources and build a 360-degree view for personalized marketing, behavior analysis, and improved customer engagement.

---

## **Understanding Customer Data Landscape**

Customer data originates from diverse systems:

* CRM databases
* Loyalty program applications
* E-commerce profiles
* Call center logs
* Marketing tools
* Feedback platforms

This data is often inconsistent, duplicate, or incomplete—requiring strong cleansing and identity resolution.

---

# **Overall Architecture**

```mermaid
graph TD
    A[Customer Data Sources] --> B[Bronze Layer]
    B --> C[Identity Resolution Layer]
    C --> D[Silver Layer]
    D --> E[Gold Layer]

    subgraph "Customer Data Sources"
    X1[CRM]
    X2[Loyalty Program]
    X3[Ecommerce]
    X4[Marketing APIs]
    X5[Support Tickets]
    end
```

---

# **Bronze Layer Implementation**

### **Raw Data Landing Structure**

```
/bronze/customer
    /crm
    /loyalty
    /ecommerce
    /marketing
    /support
```

---

# **Identity Resolution Layer**

(Important part of Customer 360)

```mermaid
flowchart LR
    A[Raw Customer Data] --> B[Standardization]
    B --> C[Matching Rules]
    C --> D[Merge Algorithms]
    D --> E[Unified Customer Profile]
```

### **Data Matching Rules Example**

* Phone + Email
* Name + Address
* Device ID + Account ID

### **Outputs**

* **Golden Customer Record**
* **Household Mapping**
* **Customer Lifetime Value**

---

# **Silver Layer – Customer Cleansing & Standardization**

```mermaid
graph TB
    A[Unified Data] --> B[Missing Value Treatment]
    B --> C[Data Type Correction]
    C --> D[Survivorship Rules]
    D --> E[Standardized Silver Data]
```

---

# **Gold Layer – CDP Analytical Models**

```mermaid
flowchart LR
    A[Silver Data] --> B[Customer Scoring Engine]
    B --> C[Segmentation Models]
    C --> D[Marketing Activation Layer]
```

### **Analytical Models created**

* Customer Segmentation (RFM)
* Churn Prediction
* Potential Buyer Scoring
* Campaign Targeting Dataset
* Customer Lifetime Value (CLTV)

---

# **Downstream Consumption**

```mermaid
flowchart LR
    A[Gold Customer Data] --> B[Power BI Dashboards]
    A --> C[Marketing Tools]
    A --> D[Recommendation Systems]
    A --> E[CRM Applications]
```

---

# **Delivered Business Outcomes**

* Reduced customer duplicates by **~40%**
* Improved targeted marketing accuracy
* Enabled personalized communications
* Created real-time customer dashboards
* Increased campaign ROI with enriched data

---


