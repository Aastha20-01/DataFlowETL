# ETL Project with Docker & Airflow

## Overview
This ETL (Extract, Transform, Load) project automates data processing using **Apache Airflow** in a **Dockerized environment**. It extracts data from multiple sources, transforms it, and loads it into the target database for analytics and reporting.

---

## Features
- **Data Extraction**: Pulls data from multiple sources including JSON files and databases.  
- **Data Transformation**: Cleans, formats, and processes data to ensure consistency and usability.  
- **Data Loading**: Loads processed data into the target database (e.g., MongoDB, SQL).  
- **Airflow DAGs**: ETL workflows are orchestrated using Airflow DAGs.  
- **Dockerized Environment**: Runs smoothly in containers, ensuring reproducibility and easy deployment.  
- **Logging & Monitoring**: Airflow UI provides DAG monitoring and logging.

---

## Tech Stack
- **Programming Language**: Python / PySpark  
- **Workflow Orchestration**: Apache Airflow  
- **Containerization**: Docker & Docker Compose  
- **Databases**: MongoDB, SQL Server / SQLite (local MinIO bucket used as database)  
- **Libraries & Tools**: Pandas, JSON, Logging  

---

## Project Structure

- **DataFlowETL/**
  - **dags/** – Airflow DAGs
  - **jobs/** – Job files for ETL
  - **DockerFile/** – Docker & Docker Compose setup
  - **README.md** – Project documentation


## Setup & Installation

1. **Clone the repository**:  
git clone <repo-url>
cd DataFlowETL

2. Start Docker containers:
Make sure Docker and Docker Compose are installed. Then run:
docker-compose up -d

3. Access Airflow UI:
Open your browser and go to http://localhost:8080 to monitor and trigger DAGs.

4. Configure Database Connection:
Update Airflow connections or the Dockerfile to match your environment.
