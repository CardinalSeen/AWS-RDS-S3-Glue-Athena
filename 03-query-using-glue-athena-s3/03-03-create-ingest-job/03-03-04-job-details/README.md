# AWS Glue Job Details Configuration

> **📚 Based on AWS Workshop Studio**: [Analytics with Glue and Athena - Task 3: Subtask 3](https://catalog.us-east-1.prod.workshops.aws/workshops/2a5fc82d-2b5f-4105-83c2-91a1b4d7abfe/en-US/3-intermediate/analytics-glue-athena/task3/subtask3)
>
> This guide is adapted from the official AWS Workshop Studio content with additional troubleshooting, UI updates (2024-2026), and production best practices.

## Overview

The Job Details tab in AWS Glue Studio controls all aspects of your ETL job execution environment, from IAM permissions and Glue version to worker configuration and job bookmarks. Proper configuration ensures optimal performance, cost efficiency, and reliable data processing.

This guide provides comprehensive documentation of every job detail setting, production best practices, and cost optimization strategies.

## Job Details Tab Structure

The Job Details tab contains the following sections:

1. **Basic properties** - Name and description
2. **IAM role** - Permissions for job execution
3. **Type and Glue version** - Execution engine
4. **Worker configuration** - Compute resources
5. **Job bookmark** - Incremental processing
6. **Advanced properties** - Timeouts, retries, monitoring

## Basic Properties

### Name

**Purpose:** Unique identifier for the job

**Requirements:**
- Alphanumeric and hyphens only
- Max 255 characters
- Unique within AWS account/region

**Naming conventions:**
```
<source>-<target>-<entity>        # rdspg-s3-employees
<layer>-<domain>-<entity>         # raw-hr-employees
<verb>-<source>-<target>          # ingest-rds-datalake
```

**Example:** `rdspg-hr`

![Name Field](03-03-04-01-name-rdspg-hr.png)

### Description

**Purpose:** Human-readable explanation of job purpose

**Best practices:**
- State data flow: source → target
- Mention transformation logic
- Note dependencies or prerequisites
- Include SLA or schedule info

**Example:**
```
Ingest employees data from RDS PostgreSQL (pglab.hr schema)
to S3 Data Lake in Parquet format. Runs daily at 2 AM UTC.
Transforms decimal salary fields to int for Athena optimization.
```

## IAM Role

### Purpose

The IAM role grants the Glue job permissions to:
- Read from data sources (RDS, S3, DynamoDB)
- Write to data targets (S3, Redshift, DynamoDB)
- Access AWS Secrets Manager (for credentials)
- Create ENIs in VPC (for JDBC connections)
- Write logs to CloudWatch
- Update Glue Data Catalog

### Configuration

**IAM role**: `AWSGlueServiceRoleDefault`

![IAM Role](03-03-04-02-iam-role-aws-glue-service-role-default.png)

**Buttons:**
- **Create new role**: Launch IAM role creation wizard
- **Edit role**: Open IAM console to modify role permissions
- **View role details in IAM**: Link to role summary page

### Required Permissions

**Minimum policy:**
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
                "ec2:DeleteNetworkInterface",
                "secretsmanager:GetSecretValue"
            ],
            "Resource": "*"
        }
    ]
}
```

**Production refinement:**
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::source-bucket/*"
        },
        {
            "Effect": "Allow",
            "Action": "s3:PutObject",
            "Resource": "arn:aws:s3:::rdspg-*/output/*"
        },
        {
            "Effect": "Allow",
            "Action": "secretsmanager:GetSecretValue",
            "Resource": "arn:aws:secretsmanager:*:*:secret:glue*"
        }
    ]
}
```

## Type and Glue Version

### Type

**Options:**
- **Spark**: Distributed processing (most common)
- **Python Shell**: Single-node Python scripts (< 1GB data)
- **Ray**: Distributed Python (ML/AI workloads)

**When to use Spark:**
- Data > 1GB
- Need parallel processing
- Using DataFrames/SQL
- Standard ETL transformations

**When to use Python Shell:**
- Data < 1GB
- Simple scripting tasks
- API calls or file manipulation
- Cost-sensitive small jobs

![Type: Spark](03-03-04-02-iam-role-aws-glue-service-role-default.png)

### Glue Version

**Current versions:**
- **Glue 4.0** (Recommended): Spark 3.3, Scala 2, Python 3
- **Glue 3.0**: Spark 3.1, Scala 2, Python 3
- **Glue 2.0**: Spark 2.4, Scala 2, Python 3 (deprecated)

