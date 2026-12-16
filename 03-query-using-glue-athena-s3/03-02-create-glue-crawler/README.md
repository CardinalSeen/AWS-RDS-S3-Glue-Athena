# Create AWS Glue Crawler

> **📚 Based on AWS Workshop Studio**: [Analytics with Glue and Athena - Task 3: Subtask 2](https://catalog.us-east-1.prod.workshops.aws/workshops/2a5fc82d-2b5f-4105-83c2-91a1b4d7abfe/en-US/3-intermediate/analytics-glue-athena/task3/subtask2)
>
> This guide is adapted from the official AWS Workshop Studio content with additional troubleshooting, UI updates (2024-2026), and production best practices.

## Overview

An AWS Glue Crawler automates the discovery of your data's schema by connecting to a data store, analyzing the structure through a prioritized list of classifiers, and creating metadata tables in the AWS Glue Data Catalog. This metadata becomes the foundation for ETL jobs, Athena queries, and other analytics workflows.

Think of a crawler as an **automated data detective** that:
1. **Connects** to your data source (RDS, S3, DynamoDB, etc.)
2. **Inspects** the data structure and infers schema
3. **Classifies** data types (integer, string, date, etc.)
4. **Creates** table definitions in the Data Catalog
5. **Updates** schema automatically when data structure changes

This eliminates manual schema definition, reduces errors, and keeps your Data Catalog synchronized with source systems.

## What is an AWS Glue Crawler?

### Core Functions

**Schema Discovery:**
- Automatically detects column names and data types
- Infers partition structures from S3 paths or database schemas
- Identifies compression formats (gzip, snappy, etc.)
- Recognizes file formats (Parquet, ORC, JSON, CSV, Avro)

**Metadata Management:**
- Creates tables in the Glue Data Catalog
- Updates table schemas when source data evolves
- Maintains partition metadata for performance
- Tracks data locations and formats

**Classifiers:**
Crawlers use built-in and custom classifiers to determine data format:
- **Built-in**: JSON, CSV, Parquet, ORC, Avro, XML, Grok
- **Custom**: User-defined patterns for proprietary formats
- **Prioritized**: Classifiers run in order until one matches

### Crawler vs. Manual Table Definition

| Aspect | Manual Table Creation | Glue Crawler |
|--------|----------------------|--------------|
| **Time Required** | Hours (for complex schemas) | Minutes (automated) |
| **Error Prone** | Yes (typos, wrong types) | No (automated inference) |
| **Schema Evolution** | Manual updates required | Automatic detection |
| **Partitions** | Manual discovery | Automatic discovery |
| **Multi-Table** | Define each separately | Crawl entire database |
| **Best For** | Simple, stable schemas | Complex, evolving data |

**Production Workflow:** Use crawlers for initial schema discovery, then switch to manual updates for stable production schemas to avoid unexpected changes.

## Crawler Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                   AWS Glue Crawler Workflow                         │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│   ┌──────────────┐      ┌───────────────────┐                     │
│   │   Crawler    │      │   Classifiers     │                     │
│   │   rdspg-hr   │─────▶│   (Prioritized)   │                     │
│   └──────────────┘      └───────────────────┘                     │
│          │                       │                                 │
│          │                       │ Determine Schema                │
│          ▼                       ▼                                 │
│   ┌──────────────────────────────────────┐                        │
│   │        Glue Connection               │                        │
│   │        (rdspg-hr)                    │                        │
│   │   • JDBC: jdbc:postgresql://...     │                        │
│   │   • Credentials: Secrets Manager    │                        │
│   │   • VPC: Private network access     │                        │
│   └──────────────────────────────────────┘                        │
│                    │                                               │
│                    ▼                                               │
│   ┌──────────────────────────────────────┐                        │
│   │    RDS PostgreSQL (rds-pg-labs)      │                        │
│   │    Database: pglab                   │                        │
│   │    Schema: hr                        │                        │
│   │    Tables: employees, departments,   │                        │
│   │            jobs, locations, etc.     │                        │
│   └──────────────────────────────────────┘                        │
│                    │                                               │
│                    │ Extract Metadata                              │
│                    ▼                                               │
│   ┌──────────────────────────────────────┐                        │
│   │    AWS Glue Data Catalog             │                        │
│   │    Database: raw                     │                        │
│   │    Tables: (8 discovered)            │                        │
│   │    • rds_pg_labs_pglab_hr_countries  │                        │
│   │    • rds_pg_labs_pglab_hr_departments│                        │
│   │    • rds_pg_labs_pglab_hr_employees  │                        │
│   │    • rds_pg_labs_pglab_hr_job_history│                        │
│   │    • rds_pg_labs_pglab_hr_jobs       │                        │
│   │    • rds_pg_labs_pglab_hr_locations  │                        │
│   │    • rds_pg_labs_pglab_hr_regions    │                        │
│   │    • pg_buffercache                  │                        │
│   └──────────────────────────────────────┘                        │
│                    │                                               │
│                    ▼                                               │
│   ┌──────────────────────────────────────┐                        │
│   │    Available for Querying            │                        │
│   │    • Amazon Athena                   │                        │
│   │    • AWS Glue ETL Jobs               │                        │
│   │    • Amazon Redshift Spectrum        │                        │
│   │    • Amazon EMR                      │                        │
│   └──────────────────────────────────────┘                        │
│                                                                     │
│   IAM Role: AWSGlueServiceRoleDefault                              │
│   • Read RDS via Glue Connection                                   │
│   • Write metadata to Data Catalog                                 │
│   • Access Secrets Manager for credentials                         │
└─────────────────────────────────────────────────────────────────────┘
```

## Prerequisites

Before creating a Glue crawler, ensure:

- ✅ [Requirements completed](../03-00-requirements/) - IAM role `AWSGlueServiceRoleDefault` created
- ✅ [Requirements completed](../03-00-requirements/) - Glue database `raw` created
- ✅ [Connection created](../03-01-create-connection/) - Glue connection `rdspg-hr` configured
- ✅ RDS PostgreSQL instance `rds-pg-labs` running with HR data
- ✅ Security group has self-referencing All TCP rule
- ✅ IAM role has permissions for Glue, Secrets Manager, and VPC

## Step 1: Create Crawler

### 1.1 Navigate to Crawlers

1. Open the [AWS Glue Console](https://console.aws.amazon.com/glue/)
2. In the left navigation pane, expand **Data Catalog**
3. Click **Crawlers/Classifiers**

![Choose Crawler](03-02-01-choose-crawler.png)

### 1.2 Initiate Crawler Creation

Click **Create crawler** (or **Add crawler** in some UI versions)

![Create Crawler](03-02-02-create-crawler.png)

### 1.3 Set Crawler Properties

**Step 1: Set crawler properties**

**Crawler details:**

**Name**: `rdspg-hr`
- Descriptive name matching your data source
- Use naming conventions: `<source>-<database>` or `<datasource>-<schema>`

**Description** _(optional)_: 
- Example: `Crawler for RDS PostgreSQL pglab HR schema`

**Tags** _(optional)_:
- Add resource tags for cost tracking and organization

![Crawler Name rdspg-hr](03-02-03-crawler-name-rdspg-hr.png)

Click **Next**.

### 1.4 Specify Crawler Source Type (Deprecated in New UI)

⚠️ **UI Change Note:** The "Specify crawler source type" step from older workshops has been removed in the current AWS Glue console. The UI now directly asks you to choose data sources in Step 2.

![Specify Crawler Type](03-02-04-specify-crawler-type.png)

This step is no longer required—proceed to Step 2.

### 1.5 Choose Data Sources and Classifiers

**Step 2: Choose data sources and classifiers**

#### Data Source Configuration

**Is your data already mapped to Glue tables?**
- Select: **Not yet**
- This tells the crawler to discover and create new tables

#### Add Data Source

Click **Add a data source**

![Add Data Source](03-02-05-add-data-source.png)

#### Configure Data Source

A modal dialog appears: **Add data source**

**Data source**: Select **PostgreSQL** from dropdown

**Connection**: Select **rdspg-hr**
- This is the connection created in [Step 03-01](../03-01-create-connection/)
- If not visible, click the refresh icon or verify connection exists

![Add Data Source Modal](03-02-05-add-data-source.png)

**Important Adaptation:**

The workshop instructions say to use "JDBC connection rdspg-hr," but the actual UI requires selecting **PostgreSQL** as the data source type, then choosing the `rdspg-hr` connection. This automatically configures the JDBC data source behind the scenes.

**Include path**: `pglab/%`
- Format: `<database>/<schema>/%`
- The `%` wildcard matches all tables in the `hr` schema
- For specific tables: `pglab/hr/employees` or `pglab/hr/%` for all hr schema tables

**Path interpretation:**
- **PostgreSQL**: `<database>/<schema>/%` or `<database>/<schema>/<table>`
- **MySQL**: `<database>/%` (MySQL doesn't use schemas the same way)
- **S3**: `s3://bucket/path/` (crawls all files recursively)

**Additional metadata** _(optional)_:
- Leave blank unless you need custom crawler behavior

**Exclude files matching pattern** _(optional)_:
- Exclude specific tables or patterns (e.g., `%_backup`, `%_temp`)

![Add PostgreSQL Data Source Details](03-02-05-add-data-source.png)

Click **Add a PostgreSQL data source**.

### 1.6 Verify Data Source Added

After adding, you should see:

**Data sources (1)**
- **Type**: JDBC
- **Data source**: `pglab/%`
- **Parameters**: `-`

![No Add Data Source](03-02-06-no-add-data-source.png)

**Marc's Adaptation Note:**
Since PostgreSQL was chosen as the data source type (instead of generic JDBC), the system automatically generated the JDBC data source configuration. This is a good example of adapting when the console no longer matches the workshop instructions.

**Add another data store?**
- Select: **No**
- For this crawler, we're only crawling the RDS PostgreSQL database

#### Custom Classifiers _(optional)_

If you have custom data formats, you can add classifiers here. For standard databases, skip this section.

Click **Next**.

### 1.7 Configure Security Settings

**Step 3: Configure security settings**

#### IAM Role

**IAM permissions:**

Select: **Use an existing IAM role**

**IAM role**: `AWSGlueServiceRoleDefault`
- This is the role created in [Requirements](../03-00-requirements/)
- Dropdown should show available roles

If the role doesn't appear:
- Click **Create new role** and follow prompts
- Or manually select role ARN

![IAM Role](03-02-07-iam-role.png)

**Security configuration** _(optional)_:
- Enable at-rest encryption with security configuration
- For this lab, leave unchecked
- In production, enable encryption for sensitive data

Click **Next**.

### 1.8 Set Output and Scheduling

**Step 4: Set output and scheduling**

#### Output Configuration

**Target database**: `raw`
- This is the Glue database created in [Requirements](../03-00-requirements/)
- Select from dropdown or click **Add database** if needed

![Add the Database raw](03-02-09-add-the-database-raw.png)

**Table name prefix** _(optional)_:
- Leave blank or add a prefix (e.g., `rds_`)
- Tables will be named: `<instance>_<database>_<schema>_<table>`
- Example: `rds_pg_labs_pglab_hr_employees`

#### Advanced Options (Collapsed by Default)

Expand if you need to:
- **Update all table metadata** vs. **Add new columns only**
- **Delete tables** not found in data source
- **Configure crawler metrics** and logging

For this lab, use default settings.

#### Crawler Schedule

**Frequency**: **On demand**
- Run manually when needed
- Alternatives: Hourly, Daily, Weekly, Cron expression

![Choose Run on Demand](03-02-08-choose-run-on-demand.png)

**Scheduled Crawlers:**
In production, schedule crawlers to run:
- **Hourly**: For fast-changing data
- **Daily**: For daily batch loads
- **Weekly**: For slowly changing dimensions
- **On schema change events**: Triggered by Lambda or EventBridge

**Cron Expression Examples:**
```
0 */6 * * ? *      # Every 6 hours
0 0 * * ? *        # Daily at midnight UTC
0 0 ? * MON *      # Every Monday at midnight
```

Click **Next**.

### 1.9 Review and Create

**Step 5: Review and create**

Review all configuration details:

#### Step 1: Set crawler properties
- **Name**: `rdspg-hr`
- **Description**: `-`
- **Tags**: `-`

#### Step 2: Choose data sources and classifiers

**Data sources (1)**:
- **Type**: JDBC
- **Data source**: `pglab/%`
- **Parameters**: `-`

#### Step 3: Configure security settings

**Configure security settings:**
- **IAM role**: `AWSGlueServiceRoleDefault`
- **Security configuration**: `-`
- **Lake Formation configuration**: `-`

#### Step 4: Set output and scheduling

**Set output and scheduling:**
- **Database**: `raw`
- **Table name prefix** _(optional)_: `-`
- **Schedule**: `On demand`

![Verify and Configure](03-02-10-verify-and-configure.png)

If everything looks correct, click **Create crawler**.

### 1.10 Verify Crawler Creation

After successful creation, you should see the crawler properties:

**Crawler name**: `rdspg-hr`

**Status**: Ready (not yet run)

**Details:**
- **Description**: `-`
- **Crawler type**: JDBC
- **Last runtime**: `-` (never run)
- **Last updated**: December 3, 2026 (your timestamp)
- **Schedule**: On demand
- **Database**: `raw`
- **IAM role**: `AWSGlueServiceRoleDefault`
- **Data sources**: `pglab/%`

![rdspg-hr Properties](03-02-11-rdspg-hr-properties.png)

## Step 2: Run Crawler

### 2.1 Execute Crawler

1. In the AWS Glue console, navigate to **Data Catalog** → **Crawlers**
2. Select the **rdspg-hr** crawler (checkbox)
3. Click **Run crawler** or **Run** button

Alternatively, click the crawler name to open details, then click **Run**.

![Run Crawler](03-02-12-run-crawler.png)

**Crawler Status:**
- **Starting**: Initializing connections and ENIs
- **Running**: Crawling data source and inferring schema
- **Stopping**: Finalizing metadata writes
- **Ready**: Completed successfully

**Typical Runtime:**
- **Small databases** (< 100 tables): 2-5 minutes
- **Medium databases** (100-1000 tables): 5-15 minutes
- **Large databases** (> 1000 tables): 15-60+ minutes

### 2.2 Monitor Crawler Progress

While the crawler runs, you can:

1. **Refresh the page** to see updated status
2. **View CloudWatch Logs** for detailed progress
3. **Check Metrics** tab for DPU usage and runtime stats

**Expected console output:**
```
Crawler rdspg-hr is running...
```

### 2.3 Verify Crawler Completion

Once the crawler completes, check the results:

**Last run date**: December 3, 2026 (your timestamp)

**Tables added**: **8**

![Crawler Job Complete Date](03-02-13-crawler-job-complete-date.png)

**Success Indicators:**
- ✅ Status: **Ready**
- ✅ Tables added: **8**
- ✅ Tables updated: **0** (first run)
- ✅ Tables deleted: **0**

### 2.4 View Discovered Tables

Navigate to **Data Catalog** → **Catalog explorer** → **Databases** → **raw**

You should see **8 tables** created:

1. `rds_pg_labs_pglab_hr_countries`
2. `rds_pg_labs_pglab_hr_departments`
3. `rds_pg_labs_pglab_hr_employees`
4. `rds_pg_labs_pglab_hr_job_history`
5. `rds_pg_labs_pglab_hr_jobs`
6. `rds_pg_labs_pglab_hr_locations`
7. `rds_pg_labs_pglab_hr_regions`
8. `pg_buffercache` (PostgreSQL system table)

![Glue Data Catalog raw Database](03-02-14-glue-data-catalog-raw-database.png)

**Table Naming Convention:**
```
<instance>_<database>_<schema>_<table>
```

Example: `rds_pg_labs_pglab_hr_employees`
- **instance**: `rds_pg_labs` (RDS instance identifier)
- **database**: `pglab` (PostgreSQL database)
- **schema**: `hr` (schema name)
- **table**: `employees` (table name)

**Marc's UI Note:**
"The database did not appear in the AWS Glue console's main Databases view, but it was visible in the **Catalog Explorer** (which is shared with AWS Lake Formation). Catalog views can differ across services, so it's worth checking more than one place before concluding something failed."

## Understanding Crawler Output

### Table Metadata

Each discovered table contains:

**Schema Information:**
- **Column names**: Automatically detected
- **Data types**: Inferred (STRING, INT, BIGINT, DATE, etc.)
- **Nullable**: Whether column allows NULL values

**Location:**
- **Connection**: `rdspg-hr`
- **Database**: `pglab`
- **Schema**: `hr`
- **Table**: `<tablename>`

**Classification:**
- **Classification**: `postgresql`
- **Input format**: `org.apache.hadoop.mapred.SequoiaDBInputFormat` (or similar)
- **Output format**: `org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat`

**Row Count** _(if available)_:
- Some crawlers estimate row counts
- For RDS, this may require additional permissions

### Sample Table Schema: `employees`

```sql
CREATE EXTERNAL TABLE `rds_pg_labs_pglab_hr_employees` (
  `employee_id` int,
  `first_name` string,
  `last_name` string,
  `email` string,
  `phone_number` string,
  `hire_date` date,
  `job_id` string,
  `salary` decimal(8,2),
  `commission_pct` decimal(2,2),
  `manager_id` int,
  `department_id` int
)
STORED AS INPUTFORMAT 
  'org.apache.hadoop.mapred.SequoiaDBInputFormat' 
OUTPUTFORMAT 
  'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat'
LOCATION
  'rds-pg-labs.pglab.hr.employees'
TBLPROPERTIES (
  'connectionName'='rdspg-hr',
  'classification'='postgresql'
)
```

**Usage in Athena:**
```sql
SELECT * FROM "raw"."rds_pg_labs_pglab_hr_employees" LIMIT 10;
```

## Crawler Best Practices

### 1. Naming Conventions

**Crawlers:**
- Use descriptive names: `<source>-<database>-<schema>`
- Examples: `rdspg-hr`, `s3-datalake-sales`, `dynamo-orders`

**Databases:**
- Organize by data layer: `raw`, `staging`, `curated`
- Or by source: `rds_pglab`, `s3_datalake`, `dynamo_transactions`

**Tables:**
- Let crawlers auto-name, or use prefixes: `raw_`, `src_`

### 2. Scheduling Strategy

**Development:**
- **On demand**: Manual control, test incremental updates

**Production:**
- **Scheduled**: Daily/hourly based on data refresh frequency
- **Event-driven**: Lambda triggers crawler after ETL job completes
- **Schema change detection**: Only when schema evolves

**Cost Optimization:**
- **Incremental crawls**: Only scan new partitions (S3)
- **Sample size**: Reduce data scanned for schema inference
- **DPU allocation**: Use fewer DPUs for small data sources

### 3. IAM Permissions

Crawler IAM role needs:
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "glue:*",
                "s3:GetObject",
                "s3:PutObject",
                "logs:CreateLogGroup",
                "logs:CreateLogStream",
                "logs:PutLogEvents",
                "ec2:CreateNetworkInterface",
                "ec2:DescribeNetworkInterfaces",
                "ec2:DeleteNetworkInterface"
            ],
            "Resource": "*"
        }
    ]
}
```

**Least Privilege:**
- Restrict Glue actions to specific databases
- Limit S3 access to specific buckets
- Use resource-based policies for fine-grained control

### 4. Schema Evolution

**Add new columns only:**
- Preserves existing column order
- Doesn't remove columns
- Safe for downstream queries

**Update all table metadata:**
- Reflects column additions, deletions, and type changes
- May break downstream queries if columns removed
- Use carefully in production

**Delete tables not in source:**
- Cleans up orphaned tables
- Dangerous if data source is temporarily unavailable
- Disable in production unless intentional

### 5. Performance Tuning

**Reduce DPU usage:**
- Default: 2 DPUs minimum
- For small databases: 2 DPUs sufficient
- For large S3 datasets: Increase to 10+ DPUs

**Partition awareness:**
- S3 crawlers can detect partition structure
- Use Hive-style partitions: `year=2024/month=12/day=03/`
- Enable "Create a single schema for each S3 path"

**Sampling:**
- For S3: Set sample size percentage (e.g., 1%)
- Faster crawls, potential schema inaccuracies
- Use for initial discovery, then disable

## Troubleshooting

### Issue: Crawler fails with "Connection error"

**Possible Causes:**
1. Security group missing self-referencing All TCP rule
2. VPC subnet has no available IP addresses for ENIs
3. Glue connection credentials invalid

**Solution:**
```bash
# Verify security group rules
aws ec2 describe-security-groups --group-ids sg-0fa5dcb93c308cbd

