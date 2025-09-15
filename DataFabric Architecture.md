# CLOUDERA DATA PLATFORM (CDP) AND OPEN SOURCE TO BUILD DATA FABRIC ARCHITECTURE

```mermaid

flowchart LR
  %% Sources & Producers
  subgraph SOURCES
    DB[(Relational DBs / OLTP)]
    APPS[(Custom Apps / APIs)]
    STREAMS[(Kafka Topics / NiFi Flows)]
    HIVE[(Hive / Impala)]
  end

  %% Ingest & Processing
  DB -->|Sqoop / JDBC| NIFI[NiFi / Sqoop]
  APPS -->|API / Connectors| NIFI
  STREAMS -->|Kafka| KAFKA[Apache Kafka]
  NIFI --> HDFS[(HDFS / HIVE)]
  KAFKA --> SPARK[Spark Streaming / Batch]
  SPARK --> HDFS

  %% Orchestration & CI/CD
  AIRFLOW[Apache Airflow] -.-> NIFI
  AIRFLOW -.-> SPARK
  AIRFLOW -.-> KAFKA

  %% Lineage & Catalog
  HIVE -->|DDL / metastore events| ATLAS[Apache Atlas]
  SPARK -->|"Atlas Hook (process events)"| ATLAS
  NIFI -->|Reporting / Hooks| ATLAS
  KAFKA -->|Connectors / Hooks| ATLAS

  %% Governance & Enforcement
  ATLAS -->|classification & tags| RANGER[Apache Ranger]
  RANGER -->|enforce| HDFS
  RANGER -->|enforce| HIVE
  RANGER -->|enforce| KAFKA

  %% Discovery UX
  ATLAS -->|metadata export / API| METAETL[Metadata ETL - Airflow]
  METAETL --> AMUNDSEN[Amundsen Catalog]
  AMUNDSEN --> USER[Analyst / Data Scientist]

  %% Observability & Logging
  PROM[Prometheus] --> GRAFANA[Grafana]
  CM[Cloudera Manager] --> PROM
  LOGS[ELK / EFK] --> GRAFANA

  %% Security / Secrets
  VAULT[HashiCorp Vault] -.-> NIFI
  VAULT -.-> AIRFLOW
```

## Short Explanation / Integration Points

**Automatic metadata & lineage capture:** Atlas receives metadata from integrated components (Hive metastore, Spark via Atlas hook, NiFi reporting tasks, Kafka connectors). This is automatic for supported components once hooks are correctly configured.

Policy enforcement: Atlas classifications feed into Ranger (or Ranger reads tags) and Ranger enforces RBAC/masking on HDFS, Hive, Kafka. You’ll typically automate policy generation via scripts or Airflow jobs.

Discovery layer for users: Amundsen is the friendly search/discovery front-end. A small Metadata ETL job (Airflow) exports curated Atlas metadata into Amundsen (or extracts from Hive metastore + usage logs) so analysts get fast search and ownership metadata.

Observability: Cloudera Manager + Prometheus/Grafana provides pipeline/cluster metrics; ELK/EFK aggregates logs.

Secrets & security: HashiCorp Vault for safely storing service credentials, Kerberos for authentication; Ranger + Atlas for authorization & classification.