**Glue 4.0 improvements:**
- **Bug fixes**: PostgreSQL enum parsing (critical for this lab!)
- **Performance**: 2x faster shuffle operations
- **Connectors**: Better JDBC driver compatibility
- **Python 3.10**: Latest features and security patches

**Selection:** `Glue 4.0 - Supports Spark 3.3, Scala 2, Python 3`

**Marc's Critical Discovery:**
"Upgrading to AWS Glue 4.0 resolved the legacy POSTGRESQL enum parsing error, allowing the ETL job to cleanly write Snappy-compressed Parquet files to S3."

### System Tables for Jobs - New

**Purpose:** Enable Glue to generate detailed execution metrics

**Status:** ☐ Not available (feature in preview)

**When available:**
- Automatic job statistics collection
- Query job history via SQL
- Performance trend analysis

## Language

**Default:** Python 3

**Purpose:** Script generation language for auto-generated code

**Note:** Visual ETL jobs don't require manual scripting, but Glue generates Python/Scala code behind the scenes that you can view/edit in the Script tab.

![Language: Python 3](03-03-04-02-iam-role-aws-glue-service-role-default.png)

## Worker Configuration

### Worker Type

**Options:**

| Type | vCPU | Memory | Use Case | Cost ($/hr) |
|------|------|--------|----------|-------------|
| **G 1X** | 4 | 16GB | Standard ETL | $0.44 |
| **G 2X** | 8 | 32GB | Memory-intensive | $0.88 |
| **G 025X** | 2 | 4GB | Dev/test, small data | $0.22 |
| **G 4X** | 16 | 64GB | Very large datasets | $1.76 |
| **Z 2X** | 8 | 32GB + ML libraries | ML feature engineering | $0.88 |

**Selection:** `G 1X (4vCPU and 16GB RAM)`

![Worker Type](03-03-04-03-number-of-workers.png)

**Recommendation:**
- **Dev/test**: G.025X (save costs)
- **Production < 10GB**: G.1X
- **Production 10-100GB**: G.2X
- **Production > 100GB**: G.4X or increase worker count

### Scaling Profile

**Purpose:** Automatically adjust worker count based on workload

**Status:** Disabled (requires Glue 6.0 or later)

**When enabled:**
- Glue adds workers during peak load
- Removes workers when idle
- Balances cost and performance

**Configuration example:**
```
Min workers: 2
Max workers: 10
Target utilization: 75%
```

### Automatically Scale the Number of Workers

**Purpose:** Dynamic worker allocation (Glue 3.0+)

**Status:** ☐ Unchecked

**Behavior when enabled:**
- Glue adds/removes workers based on data volume
- Requires Glue 3.0+
- No effect when scaling profile is "Balanced"

**Production use case:**
- Variable data volumes (e.g., daily data varies 1-100GB)
- Cost optimization for unpredictable workloads

### Requested Number of Workers

**Purpose:** Fixed worker count for job execution

**Value:** `2`

**Minimum:** 2 workers (Glue requirement for Spark jobs)

**Calculation:**
```
Total DPUs = Number of Workers × DPUs per Worker

For G.1X:
- 1 worker = 1 DPU
- 2 workers = 2 DPUs

Cost per run:
DPU-hours = 2 DPUs × Runtime (hours)
Cost = DPU-hours × $0.44/DPU-hour

Example: 2 workers × 0.1 hours = 0.2 DPU-hours = $0.088
```

![Number of Workers](03-03-04-03-number-of-workers.png)

**Scaling guidance:**

| Data Volume | Workers | Estimated Runtime |
|-------------|---------|-------------------|
| < 1GB | 2 | 1-2 minutes |
| 1-10GB | 2-5 | 2-10 minutes |
| 10-100GB | 5-20 | 10-30 minutes |
| > 100GB | 20-50 | 30-120 minutes |

## Job Bookmark

### Purpose

**Job bookmarks** enable incremental ETL by tracking processed data.

**How it works:**
1. First run: Process all data, store high water mark
2. Subsequent runs: Only process new data since last bookmark
3. Bookmark keys: Use primary key, timestamp, or sequence number

### Configuration

**Job bookmark**: `Disable`

**Options:**
- **Enable**: Incremental processing (recommended for production)
- **Disable**: Full refresh every run (use for initial load or small tables)
- **Pause**: Temporarily disable without losing bookmark state

![Job Bookmark](03-03-04-04-job-bookmark.png)

### When to Enable

**Use cases:**
- Daily/hourly incremental loads
- Large tables (> 1GB)
- Append-only data (logs, events, transactions)
- Change Data Capture (CDC) workflows