# Check Glue connection
aws glue get-connection --name rdspg-hr

# Test connection manually from VS Code Server
psql -h rds-pg-labs.csnumjvv5rpa.us-east-2.rds.amazonaws.com \
     -p 5432 -U postgres -d pglab
```

### Issue: Crawler discovers 0 tables

**Possible Causes:**
1. Include path incorrect (typo in database/schema name)
2. Schema has no tables
3. IAM role lacks Glue Data Catalog write permissions

**Solution:**
1. Verify include path: `pglab/%` matches your database name
2. Check RDS has tables:
   ```sql
   \dt hr.*
   ```
3. Verify IAM role permissions:
   ```bash
   aws iam get-role-policy --role-name AWSGlueServiceRoleDefault \
       --policy-name AWSGlueServiceRole
   ```

### Issue: Crawler discovers wrong schema

**Cause:** Classifiers prioritized incorrectly or custom classifier needed

**Solution:**
1. Check classifier order in crawler configuration
2. Create custom classifier if needed
3. Exclude problematic tables with exclude pattern

### Issue: "Insufficient permissions to create ENI"

**Cause:** IAM role lacks EC2 network interface permissions

**Solution:** Add `ec2:CreateNetworkInterface`, `ec2:DescribeNetworkInterfaces`, `ec2:DeleteNetworkInterface` to IAM role

### Issue: Tables have incorrect column types

**Cause:** Crawler inferred types from sample data

**Solution:**
1. Manually edit table schema in Data Catalog
2. Create custom classifier with explicit type mapping
3. Use Glue ETL job to cast types explicitly

## Key Takeaways

### 1. What a Crawler Does
A crawler connects to a data store, goes through a prioritized list of classifiers to determine the schema, and creates metadata tables in the Data Catalog. That metadata is what the next step—the AWS Glue ETL Job for ingestion—depends on.

**Value Proposition:** Automates the most tedious part of data engineering (schema definition and maintenance).

### 2. Setup Flow
In the Glue console, under **Data Catalog**, I created a crawler named `rdspg-hr`, added a JDBC data store, assigned the IAM role `AWSGlueServiceRoleDefault`, set it to **Run on Demand**, and saved the output to the Glue database `raw`.

**Key Configuration:**
- **Data source**: PostgreSQL via `rdspg-hr` connection
- **Include path**: `pglab/%` (all tables in `hr` schema)
- **Schedule**: On demand (manual trigger)
- **Output**: `raw` database

### 3. Workaround When the Workshop Doesn't Match the Console
The JDBC connection `rdspg-hr` was not directly selectable as a "JDBC connection" in the new UI. Instead, I chose **PostgreSQL** as the data source type, then selected the `rdspg-hr` connection. Doing so automatically generated the JDBC data source configuration.

**Adaptation Strategy:** When instructions say "choose X" but X doesn't exist, look for Y that achieves the same goal. Test the workaround, document it, and escalate if issues arise.

### 4. Result of the Run
After running the crawler, **8 tables** were added to the Glue database:
- 7 HR schema tables (countries, departments, employees, job_history, jobs, locations, regions)
- 1 system table (pg_buffercache)

Under **Data Catalog** → **Databases** → **Tables**, the table names are prefixed with the database name and schema name (e.g., `rds_pg_labs_pglab_hr_employees`).

### 5. Where the Database Shows Up
The database did not appear in the AWS Glue console's main "Databases" view, but it was visible in the **Catalog Explorer** (Lake Formation integration).

**Important Lesson:** Catalog views can differ across services (Glue console vs. Catalog Explorer vs. Athena). Check multiple interfaces before concluding something failed.

### 6. Permissions Still Matter
The crawler runs under an IAM role, so the role should follow **least privilege** and have only the access it needs to:
- Read from the source database (via Glue connection)
- Write metadata to the Data Catalog
- Create ENIs in the VPC (for JDBC connections)
- Access Secrets Manager (for credentials)

Even in a workshop setup, this is a good habit to practice because crawlers touch real connections and credentials.

### 7. Document Your Own Findings
Noting what differed from the official steps, along with screenshots as proof, makes the work reproducible and helpful for other learners. This ties directly to sharing lessons with the community.

**As an AWS Community Builder applicant**, documenting these adaptations demonstrates:
- Problem-solving ability beyond rote instruction-following
- Real-world troubleshooting skills
- Value to learners facing the same UI mismatches
- Contribution to collective AWS knowledge

## Next Steps

With the crawler successfully run and tables populated in the Data Catalog, you can now:

1. **[03-03-create-ingest-job](../03-03-create-ingest-job/)** - Create Glue ETL job to ingest data from RDS to S3
2. **Query tables via Amazon Athena** - Use the Data Catalog metadata for SQL queries
3. **Schedule incremental crawls** - Keep catalog synchronized with source schema changes
4. **Build data pipelines** - Use discovered schemas in Glue Studio visual ETL

## Additional Resources

- [AWS Glue Crawlers Documentation](https://docs.aws.amazon.com/glue/latest/dg/add-crawler.html)
- [Glue Crawler Classifiers](https://docs.aws.amazon.com/glue/latest/dg/add-classifier.html)
- [Crawler Scheduling](https://docs.aws.amazon.com/glue/latest/dg/schedule-crawler.html)
- [Troubleshooting Crawlers](https://docs.aws.amazon.com/glue/latest/dg/troubleshooting-crawlers.html)
- [Data Catalog Best Practices](https://docs.aws.amazon.com/prescriptive-guidance/latest/serverless-etl-aws-glue/data-catalog-best-practices.html)

## Estimated Time

- **Crawler creation**: 10 minutes
- **Crawler execution**: 2-5 minutes (for 8 tables)
- **Verification**: 5 minutes
- **Total**: ~15-20 minutes

---

**Note**: Crawlers can be re-run to update schema when source data evolves. For production systems, enable incremental crawling and schema versioning to track changes over time.
