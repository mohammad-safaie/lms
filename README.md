# Learning Management System Simulation (LMS-Sim)

A **Learning Management System (LMS) simulation** demonstrating a full end-to-end data engineering pipeline. This project simulates student interactions with an educational platform, processes data in real-time, and visualizes analytics through dashboards. It integrates **PostgreSQL, Debezium, Kafka, Apache Spark, ClickHouse, Apache Superset, and Airflow**, all in a Dockerized environment.

---

## Project Description

This project simulates an LMS platform and is designed for learning **real-time ETL pipelines** and data engineering workflows. The PostgreSQL database contains predefined data for entities such as:

* `users` (instructor)
* `course` and `category`
* `exam`, `lesson`

A Python script `user_flow.py` simulates the **student journey**:

1. Registers a new user with a student role
2. Enrolls the student in courses
3. Simulates payments for courses
4. Tracks lesson participation
5. Records exam results and issues certificates

The script is scheduled via **Airflow** to run every 10 seconds, continuously generating activity data.

The pipeline works as follows:

1. **Debezium** monitors PostgreSQL for changes and publishes them to **Kafka**.
2. **Spark Structured Streaming** consumes Kafka topics, transforms the data, and loads it into **ClickHouse**.
3. **Apache Superset** connects to ClickHouse to visualize dashboards of whatever you want to make report from.

---

## Architecture


user_flow.py (simulates student activity) --> PostgreSQL
                                          |
                                          v
                                   Debezium (CDC)
                                          |
                                          v
                                        Kafka
                                          |
                                          v
                                Spark Structured Streaming
                                          |
                                          v
                                     ClickHouse
                                          |
                                          v
                                     Superset Dashboards


* **user_flow.py**: Inserts simulated student actions into PostgreSQL.
* **PostgreSQL**: Source of truth for the LMS data.
* **Debezium**: Captures PostgreSQL changes and streams them to Kafka.
* **Kafka**: Messaging system for streaming events.
* **Spark Streaming**: Processes and transforms the streaming data.
* **ClickHouse**: Analytical database for fast queries.
* **Superset**: Dashboard and reporting tool.
* **Airflow**: Orchestrates the execution of `user_flow.py` and schedules it repeatedly.

---

## Project Structure

.
├── airflow/                 # Airflow DAGs, plugins, logs, Dockerfile
│   └── dags/
│       ├── user_flow_dag.py
│       └── python_data_generator/
│           └── user_flow.py
├── clickhouse/              # ClickHouse Dockerfile and init SQL
├── connect-plugins/         # Debezium PostgreSQL connector jar
├── kafka-consumer/          # Spark streaming consumer code
├── postgres-db/             # PostgreSQL Dockerfile and init scripts
├── scripts/                 # Helper scripts (Debezium registration)
├── superset/                # Superset Dockerfile and init scripts
├── docker-compose.yml       # Docker Compose file for entire stack
└── ERD and Schema.pdf       # Database schema and ERD diagrams


---

## Prerequisites

* Docker >= 24.x
* Docker Compose >= 2.x

---

## Setup & Run

1. **Clone the repository**:

```bash
git clone https://github.com/mohammad-safaie/lms.git
cd lms
```

2. **Set environment variables** in a `.env` file or update `docker-compose.yml` as needed.

3. **Start the full stack**:

```bash
docker-compose up --build -d
```

4. **Access UIs**:

   * Airflow: [http://localhost:8080](http://localhost:8080)
   * Superset: [http://localhost:8088](http://localhost:8088)

