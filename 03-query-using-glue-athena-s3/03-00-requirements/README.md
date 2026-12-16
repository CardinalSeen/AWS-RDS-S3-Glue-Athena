# Requirements: AWS Glue Setup

> **📚 Based on AWS Workshop Studio**: [Analytics with Glue and Athena - Task 3](https://catalog.us-east-1.prod.workshops.aws/workshops/2a5fc82d-2b5f-4105-83c2-91a1b4d7abfe/en-US/3-intermediate/analytics-glue-athena/task3)
>
> This guide is adapted from the official AWS Workshop Studio content with additional troubleshooting, UI updates (2024-2026), and production best practices.

## Overview

Before building production-grade ETL pipelines with AWS Glue, you must establish proper IAM permissions and create a data catalog database. This requirements phase ensures AWS Glue can access your RDS database, read secrets from AWS Secrets Manager, write data to Amazon S3, and organize metadata in the AWS Glue Data Catalog.

Unlike the federated query approach in the previous section, this workflow extracts data from RDS, transforms it using AWS Glue ETL jobs, loads it into S3 in optimized formats (Parquet, ORC), and queries it via Amazon Athena for high-performance analytics.

## What is AWS Glue?

**AWS Glue** is a fully managed extract, transform, and load (ETL) service that makes it easy to prepare and load your data for analytics. Key components include:

### AWS Glue Data Catalog
- **Central metadata repository** for all your data assets
- Stores table definitions, schema information, and partition metadata
- Acts as a Hive-compatible metastore for Athena, Redshift Spectrum, and EMR

### AWS Glue Crawlers
- **Automatically discover** schema from data sources
- Scan databases (RDS, DynamoDB) or files (S3) to infer structure
- Populate the Data Catalog with table definitions

### AWS Glue ETL Jobs
- **Serverless Apache Spark** or Python Shell environments
- Transform and clean data at scale
- Write output to S3, Redshift, or other targets

### AWS Glue Connections
- Securely connect to JDBC data sources (RDS, Redshift)
- Store connection parameters and credentials
- Run in your VPC for private network access

## Why Use Glue + S3 Instead of Federated Queries?

| Aspect | Federated Query (Previous) | Glue ETL + S3 (This Section) |
|--------|---------------------------|------------------------------|
| **Data Location** | Remains in RDS | Copied to S3 |
| **Query Performance** | 10-30 seconds | <1 second (with partitioning) |
| **Data Freshness** | Real-time | Scheduled (hourly, daily) |
| **Cost at Scale** | High (Lambda + RDS load) | Low (S3 storage + one-time ETL) |
| **RDS Impact** | Queries hit production DB | No production impact |
| **Best For** | Ad-hoc exploration | Production analytics, dashboards |
| **Data Formats** | N/A (direct query) | Parquet, ORC (columnar, compressed) |

**Use Case:** If you're querying the same RDS data repeatedly for dashboards or BI tools, Glue ETL to S3 provides **10-100x faster queries** at a fraction of the cost.

## Prerequisites

Before starting, ensure you have completed:
- ✅ [Prerequisites](../../00-prerequisites/) - CloudFormation stack deployment
- ✅ [Prepare the Environment](../../01-prepare-the-environment/) - Database setup and S3 bucket creation
- ✅ [Athena Federated Query](../../02-query-using-amazon-athena-federated-query/) - Understanding of data source connectivity
- ✅ RDS PostgreSQL instance `rds-pg-labs` is running with HR data
- ✅ S3 bucket `rdspg-<AccountId>` exists

## Architecture Diagram

```
┌──────────────────────────────────────────────────────────────────────┐
│                   AWS Glue ETL Pipeline Architecture                 │
├──────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌─────────────┐    ┌──────────────┐    ┌────────────────────────┐ │
│  │   RDS       │───▶│  AWS Glue    │───▶│   Amazon S3            │ │
│  │  PostgreSQL │    │  Crawler     │    │   (Data Lake)          │ │
│  │  (Source)   │    │              │    │   rdspg-<AccountId>/   │ │
│  └─────────────┘    └──────────────┘    └────────────────────────┘ │
│         │                   │                        │               │
│         │                   ▼                        ▼               │
│         │          ┌──────────────┐        ┌────────────────────┐  │
│         │          │  AWS Glue    │        │   Amazon Athena    │  │
│         │          │  Data        │◀───────│   (SQL Queries)    │  │
│         │          │  Catalog     │        │                    │  │
│         │          └──────────────┘        └────────────────────┘  │
│         │                   ▲                                       │
│         │                   │                                       │
│         └──────────────────▶│                                       │
│                    ┌──────────────┐                                │
│                    │  AWS Glue    │                                │
│                    │  ETL Job     │                                │
│                    │  (Transform) │                                │
│                    └──────────────┘                                │
│                             │                                       │
│  ┌──────────────────────────┼──────────────────────────┐          │
│  │         IAM Role: AWSGlueServiceRoleDefault         │          │
│  │  • AWSGlueServiceRole (Glue operations)            │          │
│  │  • SecretsManagerReadWrite (RDS credentials)       │          │
│  │  • AmazonS3FullAccess (S3 read/write)              │          │
│  └────────────────────────────────────────────────────┘          │
└──────────────────────────────────────────────────────────────────────┘
```

## Step 1: Create an IAM Role for AWS Glue

AWS Glue requires an IAM service role to access your resources on your behalf. This role needs permissions to:
- Read metadata and execute Glue operations
- Access RDS credentials from AWS Secrets Manager
- Read from and write to Amazon S3
- Create network interfaces in your VPC

### 1.1 Navigate to IAM Console

1. Open the [AWS IAM Console](https://console.aws.amazon.com/iam/)
2. In the left navigation pane, choose **Roles**

![IAM Site](03-00-01-iam-site.png)

### 1.2 Create New Role

1. Click **Create role**

![Choose Role](03-00-02-choose-role.png)

### 1.3 Select Trusted Entity

1. For **Trusted entity type**, select **AWS service**
2. Under **Use case**, find and select **Glue**
3. The use case **Glue** should be automatically selected
4. Click **Next**

![Create Role - Select Glue](03-00-03-create-role.png)

**What this does:** This establishes a trust relationship allowing AWS Glue to assume this role and perform actions on your behalf.

### 1.4 Choose AWS Glue Service

Verify that **Glue** is selected as the service that will use this role.

![Choose Glue](03-00-04-choose-glue.png)

### 1.5 Attach Permission Policies

On the **Add permissions** page, search for and select the following AWS Managed Policies:

#### Required Policies:

1. **AWSGlueServiceRole**
   - Allows Glue to access Glue resources, CloudWatch Logs, and EC2 for VPC connections
   - **Why needed:** Core Glue operations, logging, and VPC networking

2. **SecretsManagerReadWrite**
   - Grants read/write access to AWS Secrets Manager
   - **Why needed:** Retrieve RDS database credentials securely

3. **AmazonS3FullAccess**
   - Full access to all S3 buckets
   - **Why needed:** Read source data and write transformed output to S3

![Choose Permission Policies](03-00-05-choose-permission-policies.png)

**Security Note:** In production, consider using more restrictive S3 policies that limit access to specific buckets:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:PutObject",
                "s3:DeleteObject"
            ],
            "Resource": "arn:aws:s3:::rdspg-<AccountId>/*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "s3:ListBucket"
            ],
            "Resource": "arn:aws:s3:::rdspg-<AccountId>"
        }
    ]
}
```

Click **Next**.

### 1.6 Add Optional Tags

Add tags to help organize and track your IAM roles:

- **Key**: `Name`
- **Value**: `AWSGlueServiceRoleDefault`

Additional recommended tags:
- **Key**: `Environment`, **Value**: `Development`
- **Key**: `Project`, **Value**: `RDS-Glue-Athena-Workshop`
- **Key**: `ManagedBy`, **Value**: `IAM`

![Add Optional Tags](03-00-06-add-optional-tags.png)

Click **Next**.

### 1.7 Review and Create Role

#### Role Details:

**Role name**: `AWSGlueServiceRoleDefault`

**Description**: `Allows Glue to call AWS services on your behalf.`

**Important Naming Convention:**
- Role name **must be prefixed** with `AWSGlueServiceRole` (e.g., `AWSGlueServiceRoleDefault`, `AWSGlueServiceRole-DataLake`)
- AWS Glue managed policies expect this naming convention
- Without this prefix, you must add custom `iam:PassRole` permissions

**Trust Policy:**
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "Service": "glue.amazonaws.com"
            },
            "Action": "sts:AssumeRole"
        }
    ]
}
```

