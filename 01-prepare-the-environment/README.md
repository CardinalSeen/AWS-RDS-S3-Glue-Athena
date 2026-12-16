# Prepare the Environment

> **📚 Based on AWS Workshop Studio**: [Analytics with Glue and Athena - Task 1](https://catalog.us-east-1.prod.workshops.aws/workshops/2a5fc82d-2b5f-4105-83c2-91a1b4d7abfe/en-US/3-intermediate/analytics-glue-athena/task1)
>
> This guide is adapted from the official AWS Workshop Studio content with additional troubleshooting, UI updates (2024-2026), and production best practices.

## Overview

Once the foundational CloudFormation environment is provisioned, preparing the workspace for hybrid analytics requires seeding the relational database, enabling secure network connectivity, and establishing storage for both data lake outputs and query results.

In this phase, you will:
1. **Load the sample HR schema and dataset** into Amazon RDS PostgreSQL
2. **Configure VPC security groups** for AWS Glue JDBC connectivity
3. **Create an Amazon S3 bucket** for Athena query results and data storage

## Prerequisites

Before starting, ensure you have:
- ✅ Completed the [Prerequisites](../00-prerequisites/) section
- ✅ CloudFormation stack `rds-pg-labs` in `CREATE_COMPLETE` status
- ✅ Access to VSCode Server URL from CloudFormation outputs
- ✅ AWS Console access with appropriate permissions

## Environment Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    AWS Environment                           │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐ │
│  │  VSCode      │───▶│  RDS         │───▶│  S3 Bucket   │ │
│  │  Server      │    │  PostgreSQL  │    │  rdspg-*     │ │
│  │  (Terminal)  │    │  (pglab)     │    │              │ │
│  └──────────────┘    └──────────────┘    └──────────────┘ │
│         │                    │                              │
│         └────────────────────┴──────────────────────────────│
│                      VPC Security Group                     │
│                   (All TCP Self-Referencing)                │
└─────────────────────────────────────────────────────────────┘
```

## Step 1: Load Sample Data to RDS PostgreSQL

### Important Environment Note

⚠️ **AWS Cloud9 vs VS Code Server**

The original lab instructions reference AWS Cloud9, but the current environment uses **VS Code Server** instead. Access your terminal through the `VSCodeSvrURL` from the CloudFormation stack outputs.

### Download Required Scripts

The original workshop instruction contains a flag typo (`-o` writes logs instead of saving the file). Use the **corrected command** below:

**❌ Original (Incorrect):**
```bash
wget https://ws-assets-prod-iad-r-iad-ed304a55c2ca1aee.s3.us-east-1.amazonaws.com/2a5fc82d-2b5f-4105-83c2-91a1b4d7abfe/rdspg-scripts.zip -o rdspg-scripts.zip
```

**✅ Corrected Command:**
```bash
cd ~
wget -O rdspg-scripts.zip "https://ws-assets-prod-iad-r-iad-ed304a55c2ca1aee.s3.us-east-1.amazonaws.com/2a5fc82d-2b5f-4105-83c2-91a1b4d7abfe/rdspg-scripts.zip"
unzip -o rdspg-scripts.zip
```

**Key Change:**
- `-o` (lowercase) → writes log output
- `-O` (uppercase) → saves the downloaded file

![Download Scripts](01-01-required-scripts.png)

### Verify PostgreSQL Connection

Test the connection to your RDS PostgreSQL instance:

```bash
psql pglab
```

Expected output:
```
psql (15.20, server 15.18)
SSL connection (protocol: TLSv1.2, cipher: ECDHE-RSA-SHA384, compression: off)
Type "help" for help.

pglab=>
```

![Check PSQL Connection](01-02-check-psql-lab.png)

### Create HR Schema

Exit the PostgreSQL prompt and navigate to the scripts directory:

```bash
\q
cd /home/ec2-user/rdspg-scripts/rdspg-scripts/scripts
psql pglab -f postgres-hr.sql
```

**Note:** If you receive warnings about extra arguments being ignored when using `\q`, simply run the commands separately:

```bash
# Exit PostgreSQL first
\q

# Then run the schema creation outside the psql prompt
cd /home/ec2-user/rdspg-scripts/rdspg-scripts/scripts
psql pglab -f postgres-hr.sql
```

This creates the HR schema with the following tables:
- `hr.regions`
- `hr.countries`
- `hr.locations`
- `hr.departments`
- `hr.jobs`
- `hr.employees`
- `hr.job_history`

![Create HR Schema](01-03-create-sample-hr-schema.png)

### Load Sample Data

Connect to the database and load the sample data:

```bash
psql pglab
```

Then execute the following commands inside the `psql` prompt:

```sql
set search_path='hr';
set session_replication_role to replica;
\i hr-load.sql
\i hrobject.sql
Select hr.add_employee_data(10000);
Select count(*) from hr.employees;
\q
```

This will:
1. Set the search path to the `hr` schema
2. Load reference data (regions, countries, locations, departments, jobs)
3. Generate 10,000 sample employee records
4. Verify the employee count

![Load HR Data](01-04-load-schema-hr-data.png)

### Set Required Environment Parameters

Retrieve and store important environment parameters for later use:

```bash
psql pglab
```

Then run:

```sql
DBSG=`aws rds describe-db-instances \
  --db-instance-identifier rds-pg-labs \
  --region $AWSREGION \
  --query 'DBInstances[*].VpcSecurityGroups[*].VpcSecurityGroupId' \
  --output text`

DBSUBNET=`aws rds describe-db-instances \
  --db-instance-identifier rds-pg-labs \
  --region $AWSREGION \
  --query 'DBInstances[*].DBSubnetGroup.Subnets[*].SubnetIdentifier' \
  --output text`

DBSECRET=`aws secretsmanager list-secrets \
  --query 'SecretList[*].Name' \
  --output text`

echo DBENDP: $DBENDP
echo DBUSER: $DBUSER
echo DBPASS: $DBPASS
echo DBSG: $DBSG
echo DBSUBNET: $DBSUBNET
echo DBSECRET: $DBSECRET
```

**Note:** Store these values as you'll need them in later steps.

![Setting Parameters](01-05-setting-required-parameters.png)

## Step 2: Configure VPC to Connect to JDBC Data Stores

AWS Glue requires specific network permissions to connect to RDS via JDBC. You need to add a **self-referencing security group rule** that allows all TCP traffic.

### Navigate to RDS Database

1. Open the [Amazon RDS Console](https://console.aws.amazon.com/rds/)
2. In the left navigation, choose **Databases**
3. Select your RDS instance: `rds-pg-labs`

![Choose RDS Instance](01-06-choose-rds-pg-labs.png)

### Access Security Group Settings

**⚠️ UI Change Alert**

The AWS RDS console interface has changed. Instead of the old workflow, follow these steps:

1. Scroll down to the **Security group rules** section
2. Click on the **EC2 Security Group - Inbound** link

![Choose EC2 Security Group Inbound](01-07-choose-ec2-security-group-inbound.png)

This will redirect you to the EC2 Security Groups console.

### View Current Inbound Rules

You should see existing rules similar to:

| Type | Protocol | Port Range | Source |
|------|----------|------------|--------|
| EC2 Security Group - Inbound | TCP | 5432 | sg-* |
| PostgreSQL | TCP | 5432 | 10.0.0.0/24 |
| PostgreSQL | TCP | 5432 | 10.0.1.0/24 |
| PostgreSQL | TCP | 5432 | 10.0.1.0/24 |

![View Inbound Rules](01-08-choose-the-inbound-rules.png)

### Add Self-Referencing Rule

1. Click **Edit inbound rules**
2. Click **Add rule**
3. Configure the new rule:
   - **Type**: `All TCP`
   - **Protocol**: `TCP`
   - **Port Range**: `0 - 65535`
   - **Source**: Select **Custom**, then choose the **same security group** (it will show as `sg-*`)
4. Click **Save rules**

![Edit Inbound Rules](01-09-edit-inbound-rules.png)

**Why This Is Needed:**
- AWS Glue creates network interfaces in your VPC
- These interfaces need to communicate with RDS over JDBC (port 5432)
- A self-referencing rule allows all resources within the same security group to communicate
- This is essential for AWS Glue crawlers and ETL jobs

## Step 3: Create S3 Bucket for Athena and Data Storage

### Create the Bucket

1. Open the [Amazon S3 Console](https://console.aws.amazon.com/s3/)
2. Click **Create bucket**
3. Configure the bucket:
   - **Bucket name**: `rdspg-<YourAccountId>` (e.g., `rdspg-123456789012`)
   - **Region**: Same as your RDS instance (e.g., `us-east-2`)
   - **Block Public Access**: Keep all settings enabled (recommended)
   - **Versioning**: Disabled (default)
   - **Encryption**: Server-side encryption with Amazon S3 managed keys (SSE-S3)
4. Click **Create bucket**

![Create S3 Bucket](01-10-create-s3-bucket.png)

### Bucket Purpose

This S3 bucket will be used for:
- **Athena query results** - Query output location
- **Glue ETL job outputs** - Transformed data storage
- **Data lake storage** - Ingested datasets from RDS

### Verify Bucket Creation

After creation, verify your bucket appears in the S3 console with the naming convention: `rdspg-<AccountId>`

## Environment Validation Checklist

Before proceeding to the next section, verify:

- ✅ HR schema created with 7 tables
- ✅ 10,000+ employee records loaded
- ✅ Security group has self-referencing All TCP rule
- ✅ S3 bucket created with naming convention `rdspg-<AccountId>`
- ✅ Environment parameters (DBSG, DBSUBNET, DBSECRET) captured

## Troubleshooting

### Issue: `wget` downloads 0 bytes or creates log file

**Cause:** Using lowercase `-o` flag instead of uppercase `-O`

**Solution:**
```bash
# Use uppercase -O
wget -O rdspg-scripts.zip "https://..."
```

### Issue: `\q` shows "extra argument ignored" error

**Cause:** Attempting to run shell commands inside `psql` prompt

**Solution:** Exit PostgreSQL first with `\q`, then run shell commands

### Issue: Cannot connect to `pglab` database

**Possible causes:**
1. RDS instance not fully initialized
2. Security group blocking connection
3. Invalid credentials

**Solution:**
```bash
# Check RDS status
aws rds describe-db-instances --db-instance-identifier rds-pg-labs

# Verify credentials from Secrets Manager
aws secretsmanager get-secret-value --secret-id <secret-name>
```

### Issue: Security group rule not saving

**Cause:** No permission to modify EC2 security groups

**Solution:** Ensure your IAM user/role has `ec2:AuthorizeSecurityGroupIngress` permission

### Issue: S3 bucket name already exists

**Cause:** Bucket names are globally unique

**Solution:** Use your actual AWS Account ID in the bucket name: `rdspg-123456789012`

## Key Takeaways

### 1. AWS Console UI Evolution
AWS applications, specifically the RDS database console, EC2 security settings, and the terminal environment in VSCodeSvr, have changed their layout and setup. The current lab workbooks need to be updated to reflect these changes.

**Specific Changes Noted:**
- **AWS Cloud9 → VS Code Server**: Access terminal via CloudFormation VSCodeSvrURL
- **RDS Security Group Navigation**: Now accessed via "EC2 Security Group - Inbound" link
- **wget Flag Correction**: `-o` (log) → `-O` (output file)

### 2. Adapting to Live Cloud Environments
As an AWS Community Builders applicant in the Data category, catching these interface and workflow shifts early is essential for:
- Creating accurate workshop materials
- Teaching career shifters and students
- Building problem-solving habits instead of relying on outdated documentation
- Developing resilience when official documentation lags behind UI changes

### 3. Security Group Self-Referencing Pattern
Understanding why AWS Glue requires self-referencing security group rules is fundamental:
- **Network Isolation**: Glue creates ENIs (Elastic Network Interfaces) in your VPC
- **JDBC Connectivity**: Requires TCP communication on port 5432 (PostgreSQL)
- **Least Privilege**: Self-referencing limits access to resources within the same security group

### 4. Data Lake Foundation
This setup establishes the foundation for a modern data lake architecture:
- **Source (RDS)**: Operational transactional database
- **Storage (S3)**: Scalable, cost-effective data lake storage
- **Catalog (Glue)**: Metadata management (next section)
- **Query (Athena)**: Serverless SQL analytics

## Next Steps

Your environment is now ready for data ingestion and analytics:

1. **[02-query-using-amazon-athena-federated-query](../02-query-using-amazon-athena-federated-query/)** - Query RDS directly from Athena
2. **[03-query-using-glue-athena-s3](../03-query-using-glue-athena-s3/)** - Build ETL pipelines to ingest data into S3

## Additional Resources

- [AWS Glue JDBC Connection Requirements](https://docs.aws.amazon.com/glue/latest/dg/setup-vpc-for-glue-access.html)
- [Amazon RDS Security Groups](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Overview.RDSSecurityGroups.html)
- [Amazon S3 Bucket Naming Rules](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucketnamingrules.html)
- [Amazon Athena Query Results Location](https://docs.aws.amazon.com/athena/latest/ug/querying.html)

## Estimated Time

- **Step 1 (Load Data)**: 10-15 minutes
- **Step 2 (Security Group)**: 5 minutes
- **Step 3 (S3 Bucket)**: 5 minutes
- **Total**: ~20-25 minutes

---

**Note**: Screenshots in this guide reflect the current AWS console interface as of November 2026. If you notice differences, refer to the troubleshooting section or consult AWS documentation.
