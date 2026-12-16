# Query Using Amazon Athena Federated Query

> **📚 Based on AWS Workshop Studio**: [Analytics with Glue and Athena - Task 2](https://catalog.us-east-1.prod.workshops.aws/workshops/2a5fc82d-2b5f-4105-83c2-91a1b4d7abfe/en-US/3-intermediate/analytics-glue-athena/task2)
>
> This guide is adapted from the official AWS Workshop Studio content with additional troubleshooting, UI updates (2024-2026), and production best practices.

## Overview

Amazon Athena uses data source connectors backed by AWS Lambda to run federated queries. A data source connector acts as a translator between Athena and your target data source. This enables you to query data directly from Amazon RDS PostgreSQL without ETL processes, combining on-premises or RDS data with cloud services in a hybrid data engineering approach.

Prebuilt connectors are available for services like:
- Amazon CloudWatch Logs
- Amazon RDS (PostgreSQL, MySQL)
- Amazon DocumentDB
- Amazon DynamoDB
- JDBC-compliant relational databases

This section demonstrates deploying the PostgreSQL connector to bridge RDS with Athena for federated SQL queries.

## What is Federated Query?

**Federated querying** allows you to run SQL queries across multiple data sources without moving or transforming the data first. Amazon Athena uses Lambda-based connectors to:

1. **Translate queries** - Convert Athena SQL to data source-specific queries
2. **Fetch data** - Retrieve results from the external source
3. **Return results** - Present unified query results in Athena

**Benefits:**
- ✅ No ETL pipeline required for simple queries
- ✅ Query live data from RDS in real-time
- ✅ Combine data from multiple sources in a single query
- ✅ Reduce data duplication

**Trade-offs:**
- ⚠️ Performance depends on source database and network
- ⚠️ Not suitable for large-scale analytics (use S3 + Glue instead)
- ⚠️ Lambda execution time limits (15 minutes)

## Prerequisites

Before starting, ensure you have completed:
- ✅ [Prerequisites](../00-prerequisites/) - CloudFormation stack deployment
- ✅ [Prepare the Environment](../01-prepare-the-environment/) - Database setup and security configuration
- ✅ RDS PostgreSQL instance `rds-pg-labs` is running
- ✅ Security group has self-referencing All TCP rule
- ✅ S3 bucket `rdspg-<AccountId>` created

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                     Athena Federated Query                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────────┐ │
│  │   Amazon     │───▶│   Lambda     │───▶│   RDS PostgreSQL │ │
│  │   Athena     │    │  Connector   │    │   (pglab)        │ │
│  │  (SQL Query) │    │  (Translator)│    │   hr.employees   │ │
│  └──────────────┘    └──────────────┘    └──────────────────┘ │
│         │                    │                     │            │
│         ▼                    ▼                     ▼            │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────────┐ │
│  │  AWS Glue    │    │   AWS        │    │   VPC Security   │ │
│  │  Data        │    │   Secrets    │    │   Group          │ │
│  │  Catalog     │    │   Manager    │    │   (All TCP)      │ │
│  └──────────────┘    └──────────────┘    └──────────────────┘ │
│                                                                 │
│  Spill Bucket: s3://rdspg-<AccountId>/                        │
└─────────────────────────────────────────────────────────────────┘
```

## Important: AWS UI Changes

⚠️ **Critical Update for 2026**

The AWS Athena console UI has undergone significant changes that differ from older workshop instructions. Here's what changed:

### Old Workflow (Pre-2026)
1. Create data source in Athena
2. Click "Create Lambda function" button
3. Deploy SAM application directly from Athena console
4. Configure connection details after Lambda deployment

### New Workflow (Current)
1. Create data source in Athena
2. Configure **AWS Glue connection details** first (Host, Port, Database)
3. Manually navigate to **Serverless Application Repository**
4. Deploy `AthenaPostgreSQLConnector` separately
5. Link the deployed connector back to Athena data source

**Key Difference:** The new UI creates an AWS Glue connection (`athenafederatedcatalog_<datasourcename>`) before deploying the Lambda connector.

## Step 1: Deploy PostgreSQL Data Source Connector

### 1.1 Navigate to Athena Data Sources

1. Open the [Amazon Athena Console](https://console.aws.amazon.com/athena/)
2. In the left navigation, choose **Data sources and catalogs**
3. Click **Create data source**

![Choose Data Sources](02-01-choose-data-catalogs.png)

### 1.2 Select PostgreSQL Connector

1. In the **Choose a data source** section, search for `p` or scroll to find **PostgreSQL**
2. Select **PostgreSQL**
3. Click **Next**

![Choose PostgreSQL](02-02-choose-postgresql.png)

### 1.3 Enter Data Source Details

Configure the following:

- **Data source name**: `pglabcatalog2` (or your preferred name)
  - ⚠️ Note: If `pglabcatalog` doesn't save, use a different name like `pglabcatalog2`
- **Description** _(optional)_: `catalog to query pglab database via SQL`
- **Glue Data Catalog IAM role**: `rds-pg-labs-glue-catalog-role` (or create new)

![Enter Data Source Details](02-03-enter-data-source-details.png)

### 1.4 Configure AWS Glue Connection Details

The new Athena UI requires AWS Glue connection configuration before Lambda deployment.

**Connection name** (auto-generated): `athenafederatedcatalog_pglabcatalog2`

**Description** _(optional)_: `catalog to query pglab database via SQL`

![AWS Connections Details](02-04-aws-connections-details.png)

**Important:** Verify that the connection name appears without red error messages. This indicates Athena will create a Glue connection resource.

### 1.5 Deploy Lambda Connector via Serverless Application Repository

Since the new UI doesn't automatically prompt for Lambda deployment, you must manually navigate to the Serverless Application Repository.

#### Navigate to SAR

1. Open a new browser tab
2. Go to [AWS Serverless Application Repository](https://console.aws.amazon.com/serverlessrepo/)
3. Click **Available applications**
4. In the search bar, type: `AthenaPostgreSQLConnector`
5. Check **Show apps that create custom IAM roles or resource policies**

![Serverless Application Tool](02-05-serverless-application-tool.png)

#### Select the Official Connector

Choose **AthenaPostgreSQLConnector** (AWS verified author, highest deployments)

![Available Applications](02-05-serverless-application-tool.png)

### 1.6 Configure Lambda Application Parameters

Fill in the following parameters using values from [Step 1 of Prepare Environment](../01-prepare-the-environment/):

#### Required Parameters

**SecretNamePrefix**:
```
secretPostgresqlMasterUser-wP2m
```
_Use the secret name from `$DBSECRET` retrieved earlier_

**SpillBucket**:
```
rdspg-<YourAccountId>
```
_Example: `rdspg-693816295938`_

![Secret Name and Spill Bucket](02-06-secret-name-spillbucket.png)

**DefaultConnectionString**:
```
rds-pg-labs.csnumjvv5rpa.us-east-2.rds.amazonaws.com
```
_Use the RDS endpoint (without `postgres://jdbc:postgresql://` prefix or port)_

Format: `<RDS-endpoint>`

![Host Port Database](02-07-host-port-database.png)

**SecurityGroupIds**:
```
sg-0fa5dcb93c308cbd
```
_Use the security group ID from `$DBSG`_

**SubnetIds**:
```
subnet-02b3dfbaa42b59f49,subnet-0ccba32af3c0a4a24
```
_Use comma-separated subnet IDs from `$DBSUBNET`_

**VpcId** _(auto-populated from subnets)_

![Secret Network Settings](02-08-secret-network-settings.png)

#### Optional Parameters (Leave as Default)

- **LambdaFunctionName**: Auto-generated
- **LambdaMemory**: `3008` MB
- **LambdaTimeout**: `900` seconds
- **DisableSpillEncryption**: `false`
- **DefaultScale**: `0`

### 1.7 Acknowledge and Deploy

1. Scroll to the bottom
2. Check the box: **I acknowledge that this app creates custom IAM roles and resource policies**
3. Click **Deploy**

![Check the Details](02-09-check-the-details.png)

**Deployment time:** 2-3 minutes

Monitor the deployment in the **Lambda > Applications** console.

### 1.8 Complete Athena Data Source Configuration

Return to the Athena data source creation tab.

#### Configure Host and Database Details

**Host**: 
```
rds-pg-labs.csnumjvv5rpa.us-east-2.rds.amazonaws.com
```

**Port**:
```
5432
```

**Database**:
```
pglab
```

**Catalog casing filter**: _Choose a casing filter_ (optional)

**JDBC parameters**: Leave blank or use `<key1>=<value1>&<key2>=<value2>` format

**Scale**: `0`

#### Configure AWS Secret

**AWS Secret**: Select your secret from dropdown
```
secretPostgresqlMasterUser-wP2m
```

**Spill location in Amazon S3**:
```
s3://rdspg-<AccountId>/
```

**Encryption for query results in S3**: 
- Select: **Use a randomly generated key - recommended**

#### Configure Network Settings

**Virtual Private Cloud (VPC)**:
```
vpc-00a9557a0adb8d
```

**Subnets**:
```
subnet-02b3
```
_Select one or more subnets from your VPC_

**Security groups**:
```
sg-0fa5dcb93c308cbd
```
_The same security group with All TCP self-referencing rule_

### 1.9 Review and Create

1. Review all configuration details
2. Check: **I acknowledge that Athena will create a resource on my behalf and then redirect me to AWS Glue for access control management**
3. Click **Create data source**

![Data Source and Glue Connection Summary](02-09-check-the-details.png)

## Step 2: Review the Connection

### 2.1 Verify Data Source Creation

After creation, you should see your new data source in the **Data sources and catalogs** page:

**AWS Glue Data Catalogs:**
- `AwsDataCatalog` (default)
- `pglabcatalog2` (newly created)

![Data Sources pglabcatalog2](02-10-data-sources-pglabcatalog2.png)

### 2.2 View Data Source Details

Click on `pglabcatalog2` to view details:

- **Data source name**: `pglabcatalog2`
- **Glue Data Catalog IAM role**: `rds-pg-labs-glue-catalog-role`
- **Connection name**: `athenafederatedcatalog_pglabcatalog2`
- **Description**: `catalog to query pglab database via SQL`
- **Spill location**: `s3://rdspg-693816295938/`
- **Encryption**: `Use a randomly generated key - recommended`
- **VPC**: `vpc-00a9557a0adb8d`
- **Subnets**: `subnet-02b3`
- **Security groups**: `sg-0fa5dcb93c308cbd`

![pglabcatalog2 Details](02-11-pglabcatalog2-details.png)

### 2.3 Verify Associated Database

The data source should automatically discover the `rds-pg-labs` database with the `hr` schema.

![Associate Database](02-12-associate-database.png)

## Step 3: Query the Data

### 3.1 Open Query Editor

1. In the Amazon Athena console, click **Query editor** in the left navigation
2. The query editor should load with the default view

![Query Editor](02-13-query-editor.png)

### 3.2 Select the Federated Catalog

1. From the **Data source** dropdown, select `pglabcatalog2`
2. From the **Database** dropdown, select `rds-pg-labs`
3. You should see the `hr` schema and its tables populated in the left panel:
   - `hr.countries`
   - `hr.departments`
   - `hr.employees`
   - `hr.job_history`
   - `hr.jobs`
   - `hr.locations`
   - `hr.regions`

![Choose pglabcatalog HR Database](02-14-choose-pglabcatalog-hr-database.png)

### 3.3 Execute a Sample Query

Run a simple count query to verify the connection:

```sql
SELECT COUNT(*) FROM "hr"."employees" LIMIT 10;
```

**Expected result:**
```
_col0
10000
```

This confirms that:
- ✅ The Athena connector successfully connected to RDS
- ✅ The Lambda function translated the query
- ✅ The security group rules allow communication
- ✅ The 10,000 employee records loaded in Step 1 are accessible

![Query HR Employees Result](02-15-query-hr-employees-result.png)

### 3.4 Additional Sample Queries

#### Query Employees with Filtering

```sql
SELECT 
    employee_id,
    first_name,
    last_name,
    email,
    hire_date,
    salary
FROM "hr"."employees"
WHERE salary > 10000
ORDER BY salary DESC
LIMIT 20;
```

**Query Performance:**
- Time in queue: 67 ms
- Run time: 13.749 sec
- Data scanned: 1.07 KB
- Results: 15 rows

![Query Employees with Filtering Result](02-16-query-employees-filtering.png)

#### Join Employees with Departments

```sql
SELECT 
    e.employee_id,
    e.first_name,
    e.last_name,
    d.department_name,
    l.city,
    c.country_name
FROM "hr"."employees" e
JOIN "hr"."departments" d ON e.department_id = d.department_id
JOIN "hr"."locations" l ON d.location_id = l.location_id
JOIN "hr"."countries" c ON l.country_id = c.country_id
LIMIT 50;
```

**Query Performance:**
- Time in queue: 98 ms
- Run time: 26.944 sec
- Data scanned: 7.91 KB
- Results: 50 rows

This query demonstrates federated joins across multiple tables (employees, departments, locations, countries), showing how Athena can handle complex multi-table queries against RDS.

![Join Employees with Departments Result](02-17-query-join-employees-departments.png)

#### Aggregate Query by Department

```sql
SELECT 
    d.department_name,
    COUNT(*) as employee_count,
    AVG(e.salary) as avg_salary,
    MIN(e.salary) as min_salary,
    MAX(e.salary) as max_salary
FROM "hr"."employees" e
JOIN "hr"."departments" d ON e.department_id = d.department_id
GROUP BY d.department_name
ORDER BY employee_count DESC;
```

**Query Performance:**
- Time in queue: 58 ms
- Run time: 11.872 sec
- Data scanned: 4.16 KB
- Results: 11 departments

This aggregate query shows salary statistics by department, demonstrating Athena's ability to perform GROUP BY operations and aggregate functions (COUNT, AVG, MIN, MAX) on federated data sources.

**Key Insights from Results:**
- **Shipping department** has the most employees (45) with an average salary of $3,475.56
- **Sales department** has 34 employees with the highest average salary of $8,955.88
- **Executive department** has only 3 employees but the highest individual salary of $24,000.00

![Aggregate Query by Department Result](02-18-query-aggregate-by-department.png)

## Performance Considerations

### When to Use Federated Queries

**✅ Good Use Cases:**
- Ad-hoc queries on operational databases
- Small to medium result sets (< 100MB)
- Real-time data requirements
- Exploratory data analysis
- Joining cloud and on-premises data

**❌ Not Recommended For:**
- Large-scale analytics (> 1GB result sets)
- Frequent repeated queries
- Production dashboards with high concurrency
- Complex aggregations over millions of rows

**Better Alternative:** For large-scale analytics, use [AWS Glue to ETL data to S3](../03-query-using-glue-athena-s3/) and query from there.

### Cost Optimization

**Federated Query Costs:**
1. **Athena**: $5 per TB scanned
2. **Lambda**: $0.20 per 1M requests + compute time
3. **Data Transfer**: RDS to Lambda (within same VPC: free)
4. **S3 Spill Bucket**: Storage costs (minimal)

**Cost Optimization Tips:**
- Use `LIMIT` clauses to reduce data scanned
- Filter early in the query (push down predicates)
- Monitor Lambda execution time and memory
- Clean up spill bucket regularly
- Consider caching results for repeated queries

## Troubleshooting

### Issue: Data source name `pglabcatalog` doesn't save

**Cause:** Name collision or character validation issue

**Solution:** Use a different name like `pglabcatalog2` or add a timestamp suffix

### Issue: Lambda function not deploying

**Cause:** Missing IAM permissions for SAM deployment

**Solution:** Ensure your IAM user/role has:
- `lambda:CreateFunction`
- `iam:CreateRole`
- `iam:AttachRolePolicy`
- `cloudformation:CreateStack`

### Issue: Query fails with "Connection timeout"

**Possible Causes:**
1. Security group missing self-referencing All TCP rule
2. Lambda not in the same VPC as RDS
3. Incorrect subnet configuration

**Solution:**
```bash
# Verify security group rules
aws ec2 describe-security-groups --group-ids <sg-id>

# Check Lambda VPC configuration
aws lambda get-function-configuration --function-name <lambda-name>
```

### Issue: "Access Denied" error when querying

**Cause:** IAM role lacks Secrets Manager permissions

**Solution:** Add the following policy to the Glue catalog IAM role:
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "secretsmanager:GetSecretValue"
            ],
            "Resource": "arn:aws:secretsmanager:*:*:secret:*"
        }
    ]
}
```

### Issue: "Spill bucket access denied"

**Cause:** Lambda execution role lacks S3 permissions

**Solution:** Verify the Lambda role has `s3:PutObject` and `s3:GetObject` permissions on `s3://rdspg-<AccountId>/*`

