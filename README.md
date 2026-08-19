# Zomato Data Engineering Pipeline

A production-grade data engineering pipeline built with AWS S3, Snowflake, dbt, and Apache Airflow. This project demonstrates a modern cloud-native medallion architecture (Bronze-Silver-Gold) with AI-powered enrichment capabilities and self-service analytics.

## 📊 Architecture Overview

![Architecture Diagram](architecture-diagram.png)

The pipeline follows a medallion architecture pattern with the following layers:

### Data Flow Stages

| Layer | Purpose | Tools |
|-------|---------|-------|
| **SOURCE** | Raw Zomato dataset (7 CSV folders) | Python, S3 |
| **LAKE** | Raw data ingestion and storage | AWS S3, Snowpipe |
| **BRONZE** | Raw data copies with minimal transformations | Snowflake (COPY via storage integration) |
| **SILVER** | Cleaned, deduplicated, and typed data | dbt (DBT views with STAGING tables) |
| **GOLD** | Business-ready dimensional tables and facts | dbt (MARTS with incremental loads) |
| **SERVE** | End-user applications and dashboards | Streamlit, Snowsight, BI Tools, DAC |

## 🏗️ Architecture Diagram Details

```
Zomato Dataset (7 CSV folders)
├── country
├── users
├── restaurants
├── orders
├── order_items
├── menu
└── reviews
        ↓
    [LAKE - S3]  →  [BRONZE - Snowflake RAW]  →  [SILVER - Staging (dbt)]  →  [GOLD - MARTS (dbt)]  →  [SERVE - Applications]
        ↓
  [ORCHESTRATION: Apache Airflow]
        ↓
  [AI LANE: LLM Enrichment, RAG, Text-to-SQL]
```

## 🛠️ Technology Stack

### Core Infrastructure
- **AWS S3**: Data lake storage for raw CSV files
- **Snowflake**: Cloud data warehouse (RAW, STAGING, MARTS schemas)
- **Apache Airflow**: Workflow orchestration and scheduling
- **dbt (data build tool)**: Transformation orchestration and lineage

### AI & Advanced Features
- **gemini-3.6-flash**: LLM enrichment and text processing
- **Text Embedding**: models/gemini-embedding-001 for vector embeddings
- **RAG (Retrieval Augmented Generation)**: Q&A system over reviews
- **Text-to-SQL**: NL queries converted to SQL for warehouse access


### Foundation & Tools
- **Python**: Data processing and automation
- **Pandas**: Data manipulation
- **Snowflake**: Data warehouse
- **dbt**: Data transformation
- **gemini**: AI enrichment
- **Apache Airflow**: Orchestration


### DAG Overview

![Airflow DAG Run](airflow-dag-run.png)

The Airflow DAG (`zomato_dag`) executes the following tasks in order:

1. **reload_raw** - Upload raw CSV data from S3 to Snowflake BRONZE schema via Snowpipe
2. **dbt_build_core** - Transform BRONZE → SILVER (staging tables with cleaning & deduplication)
3. **enrich_reviews** - AI enrichment using OpenAI to summarize and classify reviews
4. **dbt_build_all** - Build all GOLD layer MARTS and dimensional tables

## 🧠 AI-Powered Features

### 1. LLM Enrichment
- **Input**: Raw review texts from the BRONZE layer
- **Process**: Summarizes reviews and extracts sentiment using OpenAI GPT-4o mini
- **Output**: Enriched review data stored in `AI_REVIEW_ENRICHED` table
- **Use Case**: Review insights in GOLD layer MARTS

### 2. RAG (Retrieval Augmented Generation)
- **Purpose**: Q&A system over restaurant reviews
- **Process**: 
  - Embeddings generated using `models/gemini-embedding-001`
  - Stored in vector database
  - User queries matched with relevant reviews
- **Output**: Grounded answers with source attribution (`rag_chat.py`)

### 3. Text-to-SQL
- **Purpose**: Natural language queries converted to SQL
- **Process**: NL input → SQL translation with dbt schema awareness
- **Security**: SELECT-only guard rails with DBT_ROLE execution context
- **Use Case**: Self-service analytics without SQL knowledge