**Requirements:**
- Table has sortable key (timestamp, sequence number, primary key)
- Data not updated in place (only inserts/appends)
- Job configured to use bookmark keys in transformation

### Example: Bookmark Keys

**Transformation code:**
```python
# Read with bookmark
source_df = glueContext.create_dynamic_frame.from_catalog(
    database="raw",
    table_name="orders",
    transformation_ctx="source_df",
    additional_options={
        "jobBookmarkKeys": ["order_id"],
        "jobBookmarkKeysSortOrder": "asc"
    }
)
```

**Behavior:**
- **Run 1**: Processes order_id 1-10000, stores bookmark at 10000
- **Run 2**: Only processes order_id 10001+

## Advanced Properties

### Job Run Queuing

**Purpose:** Queue job runs when capacity unavailable

**Status:** ☐ Unchecked

**Behavior when enabled:**
- Job waits in queue if service limits reached
- Automatically starts when capacity available
- Useful for high-concurrency environments

**Cost implication:** No additional cost (only charged when running)

### Flex Execution

**Purpose:** Run jobs on spare capacity at reduced cost

**Status:** ☐ Unchecked

**Behavior when enabled:**
- Job waits for spare capacity (unpredictable start time)
- 34% cost reduction ($0.29/DPU-hour vs. $0.44)
- May take hours to start

**Use cases:**
- Non-time-sensitive workloads
- Batch jobs with flexible deadlines
- Cost-sensitive environments

**Not recommended for:**
- SLA-driven pipelines
- Real-time/near-real-time ETL
- Jobs with downstream dependencies

### Number of Retries

**Purpose:** Automatically retry failed jobs

**Value:** `0`

**Recommended:** 2-3 for production

**Retry behavior:**
- **Transient failures**: Network issues, rate limits, temporary resource unavailability
- **Persistent failures**: Code errors, schema mismatches, permission issues

**Example:**
```
Retry 0: Job fails (network timeout)
Retry 1: Job fails (rate limit)
Retry 2: Job succeeds
```

**Production setting:**
```
Number of retries: 3
Delay between retries: 1 minute (automatic)
```

### Job Timeout (minutes)

**Purpose:** Maximum execution time before automatic termination

**Value:** `480 minutes` (8 hours)

**Default:** 2,880 minutes (48 hours) for Glue 4.0

**Calculation guidance:**

| Data Volume | Expected Runtime | Timeout Setting |
|-------------|------------------|-----------------|
| < 1GB | 1-2 minutes | 10 minutes |
| 1-10GB | 2-10 minutes | 30 minutes |
| 10-100GB | 10-60 minutes | 120 minutes |
| > 100GB | 1-4 hours | 480 minutes |

**Production recommendation:** Set timeout to 2-3x expected runtime

**Cost protection:** Prevents runaway jobs from incurring unlimited costs

### Usage Profile

**Purpose:** Monitor job resource utilization patterns

**Value:** `-` (not set)

**When enabled:**
- Tracks CPU, memory, disk usage
- Identifies bottlenecks
- Suggests optimizations

**Cost:** No additional charge

## Hidden Settings (Scroll Required)

### Maximum Concurrency

**Purpose:** Limit concurrent job runs

**Default:** 1 (one run at a time)

**Use cases:**
- Prevent resource contention
- Avoid database connection limits
- Control cost during testing

**Production setting:** 1-3 (depends on source system capacity)

### Script Filename and Path

**Purpose:** Custom script location for code-based jobs

**Visual ETL jobs:** Auto-generated, not editable in UI

**To view/edit script:**
1. Click **Script** tab
2. View auto-generated Python/Scala code
3. Edit if needed (switches to code mode)

### Python Library Path

**Purpose:** Additional Python libraries for job execution

**Format:** `s3://bucket/path/lib.zip` or `s3://bucket/path/lib.whl`

**Example:**
```
s3://my-libs/pandas-2.0.0-py3-none-any.whl
```

### Dependent JARs Path

**Purpose:** Additional Java libraries for JDBC drivers, custom connectors

**Format:** `s3://bucket/path/lib.jar`

**Example:**
```
s3://my-jars/postgresql-42.5.1.jar
```

## Cost Analysis

### Cost Formula

```
Job Cost = DPU-hours × DPU Rate

DPU-hours = Workers × Runtime (hours)
DPU Rate = $0.44/hour (standard) or $0.29/hour (flex)
```

### Example Calculations

**Small job (2 workers, 2 minutes):**
```
DPU-hours = 2 × (2/60) = 0.067 DPU-hours
Cost = 0.067 × $0.44 = $0.029
```