### Issue: Query returns no results but database has data

**Cause:** Schema casing mismatch (PostgreSQL is case-sensitive)

**Solution:** Use double quotes around identifiers:
```sql
-- ❌ Wrong
SELECT * FROM hr.employees

-- ✅ Correct
SELECT * FROM "hr"."employees"
```

## Key Takeaways

### 1. Access and Power Come with Responsibility
As a cloud data engineer on AWS, I can work across powerful data services, manage permissions for dedicated data teams, or even delete data and resources. One wrong click or overly broad permission can disrupt pipelines or expose data, so having capability is never the same as having unchecked authority.

### 2. Learning is Worth the Investment, Especially When Shared
I put in personal time and some of my own money to test things out and understand why they break. That investment pays off even more when I pass the lessons on to career shifters and students finding their footing in data engineering.

### 3. Security and Business Context Drive Permissions
AWS Lake Formation, IAM, and Secrets Manager hold the keys to real systems and credentials. Only authorized people should grant or approve access, guided by:
- **Least privilege principle**
- **Security requirements**
- **Actual business needs**
- **Compliance and regulatory mandates**

### 4. Sensitive Data Requires Strict Governance and Compliance
Payroll, financial records, and health data for both customers and employees carry high stakes. Mishandling them can:
- Hurt the business financially
- Break laws or privacy regulations (GDPR, HIPAA, CCPA)
- Erode customer trust
- Result in legal penalties

