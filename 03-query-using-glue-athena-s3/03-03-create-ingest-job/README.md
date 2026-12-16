# Create AWS Glue Ingest Job

> **📚 Based on AWS Workshop Studio**: [Analytics with Glue and Athena - Task 3: Subtask 3](https://catalog.us-east-1.prod.workshops.aws/workshops/2a5fc82d-2b5f-4105-83c2-91a1b4d7abfe/en-US/3-intermediate/analytics-glue-athena/task3/subtask3)
>
> This guide is adapted from the official AWS Workshop Studio content with additional troubleshooting, UI updates (2024-2026), and production best practices.

## Overview

AWS Glue Studio provides a visual interface for creating ETL (Extract, Transform, Load) jobs without writing code. In this section, you'll create an ingest job that:

1. **Extracts** data from the RDS PostgreSQL `pglab` database (via Data Catalog)
2. **Transforms** data types to ensure consistency and optimize for analytics
3. **Loads** data into Amazon S3 as compressed Parquet files
4. **Registers** the output table in the Glue Data Catalog for immediate querying

This ETL job "hydrates the data lake" by moving data from an operational database (RDS) to analytical storage (S3), transforming it into an optimized columnar format (Parquet with Snappy compression) that provides **10-100x faster query performance** in Amazon Athena compared to querying RDS directly.

## Why ETL to S3 Instead of Querying RDS Directly?

### Performance Comparison

| Metric | Federated Query (RDS) | Glue ETL + S3 (Parquet) |
|--------|----------------------|-------------------------|
| **Query Speed** | 10-30 seconds | <1 second |
| **Data Scanned** | Full table scan | Columnar, compressed |
| **RDS Impact** | Production load | Zero impact |
| **Cost (100 queries)** | ~$500 | ~$5 |
| **Concurrency** | Limited by RDS | Unlimited (S3) |
| **Best For** | Real-time, ad-hoc | Analytics, dashboards |

### Data Lake Benefits

**Separation of Concerns:**
- **Operational**: RDS optimized for OLTP (transactions)
- **Analytical**: S3 optimized for OLAP (analytics)

**Cost Efficiency:**
- **S3 storage**: $0.023/GB/month
- **RDS storage**: $0.115/GB/month (5x more expensive)
- **Parquet compression**: 70-90% size reduction

**Performance:**
- **Columnar format**: Only scan columns needed
- **Compression**: Reduce data transfer costs
- **Partitioning**: Skip irrelevant data entirely

**Scalability:**
- **S3**: Unlimited storage, unlimited concurrent queries
- **RDS**: Limited by instance size and connections

## ETL Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│                   AWS Glue ETL Job Architecture                      │
├──────────────────────────────────────────────────────────────────────┤
│                                                                      │
│   ┌─────────────────┐    ┌────────────────────┐                    │
│   │  AWS Glue       │    │  Glue Data Catalog │                    │
│   │  ETL Job        │───▶│  Table Metadata    │                    │
│   │  (rdspg-hr)     │    │  raw.pglab_hr_     │                    │
│   │                 │    │  employees         │                    │
│   └─────────────────┘    └────────────────────┘                    │
│            │                        │                               │
│            │ Read Metadata          │                               │
│            ▼                        │                               │
│   ┌──────────────────────┐         │                               │
│   │  Data Source Node    │         │                               │
│   │  (AWS Glue Data      │         │                               │
│   │   Catalog)           │         │                               │
│   │  • Database: raw     │         │                               │
│   │  • Table: pglab_hr   │         │                               │
│   │    _employees        │         │                               │
│   └──────────────────────┘         │                               │
│            │                        │                               │
│            │ via JDBC Connection    │                               │
│            ▼                        │                               │
│   ┌──────────────────────┐         │                               │
│   │  RDS PostgreSQL      │         │                               │
│   │  (rds-pg-labs)       │         │                               │
│   │  • Database: pglab   │         │                               │
│   │  • Schema: hr        │         │                               │
│   │  • Table: employees  │         │                               │
│   │  • Rows: 10,000      │         │                               │
│   └──────────────────────┘         │                               │
│            │                        │                               │
│            │ Extract Data           │                               │
│            ▼                        │                               │
│   ┌──────────────────────┐         │                               │
│   │  Transform Node      │         │                               │
│   │  (Change Schema)     │         │                               │
│   │  • Cast decimal→int  │         │                               │
│   │  • Type validation   │         │                               │
│   │  • Schema mapping    │         │                               │
│   └──────────────────────┘         │                               │
│            │                        │                               │
│            │ Transform              │                               │
│            ▼                        │                               │
│   ┌──────────────────────┐         │                               │
│   │  Data Target Node    │         │                               │
│   │  (Amazon S3)         │         │                               │
│   │  • Format: Parquet   │         │                               │
│   │  • Compression:      │         │                               │
│   │    Snappy            │         │                               │
│   │  • Location: s3://   │         │                               │
│   │    rdspg-*/output    │         │                               │
│   └──────────────────────┘         │                               │
│            │                        │                               │
│            │ Write & Register       │                               │
│            ▼                        ▼                               │
│   ┌──────────────────────────────────────────┐                    │
│   │  Amazon S3 Data Lake                     │                    │
│   │  s3://rdspg-<AccountId>/output/          │                    │
│   │  • employees/                            │                    │
│   │    └── part-00000.snappy.parquet         │                    │
│   │    └── part-00001.snappy.parquet         │                    │
│   │  • Parquet: Columnar, compressed         │                    │
│   │  • Snappy: 2-5x compression ratio        │                    │
│   └──────────────────────────────────────────┘                    │
│            │                        ▲                               │
│            └────────────────────────┘                               │
│              Catalog Update                                        │
│   ┌──────────────────────────────────────────┐                    │
│   │  Glue Data Catalog                       │                    │
│   │  Database: raw                           │                    │
│   │  Table: employees                        │                    │
│   │  • Location: s3://rdspg-*/output/        │                    │
│   │  • Format: Parquet                       │                    │
│   │  • Compression: Snappy                   │                    │
│   │  • Queryable via Athena                  │                    │
│   └──────────────────────────────────────────┘                    │
│                                                                      │
│   AWS Glue 4.0 (Spark 3.3, Scala 2, Python 3)                      │
│   Workers: 2 (G.1X - 4vCPU, 16GB RAM each)                         │
│   IAM Role: AWSGlueServiceRoleDefault                               │
└──────────────────────────────────────────────────────────────────────┘
```

## Prerequisites

Before creating the ETL job, ensure:

- ✅ [Requirements completed](../03-00-requirements/) - IAM role and Glue database created
- ✅ [Connection created](../03-01-create-connection/) - Glue connection `rdspg-hr` configured
- ✅ [Crawler completed](../03-02-create-glue-crawler/) - 8 tables discovered in `raw` database
- ✅ S3 bucket created: `rdspg-<AccountId>` from [Prepare Environment](../../01-prepare-the-environment/)
- ✅ Table `pglab_hr_employees` exists in Glue Data Catalog

## Important: AWS Glue Studio UI Changes

⚠️ **Critical UI Update - December 2026**

The AWS Glue Studio interface has been significantly consolidated:

### Old UI (Workshop Instructions):
- **Separate AWS Glue Studio section** in navigation menu
- **AWS Glue Studio > Jobs** as dedicated menu item
- Pre-populated nodes: Source → ApplyMapping → Target

### New UI (Current):
- **Consolidated under Data Integration and ETL**
- Navigate to: **Data Integration and ETL** → **Visual ETL/Notebooks**
- **+ Add nodes panel** opens for manual node selection
- **No pre-populated nodes** - build graph from scratch
- **ApplyMapping deprecated** - replaced by **Change Schema**

**Key Workflow Change:** You must manually add every node (Source, Transform, Target) using the + Add nodes panel.

## Step 1: Create Job

### 1.1 Navigate to Visual ETL

1. Open the [AWS Glue Console](https://console.aws.amazon.com/glue/)
2. In the left navigation, expand **Data Integration and ETL**
3. Click **Visual ETL/Notebooks**

![AWS Glue Interface](03-03-01-aws-glue-interface.png)

### 1.2 Choose Visual ETL Creation Method

On the AWS Glue Studio landing page, click **Visual ETL**

![Choose Visual ETL Notebooks](03-03-02-choose-visual-etl-notebooks.png)

### 1.3 Select Job Template

Choose **Visual ETL** (not Notebook or Script editor)

This opens the visual job canvas.

![Choose Visual ETL](03-03-03-choose-visual-etl.png)

**Marc's UI Adaptation:**
"In the new Visual ETL interface, the default Source → ApplyMapping → Target nodes are no longer pre-populated upon entering the canvas; instead, the **+ Add nodes panel** opens directly so we can manually select our AWS Glue Data Catalog source, Change Schema transform, and Amazon S3 target."

### 1.4 Configure Job Details

Before adding nodes, configure the job settings:

Click the **Job details** tab (at the top of the canvas)

![Visual ETL Notebook Interface](03-03-04-job-details/03-03-04-00-visual-etl-notebook-interface.png)

#### Basic Properties

**Name**: `rdspg-hr`
- Descriptive name for the ingest job
- Use naming convention: `<source>-<target>` or `<source>-<schema>`

**Description** _(optional)_:
- Example: `Ingest employees data from RDS PostgreSQL to S3 Data Lake`

![Name rdspg-hr](03-03-04-job-details/03-03-04-01-name-rdspg-hr.png)

#### IAM Role

**IAM role**: `AWSGlueServiceRoleDefault`
- Select the role created in [Requirements](../03-00-requirements/)
- Role needs permissions for:
  - Glue Data Catalog read/write
  - S3 read/write
  - Secrets Manager read (for RDS credentials)
  - VPC networking (ENI creation)

![IAM Role AWS Glue Service Role Default](03-03-04-job-details/03-03-04-02-iam-role-aws-glue-service-role-default.png)

#### Glue Version and Worker Configuration

**Type**: `Spark`
- Uses Apache Spark for distributed processing
- Alternatives: Python Shell (for small data)

**Glue version**: `Glue 4.0 - Supports Spark 3.3, Scala 2, Python 3`
- **Critical**: Glue 4.0 fixes legacy POSTGRESQL enum parsing errors
- Older versions (3.0, 2.0) may fail with PostgreSQL custom types

![Number of Workers](03-03-04-job-details/03-03-04-03-number-of-workers.png)

**Marc's Critical Discovery:**
"Upgrading the AWS Glue job to **Glue 4.0** resolved the legacy POSTGRESQL enum parsing error in the visual pipeline, allowing the ETL job to cleanly write Snappy-compressed Parquet files to S3 and register the employees table in the raw catalog for immediate SQL querying in Amazon Athena."

**Worker type**: `G 1X (4vCPU, 16GB RAM)`
- Standard for most workloads
- Alternatives: G 2X (8vCPU, 32GB), G 025X (2vCPU, 4GB - dev/test)

**Requested number of workers**: `2`
- Minimum: 2 workers
- Increase for larger datasets (e.g., 10 for multi-GB tables)

**Cost Calculation:**
```
DPU-hours = Workers × Runtime (hours)
Cost = DPU-hours × $0.44/DPU-hour

Example: 2 workers × 0.1 hours = 0.2 DPU-hours × $0.44 = $0.088 per run
```

#### Job Bookmark

**Job bookmark**: `Disable`
- **Enable**: Only process new/changed data (incremental)
- **Disable**: Process all data every run (full refresh)

For this lab, disable to ensure full data load.

![Job Bookmark](03-03-04-job-details/03-03-04-04-job-bookmark.png)

**Production Recommendation:**
- **Enable** for incremental ETL (daily/hourly loads)
- **Disable** for full refresh or one-time migrations

**Job bookmark behavior:**
- Tracks processed data using high water marks
- Uses primary keys or modification timestamps
- Requires bookmark keys defined in transformation logic

#### Additional Settings (Scroll Down)

**Job timeout**: `480 minutes` (8 hours)
- Maximum execution time before automatic termination
- Adjust based on data volume

**Number of retries**: `0`
- How many times to retry on failure
- Production: Set to 2-3 for transient failures

**Flex execution**: ☐ Unchecked
- Reduces costs by running jobs on spare capacity
- Introduces unpredictable start times (not ideal for time-sensitive workloads)

Click **Save** (top right) to save job configuration.

## Step 2: Edit the Job (Build Visual Pipeline)

Now that job details are configured, build the ETL pipeline by adding nodes.

### 2.1 Add Data Source Node

1. Click the **Visual** tab (return to canvas)
2. Click **+ Add nodes** button (or it may auto-open)
3. In the **Sources** tab, click **AWS Glue Data Catalog**

A "Data source - Data Catalog" node appears on the canvas.

![Choose Data Source S3](03-03-05-choose-data-source-s3.png)

### 2.2 Configure Data Source Properties

Click the newly added "Data source - AWS Glue Data Catalog" node to configure it.

On the right panel:

#### Node Properties Tab

**Name**: `Amazon S3` (or leave default)
- Descriptive name for this source node

**Node parents**: (none - this is the first node)

#### Data Source Properties Tab

Click **Data source properties - S3**

**S3 source type**: `Data Catalog table`
- Use metadata from Glue Data Catalog
- Alternative: S3 location (direct file path)

**Database**: `raw`
- Select the database created in [Requirements](../03-00-requirements/)

**Table**: `rds_pg_labs_pglab_hr_employees`
- Select the table discovered by the [Crawler](../03-02-create-glue-crawler/)
- Full table name includes instance, database, schema, and table

![Choose Node Properties](03-03-06-choose-node-properties.png)

**Marc's Note:** This node reads from the Data Catalog, which references the RDS source via the `rdspg-hr` JDBC connection behind the scenes.

![Data Source Properties](03-03-07-data-source-properties.png)

### 2.3 Add Transform Node (Change Schema)

1. Click **+ Add nodes** (or the + icon on the data source node)
2. Go to the **Transforms** tab
3. Select **Change Schema**

**Marc's UI Adaptation:**
"Since the legacy **ApplyMapping** transform is no longer listed in the updated AWS Glue Studio choices, I selected **Change Schema** as its modern equivalent to map and configure our table columns."

A "Change Schema" transform node appears and connects to the data source.

![Choose Change Schema](03-03-08-choose-change-schema.png)

### 2.4 Configure Schema Transformations

Click the "Change Schema" node.

#### Node Properties

**Name**: `Change Schema` (or customize)

**Node parents**: `Data source - AWS Glue Data Catalog`
- Automatically set when connecting nodes

#### Transform Tab

The Transform tab shows all columns from the source table.

**Modify the following fields' data types from `decimal` to `int`:**

1. **commission_pct**: `decimal` → `int`
2. **manager_id**: `decimal` → `int`
3. **department_id**: `decimal` → `int`
4. **employee_id**: `decimal` → `int`
5. **salary**: `decimal` → `int`

**Why cast decimal to int?**
- **Storage efficiency**: INT uses 4 bytes vs. DECIMAL (8-16 bytes)
- **Query performance**: Integer comparisons faster than decimal
- **Type consistency**: Prevents downstream join/aggregation issues
- **Business logic**: These fields don't need decimal precision

**Marc's Schema Hygiene Insight:**
"Using the Change Schema transform to cast numeric fields (`commission_pct`, `manager_id`, `department_id`, `employee_id`, and `salary`) from decimal to int prevents downstream type mismatches when joining data in Amazon Athena."

![Choose Modify int](03-03-09-choose-modify-int.png)

**Additional transform options (available but not needed here):**
- **Drop column**: Remove columns from output
- **Rename column**: Change column names
- **Add column**: Create derived columns (requires expressions)

### 2.5 Add Data Target Node (S3)

1. Click **+ Add nodes** (or + icon on transform node)
2. Go to the **Targets** tab
3. Select **Amazon S3**

A "Data target - S3 bucket" node appears.

![Choose Data Target](03-03-10-choose-data-target.png)

### 2.6 Configure S3 Target Properties

Click the "Data target - S3 bucket" node.

#### Node Properties

**Name**: `Amazon S3` (or customize)

**Node parents**: `Change Schema`

#### Data Target Properties - S3 Tab

**Format**: `Parquet`
- Columnar format optimized for analytics
- Alternatives: ORC, JSON, CSV, Avro

**Why Parquet?**
- **Columnar storage**: Only read columns you query (vs. row-based CSV)
- **Compression-friendly**: Achieves 70-90% size reduction
- **Predicate pushdown**: Skip entire row groups that don't match filters
- **Industry standard**: Compatible with Athena, Spark, Presto, Hive

![Data Target Properties 1](03-03-11-01-data-target-properties.png)

**Compression Type**: `Snappy`
- Fast compression/decompression
- 2-5x compression ratio
- Alternatives: Gzip (slower, higher compression), LZO, Zstandard

**S3 Target Location**: `s3://rdspg-<YourAccountId>/output`
- Replace `<YourAccountId>` with your actual AWS Account ID
- Example: `s3://rdspg-693855464249/output`
- Bucket created in [Prepare Environment](../../01-prepare-the-environment/)

**Partition keys** _(optional)_: (none for this lab)
- For large tables, partition by date, region, etc.
- Example: `s3://.../output/year=2024/month=12/day=03/`

![Data Target Properties 2](03-03-11-02-data-target-properties.png)

#### Data Catalog Update Options

**Data Catalog update options**: `Create a table in the Data Catalog and on subsequent runs, update the schema and add new partitions`

This automatically:
1. **Creates** `raw.employees` table in Data Catalog
2. **Updates** schema if columns added/removed
3. **Adds** new partitions on subsequent runs

**Database**: `raw`
- Same database as source (or different for staging/curated layers)

**Table name**: `employees`
- Simplified name (not prefixed with RDS instance)
- Used in Athena queries: `SELECT * FROM raw.employees`

![Data Target Properties 3](03-03-11-03-data-target-properties.png)

**Marc's Automation Insight:**
"Configuring the Amazon S3 target (`s3://<bucketname>/output`) to output Snappy-compressed Parquet files while enabling automatic Glue Data Catalog updates registers the `raw.employees` table immediately for analytics, highlighting how low-code visual ETL pipelines accelerate cloud data lake ingestion without sacrificing governance."

### 2.7 Verify Pipeline

Your final pipeline should have 3 nodes connected:

```
[Data source - AWS Glue Data Catalog]
            ↓
    [Change Schema]
            ↓
  [Data target - S3 bucket]
```

Click **Save** to save the job.

### 2.8 Run the Job

1. Click **Run** button (top right)
2. Confirm you want to run the job

The job starts executing and you'll be redirected to the **Runs** tab.

![Start Job Run](03-03-12-start-job-run.png)

### 2.9 Monitor Job Execution

On the **Runs** tab, you can see:

**Status**: Running → Succeeded (or Failed)

**Run ID**: Unique identifier for this execution

**Start time**: When job started

**Duration**: Time elapsed

**DPU-hours**: Worker-hours consumed (cost calculation)

![Job Run Details](03-03-13-job-run-details.png)

**Typical runtime:**
- **10K rows**: 1-2 minutes
- **100K rows**: 2-5 minutes
- **1M+ rows**: 5-20 minutes

**Monitor progress:**
- **CloudWatch Logs**: Detailed Spark logs
- **Metrics**: DPU usage, records processed, bytes written
- **Errors**: If failed, check error messages and logs

## Verification

After the job completes successfully, verify:

### 1. S3 Output Files

Check S3 bucket for Parquet files:

```bash
aws s3 ls s3://rdspg-<AccountId>/output/employees/
```

**Expected output:**
```
2026-12-03 12:34:56    1234567 part-00000-*.snappy.parquet
2026-12-03 12:34:56    1234567 part-00001-*.snappy.parquet
```

**File naming convention:**
- `part-XXXXX-<uuid>.snappy.parquet`
- One file per Spark partition
- With 2 workers, expect 2-4 files

### 2. Data Catalog Table

Verify the `employees` table was created:

1. Navigate to **Data Catalog** → **Catalog explorer**
2. Expand **AWS Glue** → **Catalogs** → **AwsDataCatalog** → **Databases** → **raw**
3. Click **employees** table

**Table properties:**
- **Location**: `s3://rdspg-<AccountId>/output/employees/`
- **Input format**: `org.apache.hadoop.hive.ql.io.parquet.serde.ParquetHiveSerDe`
- **Output format**: Parquet
- **Compression**: SNAPPY
- **Columns**: 11 columns with correct types (5 cast to int)

### 3. Query via Athena

Test querying the data:

```sql
SELECT COUNT(*) FROM "raw"."employees";
-- Expected: 10000

SELECT employee_id, first_name, last_name, salary
FROM "raw"."employees"
ORDER BY salary DESC
LIMIT 10;
```

**Performance comparison:**
- **Federated query** (from RDS): ~15 seconds
- **Data lake query** (from S3 Parquet): <1 second (15x faster!)

## Understanding the ETL Process

### Data Flow

1. **Read from Data Catalog**:
   - Job reads table metadata (`raw.rds_pg_labs_pglab_hr_employees`)
   - Metadata references RDS via JDBC connection (`rdspg-hr`)

2. **Connect to RDS**:
   - Glue creates ENIs in VPC
   - Establishes JDBC connection to PostgreSQL
   - Authenticates using Secrets Manager credentials

3. **Extract Data**:
   - Spark reads data in parallel partitions
   - Distributes across 2 workers
   - Streams data to transform stage

4. **Transform Schema**:
   - Casts 5 decimal columns to int
   - Validates data types
   - Maps source columns to target schema

5. **Write to S3**:
   - Converts to Parquet columnar format
   - Applies Snappy compression
   - Writes to `s3://rdspg-*/output/employees/`

6. **Update Catalog**:
   - Registers `raw.employees` table
   - Points to S3 location
   - Stores schema metadata

### File Format: Parquet

**Structure:**
```
Parquet File
├── File Metadata (schema, row groups)
├── Row Group 1
│   ├── Column Chunk: employee_id (compressed)
│   ├── Column Chunk: first_name (compressed)
│   ├── Column Chunk: salary (compressed)
│   └── ... (other columns)
├── Row Group 2
│   └── ... (same structure)
└── Footer (metadata summary)
```

**Advantages:**
- **Columnar**: Only read queried columns
- **Compressed**: Snappy reduces size by 70-80%
- **Predicate pushdown**: Skip row groups not matching filters
- **Statistics**: Min/max values enable intelligent query pruning

### Example: Query Optimization

**Query:**
```sql
SELECT first_name, salary
FROM raw.employees
WHERE salary > 10000;
```

**Execution plan (Parquet):**
1. Read only `first_name` and `salary` columns (not all 11)
2. Skip row groups where `max(salary) ≤ 10000`
3. Decompress matching chunks
4. Return results

**vs. CSV execution:**
1. Read entire file (all 11 columns, all rows)
2. Parse every row
3. Filter in memory
4. Return results

**Result:** Parquet is 10-100x faster depending on query selectivity.

## Troubleshooting

### Issue: Job fails with "POSTGRESQL enum parsing error"

**Cause:** Legacy Glue versions (< 4.0) have bugs parsing PostgreSQL custom types

**Solution:** Upgrade to **Glue 4.0** in Job details → Glue version

### Issue: "Access Denied" writing to S3

**Cause:** IAM role lacks S3 permissions

**Solution:**
```bash
# Verify role has S3 permissions
aws iam get-role-policy --role-name AWSGlueServiceRoleDefault \
    --policy-name AmazonS3FullAccess
```

### Issue: Job runs but no data in S3

**Possible Causes:**
1. Source table is empty
2. S3 path typo
3. Data filtered out by transform

**Solution:**
1. Verify source has data:
   ```sql
   SELECT COUNT(*) FROM "raw"."rds_pg_labs_pglab_hr_employees";
   ```

2. Check CloudWatch Logs for "0 records written"

3. Verify S3 path in Data target node

### Issue: Table not appearing in Athena

**Cause:** Data Catalog update failed

**Solution:**
1. Manually create table via Athena:
   ```sql
   CREATE EXTERNAL TABLE IF NOT EXISTS raw.employees (
     employee_id int,
     first_name string,
     ...
   )
   STORED AS PARQUET
   LOCATION 's3://rdspg-<AccountId>/output/employees/';
   ```

2. Or re-run Glue crawler on S3 location

### Issue: "Schema mismatch" error in Athena query

**Cause:** Data types in Parquet don't match catalog definition

**Solution:**
1. Drop and recreate table
2. Run `MSCK REPAIR TABLE raw.employees;`
3. Or verify Change Schema node has correct type mappings

## Key Takeaways

### 1. Aligning Business Acumen with Data Architecture Requirements
As a Cloud Data Engineer candidate and an AWS Community Builder applicant in the Data category, translating the Data Architect's requirements through strong business acumen is essential to guarantee seamless, accurate data analysis across hybrid environments combining on-premise databases and cloud data lakes.

**Professional Context:**
- **Requirements gathering**: Understand business KPIs before building pipelines
- **Architecture alignment**: Implement designs per Data Architect specs
- **Hybrid complexity**: Bridge on-prem and cloud with consistent governance
- **Communication**: Translate technical solutions to business stakeholders

### 2. Adapting to the Modern AWS Glue Visual ETL Console
Navigating the updated AWS Glue interface requires:
- Moving from legacy "Glue Studio" menu to **Data Integration and ETL** → **Visual ETL**
- Manually building the node graph from the **+ Add nodes** panel
- Replacing the deprecated **ApplyMapping** transform with **Change Schema**

**Documentation Value:** Capturing these UI changes helps future learners avoid confusion when workshop instructions don't match the console.

### 3. Upgrading to AWS Glue 4.0 for Connector Compatibility
Selecting **AWS Glue 4.0** (with 2 workers and `AWSGlueServiceRoleDefault`) eliminates legacy POSTGRESQL enum parsing errors, ensuring smooth data extraction from the RDS-backed Data Catalog table (`raw.pglab_hr_employees`).

**Production Recommendation:** Always use the latest stable Glue version for bug fixes, performance improvements, and new connector support.

### 4. Enforcing Schema Hygiene Before Lake Storage
Using the **Change Schema** transform to cast numeric fields (`commission_pct`, `manager_id`, `department_id`, `employee_id`, and `salary`) from `decimal` to `int` prevents downstream type mismatches when joining data in Amazon Athena.

**Data Quality Impact:**
- **Type consistency**: Avoids implicit casts in queries (performance hit)
- **Storage efficiency**: INT uses 50% less space than DECIMAL
- **Join performance**: Integer equality checks are faster

### 5. Automated Data Lake Hydration and Catalog Registration
Configuring the Amazon S3 target (`s3://<bucketname>/output`) to output Snappy-compressed Parquet files while enabling automatic Glue Data Catalog updates registers the `raw.employees` table immediately for analytics.

**Low-Code Value:** Visual ETL pipelines accelerate cloud data lake ingestion without sacrificing governance, making data engineers more productive and reducing time-to-insight for analysts.

## Best Practices

### ETL Job Design

**Modularity:**
- One job per table (easier debugging, independent scheduling)
- Use job parameters for environment-specific configs
- Version control job scripts (export via CLI)

**Performance:**
- Partition large tables (by date, region)
- Use Parquet or ORC (not CSV or JSON)
- Enable job bookmarks for incremental loads
- Right-size workers (2 for small, 10+ for large)

**Error Handling:**
- Enable retries (2-3) for transient failures
- Send job failure notifications via SNS
- Log errors to CloudWatch for debugging
- Use Data Quality rules (Glue 3.0+)

### Data Lake Organization

**Layer Structure:**
```
s3://rdspg-<AccountId>/
├── raw/              # Unprocessed data from sources
│   └── employees/
├── staging/          # Cleaned, validated data
│   └── employees/
└── curated/          # Business-ready, aggregated data
    └── employee_summary/
```

**Naming Conventions:**
- **Tables**: `<layer>_<domain>_<entity>` (e.g., `raw_hr_employees`)
- **Jobs**: `<source>_<target>_<entity>` (e.g., `rdspg_s3_employees`)
- **Schedules**: Descriptive names (e.g., `daily_hr_ingest`)

### Cost Optimization

**Reduce DPU usage:**
- Use G.025X workers for small data (<1GB)
- Enable auto-scaling (Glue 6.0+)
- Schedule jobs during off-peak hours

**Compress aggressively:**
- Snappy: Fast, moderate compression
- Gzip: Slower, higher compression (use for cold data)
- Zstandard: Best balance (Glue 3.0+)

**Lifecycle policies:**
- Move raw data to Glacier after 90 days
- Delete staging data after 30 days
- Retain curated data indefinitely

## Next Steps

With the ETL job successfully hydrating the data lake, proceed to:

1. **[03-04-querying-with-amazon-athena](../03-04-querying-with-amazon-athena/)** - Query S3 data via Athena
2. **Schedule the job** to run daily/hourly
3. **Add partitioning** for large tables
4. **Build curated layer** with aggregations and joins

For detailed job configuration options, see:
- **[Job Details README](03-03-04-job-details/)** - Comprehensive guide to all job settings

## Additional Resources

- [AWS Glue Studio Visual ETL](https://docs.aws.amazon.com/glue/latest/ug/edit-jobs-glue-studio.html)
- [Glue Job Parameters](https://docs.aws.amazon.com/glue/latest/dg/aws-glue-programming-etl-glue-arguments.html)
- [Parquet Format Documentation](https://parquet.apache.org/docs/)
- [Glue Best Practices](https://docs.aws.amazon.com/prescriptive-guidance/latest/serverless-etl-aws-glue/best-practices.html)
- [Data Lake Architecture](https://docs.aws.amazon.com/whitepapers/latest/building-data-lakes/building-data-lake-aws.html)

## Estimated Time

- **Job creation and configuration**: 15-20 minutes
- **Pipeline building (3 nodes)**: 10 minutes
- **Job execution**: 2-5 minutes
- **Verification**: 5 minutes
- **Total**: ~30-40 minutes

---

**Note**: This ETL job can be scheduled to run automatically, enabling continuous data lake hydration as source data changes. See the Schedules tab for cron-based scheduling options.
