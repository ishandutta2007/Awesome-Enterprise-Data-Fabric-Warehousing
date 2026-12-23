# Awesome-Enterprise-Data-Fabric-Warehousing

## Top Enterprise Data Fabric & Warehousing Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Cloud Data Warehouses, Data Virtualization & Logical Data Fabrics, MPP Analytical SQL Engines, Open Lakehouse Formats, Federated Querying & Active Metadata Governance*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Enterprise Data Fabric & Warehousing**. These platforms unify distributed enterprise data across multi-cloud warehouses, object-storage data lakes, and operational databases—combining high-concurrency Massively Parallel Processing (MPP) SQL warehouses, logical data virtualization without physical replication, ACID lakehouse table formats, active metadata catalogs, and self-service semantic models.



**Examples** include SAP Datasphere, Snowflake, Databricks, Google BigQuery, Amazon Redshift, Microsoft Fabric, Teradata VantageCloud, Denodo Platform, Starburst Galaxy, and Qlik Talend Cloud (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, federated SQL query engines & logical data fabrics (Trino, Presto, Apache Drill, Apache Calcite), high-speed MPP analytical warehouses (ClickHouse, StarRocks, Apache Doris, Greenplum/Cloudberry, DuckDB), open lakehouse table formats & catalogs (Apache Iceberg, Delta Lake, Apache Polaris, Unity Catalog OSS), and metadata governance suites (OpenMetadata, DataHub) — ideal for data architects, warehouse engineers, CDOs, and analytics platform teams.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Company Size (Valuation / Revenue) | Starting Tier Pricing | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Microsoft Fabric](https://microsoft.com)** | All-in-one SaaS analytics and data fabric platform consolidating OneLake multi-cloud storage, Synapse Data Warehouse, Real-Time Intelligence, Data Factory, and Power BI. | ~$3.1T+ market cap / ~$245B+ annual revenue (Microsoft) | **F2 Capacity:** ~$0.36/hr (~$262.80/mo always-on at $0.18/CU-hr) + OneLake storage ~$0.023/GB-mo | **60-day free trial** with F4/F64-equivalent capacity pool and 1 TB OneLake storage (Copilot/Private Link excluded) |
| **[Amazon Redshift](https://amazon.com)** | Cloud data warehouse service offering Redshift Serverless auto-scaling, RA3 managed storage, Redshift Spectrum for querying open S3 data lakes, and zero-ETL operational database integrations. | ~$2.3T+ market cap / ~$638B+ annual revenue (Amazon) | **Redshift Serverless:** $0.375/RPU-hr (4-RPU minimum = ~$1.50/hr active, billed per second) + $0.024/GB-mo storage | **90-day free trial** with **$300 in free credits** for new Redshift Serverless accounts (covers RPU compute & storage) |
| **[Google BigQuery](https://google.com)** | Serverless, petabyte-scale cloud data warehouse featuring BigQuery Omni cross-cloud analytics, BigLake unified lakehouse storage, built-in BI Engine caching, and BigQuery ML. | ~$2.2T+ market cap / ~$350B+ annual revenue (Alphabet/Google) | **On-Demand Compute:** $6.25 per TiB of data scanned (US multi-region) + $0.02/GiB-mo active storage | **Free-forever tier:** 1 TiB/month of on-demand query processing + 10 GiB/month of active logical storage |
| **[SAP Datasphere](https://sap.com)** | Enterprise data fabric solution delivering a unified business data layer across SAP and non-SAP sources with data virtualization, semantic modeling, catalog governance, and data marketplace sharing. | ~$300B+ market cap / ~$36B+ annual revenue (SAP) | **Capacity Units (CUs):** ~$12–$15 per CU/year (typical enterprise baseline starts around 4,300 CUs/yr) | **30-day guided basic trial** with pre-configured sample data; **SAP BTP Free Tier** offers permanent non-production sandbox with capped memory/compute |
| **[Databricks Data Intelligence Platform](https://databricks.com)** | Cloud lakehouse platform uniting Databricks SQL serverless warehousing, Delta Lake, Photon vectorized execution, Unity Catalog governance, and AI/BI Genie. | $236B valuation (Dec 2026) / $8B+ ARR | **Standard / Serverless SQL:** Starts around $0.07–$0.22/DBU (billed per second) + underlying cloud VM/storage costs | **14-day free trial** (~$400 DBU credits); **Community Edition (free forever)** on shared micro-hosted infrastructure with limited cluster/scheduling features |
| **[Snowflake AI Data Cloud](https://snowflake.com)** | Fully managed cloud data warehouse and data platform separating compute and storage for elastic multi-cluster concurrency, cross-cloud data sharing, Apache Iceberg support, and Cortex AI analytics. | ~$100B+ market cap / $4.68B annual revenue (FY26) | **Standard Edition:** $2.00 per credit (billed per second, 60s min) + ~$23–$40/TB-mo storage | **30-day free trial** with **$400 in free usage credits** (no credit card required; account suspends after 30 days or $400) |
| **[Starburst Galaxy](https://starburst.io)** | Fully managed, cloud-native federated SQL and Iceberg lakehouse analytics platform built on open-source Trino with fine-grained access control and cross-cloud query federation. | $3.35B valuation / $100M+ ARR | **Pro Tier:** Starts at $0.50 per credit (Enterprise $0.75/credit; Mission-Critical $1.00/credit) | **30-day Enterprise trial** with **$500 in credits**; downgrades to **free-forever tier** with up to 3 forever-free clusters |
| **[Qlik Talend Cloud (Data Integration & Fabric)](https://qlik.com)** | Enterprise data fabric and integration platform combining real-time Change Data Capture (CDC), automated data quality trust scores, data cataloging, and warehouse automation. | ~$3.0B private valuation / ~$750M–$1B est. annual revenue | **Starter Edition:** ~$500/month ($6,000/yr billed annually on AWS Marketplace, up to 50 GB/mo) | **14-day free trial** (no credit card required) with full access to core data integration and fabric features |
| **[Teradata VantageCloud](https://teradata.com)** | Hybrid and multi-cloud enterprise data warehouse and analytics platform engineered for high-concurrency mixed workloads, ClearScape in-database analytics, and open table formats. | ~$2.9B market cap / ~$1.6B–$1.7B annual revenue | **VantageCloud Lake Standard:** Starts at $4.80/hour + ~$23/TB-mo storage | **30-day evaluation** via sales/cloud marketplace private offer; **Vantage Express** free-forever local VM for developers |
| **[Denodo Platform](https://denodo.com)** | Industry-leading logical data management and data virtualization platform creating a unified semantic data fabric across disparate databases, cloud warehouses, SaaS APIs, and data lakes without moving data. | Private ($336M Series B) / ~$160M–$290M est. annual revenue | **Denodo Professional (AWS Marketplace):** Hourly pay-as-you-go VDP license (varies by EC2 instance size) + AWS compute/storage | **30-day free trial** via AWS/Azure/GCP marketplaces (underlying cloud infrastructure billed separately) |



## Open-Source GitHub Projects



- **[Trino (`trinodb/trino`)](https://github.com)**  

  Flagship high-concurrency distributed MPP SQL query engine powering modern open data fabrics—enabling fast federated SQL queries across Iceberg, Delta Lake, PostgreSQL, MySQL, MongoDB, Kafka, and S3 in place.



- **[Presto (`prestodb/presto`)](https://github.com)**  

  Linux Foundation open-source distributed SQL query engine originally created at Facebook for running interactive, low-latency analytical queries over petabyte-scale data lakes and federated sources.



- **[StarRocks (`StarRocks/starrocks`)](https://github.com)**  

  Next-generation open-source vectorized MPP analytical database featuring a cost-based optimizer, real-time mutable primary-key storage, and sub-second joins directly over Apache Iceberg and Hive lakes.



- **[Apache Doris (`apache/doris`)](https://github.com)**  

  High-concurrency, easy-to-operate open-source MPP real-time data warehouse built on vectorized C++ execution, inverted full-text indexes, materialized views, and federated lakehouse catalogs.



- **[ClickHouse (`ClickHouse/ClickHouse`)](https://github.com)**  

  Blazing-fast open-source column-oriented OLAP data warehouse utilizing SIMD vectorized query execution and aggressive columnar compression to analyze billions of rows in milliseconds.



- **[Apache Cloudberry (`apache/cloudberry` - MPP Postgres / Greenplum Successor)](https://github.com)**  

  Open-source Massively Parallel Processing (MPP) analytical data warehouse derived from PostgreSQL and Greenplum for enterprise petabyte-scale BI, SQL analytics, and in-database ML.



- **[Apache Iceberg (`apache/iceberg`)](https://github.com)**  

  Industry-standard open-source high-performance table format bringing ACID transactions, time travel, schema/partition evolution, and multi-engine interoperability to cloud object storage.



- **[Delta Lake (`delta-io/delta`) & Apache Hudi (`apache/hudi`)](https://github.com)**  

  Foundational open-source lakehouse storage frameworks providing ACID transactions, incremental upserts/CDC merges, and scalable metadata management on Apache Parquet.



- **[Apache Polaris (`apache/polaris`) & Unity Catalog OSS (`unitycatalog/unitycatalog`)](https://github.com)**  

  Vendor-neutral open-source lakehouse catalogs providing unified multi-engine governance, RBAC permissions, credential vending, and Iceberg REST APIs across Trino, Spark, Flink, and StarRocks.



- **[DuckDB (`duckdb/duckdb`)](https://github.com)**  

  Zero-dependency, vectorized in-process analytical SQL OLAP database capable of querying Parquet, Iceberg, PostgreSQL, MySQL, and S3 files directly on single nodes with extreme efficiency.



- **[Apache Drill (`apache/drill`)](https://github.com)**  

  Schema-free open-source SQL query engine supporting data virtualization across self-describing JSON, Parquet, Avro, NoSQL stores, and relational databases without upfront schema definitions.



- **[Apache Calcite (`apache/calcite`)](https://github.com)**  

  Foundational open-source dynamic data management and query optimization framework powering SQL parsing, cost-based planning, and federated data virtualization across dozens of data systems.



- **[OpenMetadata (`open-metadata/OpenMetadata`)](https://github.com)**  

  Unified open-source active metadata platform and data fabric catalog offering end-to-end column lineage, business glossaries, data quality profiling, and schema governance.



- **[DataHub (`datahub-project/datahub`)](https://github.com)**  

  Extensible, stream-based open-source metadata platform originally created at LinkedIn for enterprise data discovery, federated governance, impact analysis, and data mesh ownership.



- **[Cube (`cube-js/cube`)](https://github.com)**  

  Leading open-source universal semantic layer and headless BI engine sitting atop data warehouses and data fabrics to standardize KPIs, pre-aggregations, and row-level security.



- **[dbt Core (`dbt-labs/dbt-core`)](https://github.com)**  

  Standard open-source analytics engineering transformation framework enabling teams to build modular, version-controlled, tested SQL data marts inside cloud data warehouses.



- **[Airbyte (`airbytehq/airbyte`) & Debezium (`debezium/debezium`)](https://github.com)**  

  Flagship open-source ELT connector hub and log-based Change Data Capture (CDC) engine syncing operational databases and 350+ SaaS APIs into analytical warehouses.



- **[Apache Pinot (`apache/pinot`) & Apache Druid (`apache/druid`)](https://github.com)**  

  Distributed open-source real-time OLAP datastores engineered for ultra-low-latency streaming ingestion and high-concurrency analytical queries.



- **[MinIO (`minio/minio`)](https://github.com)**  

  High-performance, Kubernetes-native open-source S3-compatible object storage serving as the scalable, multi-cloud storage foundation for modern open data warehouses.



- **[Apache Superset (`apache/superset`) & Metabase (`metabase/metabase`)](https://github.com)**