**Data governance and compliance are everyday engineering habits, not just checkboxes.**

### 5. Adapting When the Platform Changes
The workshop instructions no longer matched the new settings in AWS Lake Formation and Amazon Athena. It is our responsibility as data engineers to:
- **Research and find alternatives**
- **Document the new workflows**
- **Share knowledge with the community**
- **Adapt to hybrid architectures** when connecting on-premises systems to the cloud

### 6. Hybrid is Effective, But It's a Business Decision
A hybrid setup works well because if the cloud goes down, there is still an on-premises backup. However, it is best suited for businesses that can afford the added cost and complexity of that architecture.

**Important Considerations:**
- Major cloud providers like AWS offer **multi-AZ** and **multi-region** options for resilience
- Hybrid is chosen for **cost, compliance, latency**, or **data sovereignty** reasons
- Not just as a fallback for cloud outages
- Architecture decisions rest with **Data Architects** or **Solutions Architects**
- Cloud Data Engineers implement the design according to specifications

### 7. As a Community Builder Applicant (Data Category)
As an applicant for AWS Community Builder under Data, I see it as my responsibility to let everyone know how passionate I am about:
- **Data quality and integrity**
- **Compliance and governance**
- **Security best practices**
- **Responsible data management**

**Mission:** Help the community build data platforms that are not only scalable and powerful, but also **trustworthy, secure, and responsibly managed**.