**Permissions Summary:**
- AmazonS3FullAccess (AWS managed)
- AWSGlueServiceRole (AWS managed)
- SecretsManagerReadWrite (AWS managed)

![Final Review and Create Role](03-00-07-final-review-and-create-role.png)

Click **Create role**.

### 1.8 Verify Role Creation

After creation, you should see the success message and role details:

**Role ARN**: `arn:aws:iam::<AccountId>:role/AWSGlueServiceRoleDefault`

**Creation date**: December 03, 2026, 17:09 (UTC+08:00)

**Permissions policies (3)**:
- AmazonS3FullAccess
- AWSGlueServiceRole
- SecretsManagerReadWrite

![Output of AWSGlueServiceRoleDefault](03-00-08-output-of-awsglueservicedefault.png)

## Step 2: Create Database for Data Lake

The AWS Glue Data Catalog organizes metadata into databases and tables. Creating a database provides a logical container for tables that represent your ETL output in S3.

### Important: AWS Glue UI Changes

⚠️ **UI Update Alert**

The AWS Glue console interface has changed significantly:

**Old UI (Workshop Instructions):**
- **Databases** and **Tables** were direct links in the navigation pane under "Data Catalog"

**New UI (Current):**
- **Catalog explorer** is now the main section
- **Databases** and **Tables** are nested under "Catalog explorer"
- Database creation via console may be limited in some regions

