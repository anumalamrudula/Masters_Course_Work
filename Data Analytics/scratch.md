## 1. Resume-Based Kickoff Questions (Behavioral + Deep Dive)

**Goal:** Build rapport, verify experience, and evaluate depth on the two strongest technical items.

### Infor Internship (Telemetry / Observability Pipeline)

**Kickoff:**
> “Can you walk me through the telemetry pipeline you built during your internship at Infor?”

**Level 1 Follow-ups:**
- What were the main requirements or challenges from the production microservice you were pulling data from?
- Why did you choose InfluxDB? What were the trade-offs you considered between InfluxDB and Prometheus for this use case?
- Walk me through the high-level architecture: from the Java/Spring Boot service → ingestion → storage → visualization.

**Level 2 (Deeper Evaluation):**
- You mentioned investigating push vs pull-based telemetry. What were the pros/cons you found in terms of reliability, back-pressure, and data completeness? Which one did you ultimately recommend and why?
- How did you design the metric schema and tag/label strategy? How did you balance cardinality vs query performance and storage cost?
- Tell me about a bug, failure, or production issue you faced in this pipeline and how you debugged/fixed it.
- How did you handle schema evolution or long-term evolvability of the data model?

---

### KTH Bachelor Thesis (Operating Systems Research)

**Kickoff:**
> “Your thesis compared microkernel (Minix 3) vs monolithic kernel (Ubuntu). Can you give me a summary of what you set out to evaluate?”

**Level 1 Follow-ups:**
- What benchmarking tools and metrics did you use (Sysbench, stress-ng, Fio, etc.)?
- What were the key findings on performance, stability, and security?

**Level 2 (Deeper Evaluation):**
- How did you set up a reproducible benchmarking environment? What challenges did you face with isolated virtualized setups?
- Can you explain one architectural trade-off (e.g., fault isolation or driver-level failures) that surprised you or was non-obvious?
- How did you quantify and present the results? (Look for clarity in communication + scientific rigor.)

---

## 2. System Design Round: Batch Data Pipeline

**Main Question (Ask after resume discussion):**

> “Design an end-to-end batch ETL pipeline that ingests daily sales/transaction data from an e-commerce database, transforms it, and loads it into a data warehouse for analytics and reporting.”

---

### End-to-End Workflow (Reference for Interviewer)

A strong candidate should describe a flow similar to this:

**High-Level Architecture:**
1. **Source** — E-commerce transactional database (PostgreSQL / MySQL)
2. **Ingestion** — Extract raw data (incremental) → Land in Cloud Storage (S3/GCS) as Parquet
3. **Transformation** — Clean, enrich, aggregate using dbt / Spark / SQL
4. **Loading** — Load into Data Warehouse (Snowflake / BigQuery / Redshift)
5. **Orchestration** — Airflow / Dagster / dbt Cloud
6. **Observability** — Monitoring, logging, data quality checks, alerts

**Modern Preferred Approach (ELT):**  
Extract → Load raw into warehouse staging area → Transform using dbt/SQL inside the warehouse.

---

### Detailed Discussion Guide & Questions

#### Phase 1: Requirements Gathering (Important - Good candidates ask these)
- What is the expected daily data volume? (e.g., 500k – 10 million orders)
- When does the data need to be available in the warehouse? (e.g., by 6 AM next day)
- What are the downstream consumers? (Dashboards, analysts, ML models, marketing)
- Any PII/GDPR or compliance requirements?
- Are there any known source system constraints?

#### Phase 2: High-Level Architecture
- Walk me through the complete end-to-end pipeline.
- Would you prefer traditional ETL or modern ELT? Why?

#### Phase 3: Deep Dive Questions

**Extraction / Ingestion**
- How would you extract the data from the source database? (Full refresh vs Incremental vs CDC)
- How do you avoid impacting the performance of the production e-commerce database?
- What format would you land the data in cloud storage and why? (JSON, CSV, Parquet)

**Transformation**
- What transformations would you apply? (data cleaning, deduplication, joins, aggregations, currency conversion, SCD handling)
- Which tools would you use for transformation and why? (Spark, dbt, Python, SQL)
- How would you handle late-arriving data or updates to historical records?

**Loading**
- What data modeling technique would you use in the warehouse? (Star/Snowflake schema, Data Vault, One Big Table)
- How do you make the load process idempotent?
- Would you use append-only, upsert (MERGE), or full refresh?

**Orchestration & Scheduling**
- How would you schedule and orchestrate the pipeline?
- What happens if one task fails? How do you handle retries and dependencies?

**Reliability, Monitoring & Data Quality**
- How do you ensure data quality? (row counts, schema validation, business rule checks)
- What monitoring and alerting would you set up?
- How would you implement backfills for historical data?

**Scalability, Cost & Evolution**
- What if the data volume grows 10x?
- How would you evolve this pipeline if the business later needs near real-time data?
- How would you think about cost optimization?

---

### Expected Good Answers (Reference for You)

**Strong Associate Response Example:**

- **Ingestion**: Incremental extract using `updated_at` watermark or CDC (Debezium). Land raw data in S3 as Parquet.
- **Transformation**: ELT approach using **dbt** inside Snowflake/BigQuery for maintainability.
- **Orchestration**: Apache Airflow DAG with tasks: Extract → Load Raw → dbt run → Data Quality → Notification.
- **Data Quality**: Use Great Expectations or dbt tests. Monitor row count, null rates, duplicate orders.
- **Reliability**: Idempotent jobs, retry policy (3 times), dead letter queue for failed records, backfill capability.
- **Trade-offs**: Mentions Batch is cheaper than streaming for daily reporting, ELT gives more flexibility to analysts.

**Red Flags:**
- Only talks about full daily refresh
- No mention of monitoring or data quality
- No trade-off discussion

---

### Evaluation Focus

- **Strong signals**: Asks clarifying questions, clear logical flow, mentions incremental load, idempotency, monitoring, data quality, and trade-offs.
- **Weak signals**: Jumps straight to tools, ignores reliability/backfills, poor communication.
