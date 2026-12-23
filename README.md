![Awesome Enterprise Data Fabric & Warehousing Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ihhandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Enterprise-Data-Fabric-Warehousing/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Enterprise-Data-Fabric-Warehousing?style=flat-square&color=gold" alt="GitHub Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Enterprise-Data-Fabric-Warehousing/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🏗️ Awesome Enterprise Data Fabric & Warehousing

> **Curated List of Top Enterprise Cloud Data Warehouses, Logical Data Fabrics, MPP Analytical SQL Engines, Open Lakehouse Formats & Active Metadata Governance Platforms**  
> *Last updated: December 2026*

This repository tracks notable **SaaS/commercial platforms** and **open-source GitHub projects** for **Enterprise Data Fabric & Data Warehousing**. These platforms unify distributed enterprise data across multi-cloud warehouses, object-storage data lakes, and operational databases—combining high-concurrency Massively Parallel Processing (MPP) SQL warehouses, logical data virtualization without physical replication, ACID lakehouse table formats (Apache Iceberg, Delta Lake, Apache Hudi), active metadata catalogs, and self-service semantic models.

Ideal for **data architects, analytics engineers, warehouse engineers, CDOs, and data platform teams** evaluating modern cloud data platforms or building self-hosted open lakehouses.

---

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global **Enterprise Data Warehousing & Data Fabric** market is estimated at **$35B–$45B+ annually** (growing at >20% CAGR), propelled by cloud migration, real-time analytics, and enterprise AI/LLM data readiness. The sector is **moderately concentrated** at the top—dominated by hyperscalers (Microsoft, AWS, Google) alongside independent leaders Snowflake and Databricks—while remaining **vibrantly fragmented** across specialized data virtualization, open lakehouse table formats, and high-speed MPP OLAP engines.

---

## ☁️ SaaS/Hosted Platforms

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

---

## 🔓 Open-Source GitHub Projects

*Sorted by GitHub stars (descending):*

- **[Apache Superset (`apache/superset`)](https://github.com/apache/superset)** [![GitHub stars](https://img.shields.io/github/stars/apache/superset?style=social&color=white)](https://github.com/apache/superset/stargazers)  
  Modern, enterprise-ready open-source data exploration and visualization platform supporting dozens of SQL data warehouses, Trino, ClickHouse, and DuckDB.

- **[MinIO (`minio/minio`)](https://github.com/minio/minio)** [![GitHub stars](https://img.shields.io/github/stars/minio/minio?style=social&color=white)](https://github.com/minio/minio/stargazers)  
  High-performance, Kubernetes-native open-source S3-compatible object storage serving as the scalable, multi-cloud storage foundation for modern open data warehouses.

- **[ClickHouse (`ClickHouse/ClickHouse`)](https://github.com/ClickHouse/ClickHouse)** [![GitHub stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  Blazing-fast open-source column-oriented OLAP data warehouse utilizing SIMD vectorized query execution and aggressive columnar compression to analyze billions of rows in milliseconds.

- **[Metabase (`metabase/metabase`)](https://github.com/metabase/metabase)** [![GitHub stars](https://img.shields.io/github/stars/metabase/metabase?style=social&color=white)](https://github.com/metabase/metabase/stargazers)  
  Simple, self-service open-source business intelligence and embedded analytics tool connecting directly to cloud data warehouses and lakehouses.

- **[Apache Spark (`apache/spark`)](https://github.com/apache/spark)** [![GitHub stars](https://img.shields.io/github/stars/apache/spark?style=social&color=white)](https://github.com/apache/spark/stargazers)  
  Unified open-source distributed analytics engine for large-scale data engineering, SQL warehousing, streaming, and machine learning across lakehouse formats.

- **[DuckDB (`duckdb/duckdb`)](https://github.com/duckdb/duckdb)** [![GitHub stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers)  
  Zero-dependency, vectorized in-process analytical SQL OLAP database capable of querying Parquet, Iceberg, PostgreSQL, MySQL, and S3 files directly on single nodes with extreme efficiency.

- **[Polars (`pola-rs/polars`)](https://github.com/pola-rs/polars)** [![GitHub stars](https://img.shields.io/github/stars/pola-rs/polars?style=social&color=white)](https://github.com/pola-rs/polars/stargazers)  
  Lightning-fast, multi-threaded DataFrame library and query engine written in Rust on Apache Arrow for high-throughput analytical pipelines.

- **[Apache Flink (`apache/flink`)](https://github.com/apache/flink)** [![GitHub stars](https://img.shields.io/github/stars/apache/flink?style=social&color=white)](https://github.com/apache/flink/stargazers)  
  Stateful distributed stream and batch processing framework powering real-time lakehouse ingestion, CDC pipelines, and streaming SQL.

- **[Airbyte (`airbytehq/airbyte`)](https://github.com/airbytehq/airbyte)** [![GitHub stars](https://img.shields.io/github/stars/airbytehq/airbyte?style=social&color=white)](https://github.com/airbytehq/airbyte/stargazers)  
  Flagship open-source ELT data integration platform with 350+ connectors syncing operational databases and SaaS APIs into analytical warehouses and lakehouses.

- **[Cube (`cube-js/cube`)](https://github.com/cube-js/cube)** [![GitHub stars](https://img.shields.io/github/stars/cube-js/cube?style=social&color=white)](https://github.com/cube-js/cube/stargazers)  
  Leading open-source universal semantic layer and headless BI engine sitting atop data warehouses and data fabrics to standardize KPIs, pre-aggregations, and row-level security.

- **[QuestDB (`questdb/questdb`)](https://github.com/questdb/questdb)** [![GitHub stars](https://img.shields.io/github/stars/questdb/questdb?style=social&color=white)](https://github.com/questdb/questdb/stargazers)  
  High-performance open-source time-series and analytical SQL database engineered for ultra-fast ingestion and sub-second time-windowed queries.

- **[Presto (`prestodb/presto`)](https://github.com/prestodb/presto)** [![GitHub stars](https://img.shields.io/github/stars/prestodb/presto?style=social&color=white)](https://github.com/prestodb/presto/stargazers)  
  Linux Foundation open-source distributed SQL query engine originally created at Facebook for running interactive, low-latency analytical queries over petabyte-scale data lakes and federated sources.

- **[Apache Doris (`apache/doris`)](https://github.com/apache/doris)** [![GitHub stars](https://img.shields.io/github/stars/apache/doris?style=social&color=white)](https://github.com/apache/doris/stargazers)  
  High-concurrency, easy-to-operate open-source MPP real-time data warehouse built on vectorized C++ execution, inverted full-text indexes, materialized views, and federated lakehouse catalogs.

- **[OpenMetadata (`open-metadata/OpenMetadata`)](https://github.com/open-metadata/OpenMetadata)** [![GitHub stars](https://img.shields.io/github/stars/open-metadata/OpenMetadata?style=social&color=white)](https://github.com/open-metadata/OpenMetadata/stargazers)  
  Unified open-source active metadata platform and data fabric catalog offering end-to-end column lineage, business glossaries, data quality profiling, and schema governance.

- **[dbt Core (`dbt-labs/dbt-core`)](https://github.com/dbt-labs/dbt-core)** [![GitHub stars](https://img.shields.io/github/stars/dbt-labs/dbt-core?style=social&color=white)](https://github.com/dbt-labs/dbt-core/stargazers)  
  Standard open-source analytics engineering transformation framework enabling teams to build modular, version-controlled, tested SQL data marts inside cloud data warehouses.

- **[Apache Druid (`apache/druid`)](https://github.com/apache/druid)** [![GitHub stars](https://img.shields.io/github/stars/apache/druid?style=social&color=white)](https://github.com/apache/druid/stargazers)  
  Distributed open-source real-time analytics database designed for sub-second OLAP queries on high-concurrency event streams and historical data.

- **[Trino (`trinodb/trino`)](https://github.com/trinodb/trino)** [![GitHub stars](https://img.shields.io/github/stars/trinodb/trino?style=social&color=white)](https://github.com/trinodb/trino/stargazers)  
  Flagship high-concurrency distributed MPP SQL query engine powering modern open data fabrics—enabling fast federated SQL queries across Iceberg, Delta Lake, PostgreSQL, MySQL, MongoDB, Kafka, and S3 in place.

- **[Debezium (`debezium/debezium`)](https://github.com/debezium/debezium)** [![GitHub stars](https://img.shields.io/github/stars/debezium/debezium?style=social&color=white)](https://github.com/debezium/debezium/stargazers)  
  Distributed open-source log-based Change Data Capture (CDC) platform streaming row-level database changes into data lakes and warehouses in real time.

- **[DataHub (`datahub-project/datahub`)](https://github.com/datahub-project/datahub)** [![GitHub stars](https://img.shields.io/github/stars/datahub-project/datahub?style=social&color=white)](https://github.com/datahub-project/datahub/stargazers)  
  Extensible, stream-based open-source metadata platform originally created at LinkedIn for enterprise data discovery, federated governance, impact analysis, and data mesh ownership.

- **[StarRocks (`StarRocks/starrocks`)](https://github.com/StarRocks/starrocks)** [![GitHub stars](https://img.shields.io/github/stars/StarRocks/starrocks?style=social&color=white)](https://github.com/StarRocks/starrocks/stargazers)  
  Next-generation open-source vectorized MPP analytical database featuring a cost-based optimizer, real-time mutable primary-key storage, and sub-second joins directly over Apache Iceberg and Hive lakes.

- **[Apache DataFusion (`apache/datafusion`)](https://github.com/apache/datafusion)** [![GitHub stars](https://img.shields.io/github/stars/apache/datafusion?style=social&color=white)](https://github.com/apache/datafusion/stargazers)  
  Extensible, high-performance query execution framework written in Rust using Apache Arrow as its in-memory format for building custom SQL engines and lakehouse tools.

- **[Apache Iceberg (`apache/iceberg`)](https://github.com/apache/iceberg)** [![GitHub stars](https://img.shields.io/github/stars/apache/iceberg?style=social&color=white)](https://github.com/apache/iceberg/stargazers)  
  Industry-standard open-source high-performance table format bringing ACID transactions, time travel, schema/partition evolution, and multi-engine interoperability to cloud object storage.

- **[RisingWave (`risingwavelabs/risingwave`)](https://github.com/risingwavelabs/risingwave)** [![GitHub stars](https://img.shields.io/github/stars/risingwavelabs/risingwave?style=social&color=white)](https://github.com/risingwavelabs/risingwave/stargazers)  
  Postgres-compatible distributed SQL streaming database for real-time event processing, continuous materialized views, and lakehouse ingestion.

- **[Delta Lake (`delta-io/delta`)](https://github.com/delta-io/delta)** [![GitHub stars](https://img.shields.io/github/stars/delta-io/delta?style=social&color=white)](https://github.com/delta-io/delta/stargazers)  
  Open-source lakehouse storage framework providing ACID transactions, scalable metadata handling, and unified batch/streaming on Apache Parquet.

- **[Apache Hudi (`apache/hudi`)](https://github.com/apache/hudi)** [![GitHub stars](https://img.shields.io/github/stars/apache/hudi?style=social&color=white)](https://github.com/apache/hudi/stargazers)  
  Open-source transactional data lakehouse platform optimized for incremental upserts, CDC merges, and record-level indexing on cloud storage.

- **[Apache Pinot (`apache/pinot`)](https://github.com/apache/pinot)** [![GitHub stars](https://img.shields.io/github/stars/apache/pinot?style=social&color=white)](https://github.com/apache/pinot/stargazers)  
  Distributed open-source real-time OLAP datastore engineered for ultra-low-latency streaming ingestion and high-concurrency user-facing analytical queries.

- **[lakeFS (`treeverse/lakeFS`)](https://github.com/treeverse/lakeFS)** [![GitHub stars](https://img.shields.io/github/stars/treeverse/lakeFS?style=social&color=white)](https://github.com/treeverse/lakeFS/stargazers)  
  Open-source Git-like data version control for object-storage data lakes, enabling zero-copy branching, atomic commits, and reproducible lakehouse pipelines.

- **[Apache Calcite (`apache/calcite`)](https://github.com/apache/calcite)** [![GitHub stars](https://img.shields.io/github/stars/apache/calcite?style=social&color=white)](https://github.com/apache/calcite/stargazers)  
  Foundational open-source dynamic data management and query optimization framework powering SQL parsing, cost-based planning, and federated data virtualization across dozens of data systems.

- **[Unity Catalog OSS (`unitycatalog/unitycatalog`)](https://github.com/unitycatalog/unitycatalog)** [![GitHub stars](https://img.shields.io/github/stars/unitycatalog/unitycatalog?style=social&color=white)](https://github.com/unitycatalog/unitycatalog/stargazers)  
  Open-source universal catalog for data and AI, providing unified governance across tables, volumes, and AI models with Iceberg and Delta interoperability.

- **[Apache Polaris (`apache/polaris`)](https://github.com/apache/polaris)** [![GitHub stars](https://img.shields.io/github/stars/apache/polaris?style=social&color=white)](https://github.com/apache/polaris/stargazers)  
  Vendor-neutral open-source Iceberg REST catalog providing multi-engine governance, RBAC permissions, and credential vending across Trino, Spark, Flink, and StarRocks.

- **[Apache Drill (`apache/drill`)](https://github.com/apache/drill)** [![GitHub stars](https://img.shields.io/github/stars/apache/drill?style=social&color=white)](https://github.com/apache/drill/stargazers)  
  Schema-free open-source SQL query engine supporting data virtualization across self-describing JSON, Parquet, Avro, NoSQL stores, and relational databases without upfront schema definitions.

- **[Apache Cloudberry (`apache/cloudberry`)](https://github.com/apache/cloudberry)** [![GitHub stars](https://img.shields.io/github/stars/apache/cloudberry?style=social&color=white)](https://github.com/apache/cloudberry/stargazers)  
  Open-source Massively Parallel Processing (MPP) analytical data warehouse derived from PostgreSQL and Greenplum for enterprise petabyte-scale BI, SQL analytics, and in-database ML.

---

## ⭐ Star History
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Enterprise-Data-Fabric-Warehousing&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Enterprise-Data-Fabric-Warehousing&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Enterprise Data Fabric & Warehousing**! 🙏  
If you find this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** and contribute new platforms, benchmarks, or updates via Pull Request
- 📢 **Share** it with your data engineering and architecture teams
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing curation and maintenance!