### Option 1: Create Database via Console (If Available)

1. Open the [AWS Glue Console](https://console.aws.amazon.com/glue/)
2. In the left navigation, expand **Data Catalog**
3. Click **Catalog explorer**
4. Under **Databases**, click **Create database**
5. Enter database details:
   - **Database name**: `raw`
   - **Description**: `Raw data ingested from RDS PostgreSQL`
   - **Location**: Leave blank (uses default S3 location)
6. Click **Create database**

### Option 2: Create Database via AWS CLI (Recommended)

If the console doesn't allow database creation, use the AWS CLI from your VS Code Server terminal.

#### Using VS Code Server Terminal

Since the workshop originally used AWS Cloud9 (which is no longer accessible), use the **VS Code Server URL** from your CloudFormation stack outputs.

1. Access VS Code Server via the `VSCodeSvrURL`
2. Open the integrated terminal
3. Run the following AWS CLI command:

```bash
aws glue create-database \
  --catalog-id <YourAccountId> \
  --database-input '{"Name":"raw"}'
```

**Replace `<YourAccountId>`** with your actual AWS Account ID (e.g., `693855464249`).

#### Full Example:

```bash
aws glue create-database \
  --catalog-id 693855464249 \
  --database-input '{"Name":"raw"}'
```

![Create Glue Database Code](03-00-09-create-glue-database-code.png)

**Expected Output:**
```
(No output indicates success)
```

### 2.1 Verify Database Creation in Console

After creating the database (via console or CLI), verify it appears in the AWS Glue console:

1. Go to [AWS Glue Console](https://console.aws.amazon.com/glue/)
2. Navigate to **Catalog explorer**
3. Expand **AWS Glue** → **Catalogs** → **AwsDataCatalog** → **Databases**
4. You should see the `raw` database listed

![Output Glue Data Catalog Database](03-00-10-output-glue-data-catalog-database.png)

**Database Properties:**
- **Name**: `raw`
- **Description**: (empty or as provided)
- **Location**: `-` (default)
- **Created on (UTC)**: December 3, 2026 at 09:27:05

## Verification Checklist

Before proceeding to create Glue connections and crawlers, verify:

- ✅ IAM role `AWSGlueServiceRoleDefault` created
- ✅ Role has 3 permission policies attached:
  - AWSGlueServiceRole
  - SecretsManagerReadWrite
  - AmazonS3FullAccess
- ✅ Glue Data Catalog database `raw` created
- ✅ Database visible in Catalog explorer
- ✅ VS Code Server terminal access working (if CLI method used)

## Troubleshooting

### Issue: Cannot find "Databases" in Glue console

**Cause:** New UI structure moved Databases under Catalog explorer

**Solution:** 
1. Navigate to **Data Catalog** → **Catalog explorer**
2. Expand **AWS Glue** → **Catalogs** → **AwsDataCatalog**
3. Click **Databases**

### Issue: "Create database" button not available

**Cause:** Some AWS regions or account configurations restrict console database creation

**Solution:** Use AWS CLI method via VS Code Server terminal (see Step 2, Option 2)

### Issue: AWS CLI command fails with "Access Denied"

**Possible Causes:**
1. IAM user lacks `glue:CreateDatabase` permission
2. Incorrect account ID specified

**Solution:**
```bash
# Verify your AWS identity
aws sts get-caller-identity

# Ensure your IAM user/role has glue:CreateDatabase permission
# Add the AWSGlueConsoleFullAccess policy if needed
```

### Issue: Role creation fails - "Role name must begin with AWSGlueServiceRole"

**Cause:** Naming convention requirement

**Solution:** Ensure role name starts with `AWSGlueServiceRole` (e.g., `AWSGlueServiceRoleDefault`, `AWSGlueServiceRole-Workshop`)

### Issue: Cannot attach SecretsManagerReadWrite policy

**Cause:** Policy name changed or not available in your region

**Solution:** Use `SecretsManagerReadWrite` or create custom policy:
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "secretsmanager:GetSecretValue",
                "secretsmanager:DescribeSecret"
            ],
            "Resource": "arn:aws:secretsmanager:*:*:secret:*"
        }
    ]
}
```

## Key Takeaways

### 1. IAM Roles Are the Foundation of AWS Security
Creating a service role for AWS Glue demonstrates the **principle of least privilege** and **separation of concerns**:
- **Service roles** allow AWS services to act on your behalf
- **Managed policies** provide pre-configured, AWS-maintained permissions
- **Naming conventions** matter for service role recognition

**Best Practice:** In production, use separate roles for different environments (dev, staging, prod) and restrict S3 access to specific buckets.

### 2. AWS Glue Data Catalog Is the Central Metadata Hub
The Data Catalog acts as a **single source of truth** for all data assets:
- Separates **storage** (S3) from **metadata** (Catalog)
- Enables **schema evolution** without rewriting data
- Provides **unified access** for Athena, Redshift Spectrum, EMR, and third-party tools

**Production Insight:** Treat the Data Catalog like a production database—version schemas, document changes, and enforce governance policies.

### 3. Console UI Evolution Requires Adaptability
AWS regularly updates console interfaces to improve user experience:
- **Old documentation becomes outdated** quickly
- **CLI/SDK methods are more stable** than console workflows
- **Infrastructure as Code (CloudFormation, Terraform)** provides reproducibility

**Career Skill:** As a data engineer, the ability to adapt to UI changes, find alternatives (CLI, API), and document workarounds is essential. This is exactly the type of real-world problem-solving that makes you valuable to teams and clients.

### 4. VS Code Server Replaces AWS Cloud9
AWS has shifted development environments:
- **AWS Cloud9** was the previous browser-based IDE
- **VS Code Server** (via CloudFront) is now the workshop standard
- Both provide integrated terminal access to AWS CLI

**Adaptation Strategy:** When instructions reference Cloud9, substitute VS Code Server URL from CloudFormation outputs. The terminal commands remain identical.

### 5. Secrets Manager Integration Is Security Best Practice
Storing RDS credentials in AWS Secrets Manager instead of hardcoding them:
- **Automatic rotation** prevents credential leaks
- **Audit trail** tracks who accessed secrets
- **Encryption at rest** protects sensitive data
- **IAM policies** control access granularly

**Production Requirement:** Never hardcode database passwords in Glue jobs or connection strings. Always use Secrets Manager or AWS Systems Manager Parameter Store.

### 6. Glue ETL Scales Where Federated Queries Cannot
Understanding when to use each approach:

**Federated Queries (Athena Connector):**
- Quick exploration of small datasets
- Prototyping and ad-hoc analysis
- Real-time data requirements

**Glue ETL + S3:**
- Production analytics workloads
- Repeated queries on the same data
- Large-scale data transformations
- Performance-critical dashboards

**Cost Example:** Querying 1TB of RDS data 100 times:
- Federated: ~$500 (100 × $5 per TB scanned)
- Glue ETL: ~$50 (one-time ETL) + $5 (100 Athena queries on compressed Parquet)

### 7. Data Lake Architecture Requires Planning
Before building ETL pipelines, establish:
- **Naming conventions** (bucket structure, database names)
- **Data lifecycle policies** (archive to Glacier after 90 days)
- **Partitioning strategy** (by date, region, department)
- **Security model** (encryption, access control)
- **Monitoring and alerting** (Glue job failures, data quality)

**Team Collaboration:** These decisions should involve Data Architects, Solutions Architects, and business stakeholders—not just data engineers implementing the pipeline.

### 8. As an AWS Community Builder Applicant
Documenting these UI changes and workarounds is exactly the type of content that:
- **Helps the community** navigate evolving AWS interfaces
- **Demonstrates expertise** in AWS data services
- **Shows problem-solving ability** beyond just following tutorials
- **Builds trust** with learners who face the same challenges

**Mission:** Create resources that bridge the gap between outdated documentation and current AWS reality, empowering career shifters and students to succeed in cloud data engineering.

## Next Steps

With IAM roles and the Data Catalog database in place, you're ready to:

1. **[03-01-create-connection](../03-01-create-connection/)** - Create AWS Glue connection to RDS PostgreSQL
2. **[03-02-create-glue-crawler](../03-02-create-glue-crawler/)** - Automatically discover RDS schema
3. **[03-03-create-ingest-job](../03-03-create-ingest-job/)** - Build ETL job to ingest data into S3
4. **[03-04-querying-with-amazon-athena](../03-04-querying-with-amazon-athena/)** - Query optimized data from S3

## Additional Resources

- [AWS Glue IAM Permissions](https://docs.aws.amazon.com/glue/latest/dg/security-iam.html)
- [AWS Glue Data Catalog](https://docs.aws.amazon.com/glue/latest/dg/populate-data-catalog.html)
- [AWS Secrets Manager Best Practices](https://docs.aws.amazon.com/secretsmanager/latest/userguide/best-practices.html)
- [AWS Glue Naming Conventions](https://docs.aws.amazon.com/glue/latest/dg/aws-glue-api-common.html)
- [IAM Roles for AWS Glue](https://docs.aws.amazon.com/glue/latest/dg/create-an-iam-role.html)

## Estimated Time

- **Step 1 (Create IAM Role)**: 10 minutes
- **Step 2 (Create Database)**: 5 minutes
- **Total**: ~15 minutes

---

**Note**: This setup creates IAM roles and Data Catalog resources that persist beyond CloudFormation stack deletion. Remember to delete them manually when finished to maintain account hygiene.