**Medium job (5 workers, 10 minutes):**
```
DPU-hours = 5 × (10/60) = 0.833 DPU-hours
Cost = 0.833 × $0.44 = $0.37
```

**Large job (20 workers, 1 hour):**
```
DPU-hours = 20 × 1 = 20 DPU-hours
Cost = 20 × $0.44 = $8.80
```

### Cost Optimization Strategies

**1. Right-size workers:**
- Start with 2 workers
- Monitor runtime and resource utilization
- Increase only if job is CPU/memory bound

**2. Enable job bookmarks:**
- Reduce data processed by 90%+ after initial load
- Example: 100GB → 1GB incremental (99% cost reduction)

**3. Use G.025X for dev/test:**
- 50% cost reduction vs. G.1X
- Example: $0.22/DPU-hour vs. $0.44/DPU-hour

**4. Compress output:**
- Snappy compression reduces S3 storage by 70-80%
- Faster queries (less data scanned)

**5. Schedule during off-peak:**
- Flex execution for non-urgent jobs (34% discount)
- Avoid peak hours for predictable performance

## Troubleshooting

### Issue: Job runs out of memory

**Symptom:** `java.lang.OutOfMemoryError` in logs

**Solutions:**
1. Upgrade worker type: G.1X → G.2X
2. Increase worker count
3. Optimize transformations (avoid collect(), cache() on large datasets)

### Issue: Job timeout before completion

**Symptom:** Job status "Failed" with timeout message

**Solutions:**
1. Increase timeout setting
2. Add more workers
3. Optimize query pushdown
4. Enable job bookmarks (reduce data processed)

### Issue: "Insufficient capacity" error

**Symptom:** Job fails to start

**Solutions:**
1. Enable job run queuing
2. Retry during off-peak hours
3. Use different AWS region
4. Contact AWS Support to increase service limits

### Issue: High costs

**Symptom:** Unexpected AWS Glue charges

**Solutions:**
1. Enable job bookmarks (reduce incremental data)
2. Optimize worker count (monitor CloudWatch metrics)
3. Set aggressive timeout (prevent runaway jobs)
4. Use G.025X for development/testing

## Best Practices Summary

### Job Configuration

**Naming:**
- ✅ Use descriptive, structured names
- ✅ Include source, target, and entity
- ❌ Avoid generic names like "job1", "etl-job"

**IAM:**
- ✅ Use least privilege permissions
- ✅ Separate roles for dev/prod environments
- ❌ Don't use `*` wildcard for all resources

**Glue Version:**
- ✅ Use latest stable version (4.0)
- ✅ Test upgrades in dev before prod
- ❌ Don't use deprecated versions (2.0)

**Workers:**
- ✅ Start with 2, scale based on metrics
- ✅ Use G.025X for dev, G.1X for prod
- ❌ Don't over-provision (wastes money)

**Job Bookmarks:**
- ✅ Enable for incremental loads
- ✅ Disable for full refresh or initial load
- ❌ Don't enable without proper bookmark keys

**Retries:**
- ✅ Set to 2-3 for production
- ✅ Monitor retry patterns (indicates systemic issues)
- ❌ Don't set too high (masks real problems)

**Timeout:**
- ✅ Set to 2-3x expected runtime
- ✅ Monitor actual runtime, adjust accordingly
- ❌ Don't set too low (causes false failures)

## Screenshots Reference

All job details configuration is documented with screenshots:

1. [Visual ETL Interface](03-03-04-00-visual-etl-notebook-interface.png)
2. [Name Field](03-03-04-01-name-rdspg-hr.png)
3. [IAM Role](03-03-04-02-iam-role-aws-glue-service-role-default.png)
4. [Worker Configuration](03-03-04-03-number-of-workers.png)
5. [Job Bookmark](03-03-04-04-job-bookmark.png)

## Additional Resources

- [AWS Glue Job Parameters](https://docs.aws.amazon.com/glue/latest/dg/aws-glue-programming-etl-glue-arguments.html)
- [Glue Job Monitoring](https://docs.aws.amazon.com/glue/latest/dg/monitor-glue.html)
- [Job Bookmarks](https://docs.aws.amazon.com/glue/latest/dg/programming-etl-bookmarks.html)
- [Glue Pricing](https://aws.amazon.com/glue/pricing/)
- [Performance Tuning](https://docs.aws.amazon.com/prescriptive-guidance/latest/serverless-etl-aws-glue/performance-tuning.html)

---

**Note**: Job details can be modified after creation. Changes take effect on the next job run, not currently running jobs.