## Comparison: Federated Query vs. Glue ETL

| Aspect | Federated Query (This Section) | Glue ETL + S3 (Next Section) |
|--------|-------------------------------|------------------------------|
| **Data Location** | Remains in RDS | Copied to S3 |
| **Query Performance** | Slower (network + DB load) | Faster (optimized formats) |
| **Data Freshness** | Real-time | Scheduled/batch |
| **Cost** | Lambda + Athena scan | Glue ETL + S3 storage + Athena scan |
| **Best For** | Ad-hoc queries, small datasets | Production analytics, large datasets |
| **Setup Complexity** | Lower (connector deployment) | Higher (ETL pipeline) |

**Recommendation:** Use federated queries for initial exploration, then migrate to Glue ETL for production workloads.

## Next Steps

Now that you can query RDS directly from Athena, proceed to:

**[03-query-using-glue-athena-s3](../03-query-using-glue-athena-s3/)** - Build a production-grade ETL pipeline that:
1. Creates AWS Glue connections
2. Crawls RDS to populate the Glue Data Catalog
3. Creates Glue ETL jobs to ingest data into S3
4. Queries optimized data formats in S3 via Athena

## Additional Resources

- [Amazon Athena Federated Query Documentation](https://docs.aws.amazon.com/athena/latest/ug/connect-to-a-data-source.html)
- [Athena PostgreSQL Connector - GitHub](https://github.com/awslabs/aws-athena-query-federation/tree/master/athena-postgresql)
- [AWS Lambda VPC Configuration](https://docs.aws.amazon.com/lambda/latest/dg/configuration-vpc.html)
- [AWS Secrets Manager Best Practices](https://docs.aws.amazon.com/secretsmanager/latest/userguide/best-practices.html)
- [Amazon Athena Performance Tuning](https://docs.aws.amazon.com/athena/latest/ug/performance-tuning.html)

## Estimated Time

- **Step 1 (Deploy Connector)**: 15-20 minutes
- **Step 2 (Review Connection)**: 5 minutes
- **Step 3 (Query Data)**: 10 minutes
- **Total**: ~30-35 minutes

---

**Note**: This guide reflects the AWS console interface as of December 2026. AWS regularly updates UI and workflows, so always refer to official AWS documentation for the latest procedures.
