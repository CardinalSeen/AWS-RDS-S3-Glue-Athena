# Create AWS Glue Connection to RDS PostgreSQL

> **📚 Based on AWS Workshop Studio**: [Analytics with Glue and Athena - Task 3: Subtask 1](https://catalog.us-east-1.prod.workshops.aws/workshops/2a5fc82d-2b5f-4105-83c2-91a1b4d7abfe/en-US/3-intermediate/analytics-glue-athena/task3/subtask1)
>
> This guide is adapted from the official AWS Workshop Studio content with additional troubleshooting, UI updates (2024-2026), and production best practices.

## Overview

An AWS Glue connection establishes a secure, reusable link between AWS Glue (crawlers, ETL jobs) and your data source—in this case, the Amazon RDS PostgreSQL database (`rds-pg-labs`). By creating this connection, you enable Glue to:

1. **Discover schema automatically** via Glue Crawlers
2. **Read source data** in ETL jobs without hardcoding credentials
3. **Leverage VPC networking** for secure, private database access
4. **Store connection metadata** centrally in the Glue Data Catalog

This connection bridges the gap between your relational database and the data lake, allowing Glue to extract data from RDS and transform it into optimized formats (Parquet, ORC) stored in Amazon S3.

## Why Create a Glue Connection?

### Without Glue Connection:
- ❌ Manual credential management in every ETL job
- ❌ No automatic schema discovery
- ❌ Hardcoded database endpoints and passwords
- ❌ Security risks from exposed credentials
- ❌ Difficult to rotate credentials

### With Glue Connection:
- ✅ Credentials stored securely in AWS Secrets Manager
- ✅ Automatic schema discovery via Crawlers
- ✅ Reusable across multiple Glue jobs and crawlers
- ✅ VPC-aware networking with security group isolation
- ✅ IAM role-based access control
- ✅ Connection testing before use

## Connection Architecture

```
┌────────────────────────────────────────────────────────────────────┐
│                   AWS Glue Connection Architecture                 │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│   ┌─────────────────┐          ┌──────────────────────┐          │
│   │   AWS Glue      │          │   AWS Secrets        │          │
│   │   Connection    │─────────▶│   Manager            │          │
│   │   (rdspg-hr)    │  Fetch   │   (Credentials)      │          │
│   └─────────────────┘  Creds   └──────────────────────┘          │
│            │                                                       │
│            │ JDBC Connection                                      │
│            │ (via VPC Private Subnet)                             │
│            ▼                                                       │
│   ┌─────────────────────────────────────────────────┐            │
│   │         VPC (vpc-00a9557a0adb8d)                │            │
│   │  ┌────────────────────────────────────────┐    │            │
│   │  │  Subnet: subnet-02b3dfbaa42b59f49      │    │            │
│   │  │  Security Group: sg-0fa5dcb93c308cbd   │    │            │
│   │  │  (All TCP Self-Referencing)            │    │            │
│   │  │                                         │    │            │
│   │  │    ┌─────────────────────────────┐     │    │            │
│   │  │    │  RDS PostgreSQL             │     │    │            │
│   │  │    │  Instance: rds-pg-labs      │     │    │            │
│   │  │    │  Database: pglab            │     │    │            │
│   │  │    │  Port: 5432                 │     │    │            │
│   │  │    └─────────────────────────────┘     │    │            │
│   │  └────────────────────────────────────────┘    │            │
│   └─────────────────────────────────────────────────┘            │
│                                                                    │
│   IAM Role: AWSGlueServiceRoleDefault                             │
│   • AWSGlueServiceRole (Glue operations)                          │
│   • SecretsManagerReadWrite (Read credentials)                    │
│   • AmazonS3FullAccess (S3 access for ETL output)                │
└────────────────────────────────────────────────────────────────────┘
```

## Prerequisites

Before creating a Glue connection, ensure you have:

- ✅ [Requirements completed](../03-00-requirements/) - IAM role and Glue database created
- ✅ [Environment prepared](../../01-prepare-the-environment/) - RDS PostgreSQL running with HR data
- ✅ Security group has **self-referencing All TCP rule** (`sg-0fa5dcb93c308cbd`)
- ✅ RDS endpoint known (e.g., `rds-pg-labs.csnumjvv5rpa.us-east-2.rds.amazonaws.com`)
- ✅ AWS Secrets Manager secret created for RDS credentials
- ✅ VPC and subnet IDs available from CloudFormation outputs

## Important: AWS Glue UI Changes

⚠️ **Critical UI Update - December 2026**

The AWS Glue console has undergone significant changes in how data source connectors are presented:

### Old UI (Workshop Instructions):
- **Connection type dropdown** with generic "Amazon RDS" option
- Located under: AWS Glue Studio → Connectors → Create connection
- Single interface for all RDS engines

### New UI (Current):
- **Engine-based connector selection** via "Choose data source" wizard
- Grouped by specific database engines (PostgreSQL, MySQL, Aurora, etc.)
- No generic "Amazon RDS" card—must select the specific engine
- Located under: Data Catalog → Connections → Create connection

**Key Difference:** You must select **PostgreSQL** directly instead of choosing "Amazon RDS" and then selecting an engine.

## Step 1: Create Connection

### 1.1 Navigate to AWS Glue Connections

1. Open the [AWS Glue Console](https://console.aws.amazon.com/glue/)
2. In the left navigation pane, expand **Data Catalog**
3. Click **Connections**

![AWS Glue Site - Connections](03-01-01-aws-glue-site.png)

### 1.2 Initiate Connection Creation

Click **Create connection** (or **Add connection** in some UI versions)

![Choose Connector](03-01-02-choose-connector.png)

### 1.3 Choose Data Source (PostgreSQL)

**Step 1: Choose data source**

The new UI presents connectors grouped by database engine. 

1. In the search bar, type: `PostgreSQL`
2. Select the **PostgreSQL** connector card
3. Click **Next**

![Choose PostgreSQL](03-01-03-choose-postgresql.png)

**Important Note:** Unlike the old UI where you selected "Amazon RDS" first, the new interface requires choosing the specific database engine (PostgreSQL) directly.

### 1.4 Configure Connection Details

**Step 2: Configure connection**

Fill in the connection configuration:

#### Connection Details

**Database instances**: `rds-pg-labs`
- Select your RDS PostgreSQL instance from the dropdown
- This auto-populates the endpoint and port

**Database name**: `pglab`
- The specific database within the RDS instance
- Must match the database created in [Prepare Environment](../../01-prepare-the-environment/)

#### Credential Type

Select: **Username and password**

**Username**: `postgres`
- Default PostgreSQL master username
- Always `postgres` for RDS PostgreSQL unless changed during provisioning

**Password**: `••••••••••`
- Enter the master password from AWS Secrets Manager
- Retrieved from the secret created by CloudFormation stack

**Enforce SSL**: ☐ _(optional, leave unchecked for lab)_
- In production, enable SSL for encrypted connections

![Configure Connection](03-01-04-configure-connection.png)

**Data Governance Best Practice:** 
Using AWS Secrets Manager for the postgres master password—rather than hardcoding credentials—enforces strong data governance and compliance standards even in lab environments. Never hardcode passwords in connection strings or ETL jobs.

### 1.5 Configure IAM Role and Network Options

Scroll down to continue configuring connection properties:

#### IAM Role

**IAM role**: `rds-pg-labs-glue-catalog-role` (or your created role)
- This is the role created in [Requirements section](../03-00-requirements/)
- Must have permissions for Glue, Secrets Manager, and S3

If the role doesn't appear in the dropdown, click **Create new role** or use `AWSGlueServiceRoleDefault`.

#### Network Options

**Critical Configuration:** These network settings **must match** your RDS instance configuration to prevent network isolation or connection failures.

**VPC**: `vpc-00a9557a0adb8d`
- Select the same VPC as your RDS instance (`rds-pg-labs`)
- Found in CloudFormation outputs or RDS console

**Subnet**: 
- Select: `subnet-02b3dfbaa42b59f49` (and/or `subnet-0ccba32af3c0a4a24`)
- Choose the **private subnets** where your RDS instance resides
- Multiple subnets provide high availability for Glue ENIs

**Security Groups**:
- Select: `sg-0fa5dcb93c308cbd` (`rds-pg-labs-pgsql-internal`)
- This is the security group with the **self-referencing All TCP rule**
- Configured in [Prepare Environment - Step 2](../../01-prepare-the-environment/#step-2-configure-vpc-to-connect-to-jdbc-data-stores)

![IAM Role and Network Options](03-01-05-iam-role-network-options.png)

**Network & IAM Alignment:** 
Matching the Glue connection's VPC, Subnet, Security Groups, and IAM role with the `rds-pg-labs` RDS instance configuration is critical to prevent network isolation or STS role-assumption failures.

### 1.6 Set Connection Properties (Optional)

**Step 3: Set properties**

Add optional metadata:

**Connection name**: `rdspg-hr`
- A descriptive name for this connection
- Use naming conventions: `<source>-<database>` (e.g., `rdspg-hr`, `aurora-sales`)

**Description**: _(optional)_
- Example: `Connection to RDS PostgreSQL pglab database for HR schema`

You can skip this step or add tags for resource tracking.

### 1.7 Review and Create

**Step 4: Review and create**

Review all configuration details:

#### Step 1: Choose data source
- **Data source**: PostgreSQL

#### Step 2: Configure connection

**Connection details:**
- **PostgreSQL cluster**: `rds-pg-labs.csnumjvv5rpa.us-east-2.rds.amazonaws.com`
- **Database name**: `pglab`
- **Credential type**: Username and password

**Network options:**
- **VPC**: `vpc-00a9557a0adb8d`
- **Subnet**: `subnet-02b3dfbaa42b59f49`
- **Security Groups**: `sg-0fa5dcb93c308cbd`
- **Subnet Availability Zone**: `us-east-2c`

#### Step 3: Set properties

**Connection properties:**
- **Name**: `rdspg-hr`
- **Description**: `-`

![Review and Create](03-01-06-review-and-create.png)

**Iterative Validation Mindset:** 
Proceeding with the auto-populated PostgreSQL parameters (`rds-pg-labs` and `pglab`) allows for immediate end-to-end testing in downstream ETL/crawler tasks, with a clear plan to escalate UI or environment discrepancies to the workshop facilitator if issues arise.

If everything looks correct, click **Create connection**.

### 1.8 Verify Connection Creation

After successful creation, you should see the connection details page:

**Connection name**: `rdspg-hr`

**Status**: 🟢 **READY**

**Connection details:**
- **Connector type**: POSTGRESQL
- **Authentication**: BASIC
- **Require SSL connection**: No
- **Security groups**: `sg-0fa5dcb93c308cbd`
- **Subnet**: `subnet-02b3dfbaa42b59f49`
- **Description**: `-`
- **Created on**: 2026-12-03 22:46:48.306000
- **Last modified**: 2026-12-03 22:46:48.306000
- **Version**: 2
- **Database**: `pglab`

**AWS Secrets Manager secret**:
- `glueId9a62bf42-rdspg-hr-179ce4c9-t1fjEcL`
- Auto-generated secret for connection credentials

![rdspg-hr Connection Details](03-01-07-rdspg-hr.png)

**Success Indicator:** The green "Connection is ready for you to use" banner confirms successful creation. You can now use this connection in Glue Crawlers and ETL jobs.

## Connection Testing (Optional but Recommended)

Before using the connection in production workflows, test it to verify network connectivity and credential validity.

### Manual Testing via VS Code Server

1. Access VS Code Server terminal (from CloudFormation VSCodeSvrURL)
2. Install PostgreSQL client if not already available:
   ```bash
   sudo yum install postgresql -y
   ```

3. Test connection using the endpoint and credentials:
   ```bash
   psql -h rds-pg-labs.csnumjvv5rpa.us-east-2.rds.amazonaws.com \
        -p 5432 \
        -U postgres \
        -d pglab
   ```

4. Enter the password when prompted

**Expected result:**
```
psql (15.20, server 15.18)
SSL connection (protocol: TLSv1.2, cipher: ECDHE-RSA-SHA384, compression: off)
Type "help" for help.

pglab=>
```

If successful, type `\dt hr.*` to list HR schema tables, then `\q` to exit.

### Testing via Glue Crawler (Next Section)

The definitive test of your connection will be running a Glue Crawler in the [next section](../03-02-create-glue-crawler/), which will:
1. Use this connection to access RDS
2. Discover the HR schema tables
3. Populate the Glue Data Catalog with table metadata

## Understanding Glue Connection Components

### JDBC Connection String

Behind the scenes, Glue constructs a JDBC connection string:

```
jdbc:postgresql://rds-pg-labs.csnumjv5rpa.us-east-2.rds.amazonaws.com:5432/pglab
```

**Components:**
- **Protocol**: `jdbc:postgresql://`
- **Host**: `rds-pg-labs.csnumjv5rpa.us-east-2.rds.amazonaws.com`
- **Port**: `5432` (default PostgreSQL port)
- **Database**: `pglab`

### Elastic Network Interfaces (ENIs)

When a Glue job or crawler uses this connection:

1. **Glue creates ENIs** in your specified subnet(s)
2. **ENIs assume the security group** (`sg-0fa5dcb93c308cbd`)
3. **Self-referencing rule** allows ENI → RDS communication
4. **ENIs are reused** across multiple job runs for efficiency
5. **ENIs are cleaned up** when no longer needed (may take 30+ minutes)

**Troubleshooting Tip:** If connection fails, check:
- VPC endpoint service limits (may need to request increase)
- Subnet CIDR has available IP addresses
- Security group rules allow PostgreSQL port 5432

### Secrets Manager Integration

The connection stores credentials in AWS Secrets Manager with:

**Secret name**: Auto-generated (e.g., `glueId9a62bf42-rdspg-hr-179ce4c9-t1fjEcL`)

**Secret structure**:
```json
{
  "username": "postgres",
  "password": "<master-password>",
  "engine": "postgres",
  "host": "rds-pg-labs.csnumjv5rpa.us-east-2.rds.amazonaws.com",
  "port": 5432,
  "dbname": "pglab"
}
```

**Security benefits:**
- Credentials encrypted at rest (AWS KMS)
- Audit trail via CloudTrail
- Automatic rotation support (optional)
- Fine-grained IAM access control

## Troubleshooting

### Issue: Connection creation fails with "VPC Configuration Error"

**Cause:** Glue cannot create ENIs in the specified subnet/security group

**Solution:**
```bash
# Verify security group allows All TCP self-referencing
aws ec2 describe-security-groups --group-ids sg-0fa5dcb93c308cbd

# Ensure subnet has available IP addresses
aws ec2 describe-subnets --subnet-ids subnet-02b3dfbaa42b59f49
```

### Issue: "Failed to connect to database" error

**Possible Causes:**
1. Incorrect credentials (username/password)
2. Database name doesn't exist
3. Security group missing self-referencing rule
4. RDS instance not in same VPC as Glue connection

**Solution:**
1. Verify credentials in AWS Secrets Manager:
   ```bash
   aws secretsmanager get-secret-value --secret-id <secret-name>
   ```

2. Check RDS instance status:
   ```bash
   aws rds describe-db-instances --db-instance-identifier rds-pg-labs
   ```

3. Verify security group rules (see [Prepare Environment](../../01-prepare-the-environment/#step-2-configure-vpc-to-connect-to-jdbc-data-stores))

### Issue: IAM role not appearing in dropdown

**Cause:** Role doesn't have required trust relationship or permissions

**Solution:**
1. Verify role trust policy allows `glue.amazonaws.com`
2. Check role has `AWSGlueServiceRole` policy
3. Use role ARN instead: `arn:aws:iam::<AccountId>:role/AWSGlueServiceRoleDefault`

### Issue: "Cannot select PostgreSQL connector - only see Amazon RDS"

**Cause:** You're looking at outdated workshop screenshots or old UI

**Solution:** In the new UI, type "PostgreSQL" in the search bar and select the PostgreSQL card directly (not "Amazon RDS")

## Key Takeaways

### 1. UI Evolution: Engine-Based Connectors
The modern AWS Glue console groups connectors by **database engine** rather than a generic "Amazon RDS" label, requiring you to select **PostgreSQL directly** in the new "Choose data source" wizard. This change reflects AWS's support for more database types and provides engine-specific configuration options.

### 2. Data Governance & Credential Security
Leveraging **AWS Secrets Manager** for the postgres master password—rather than hardcoding credentials—enforces strong data governance and compliance standards even in lab environments. This approach:
- Prevents credential exposure in code or logs
- Enables automatic credential rotation
- Provides audit trails for compliance (SOC 2, PCI-DSS, HIPAA)
- Centralizes secret management across teams

**Production Best Practice:** Use separate Secrets Manager secrets for different environments (dev, staging, prod) with environment-specific IAM access policies.

### 3. Network & IAM Alignment
Matching the Glue connection's **VPC, Subnet, Security Groups, and IAM role** with the `rds-pg-labs` RDS instance configuration is critical to prevent:
- **Network isolation** (ENIs in wrong subnet can't reach RDS)
- **STS role-assumption failures** (Glue can't assume role without proper trust)
- **Security group blocks** (missing self-referencing All TCP rule)

**Checklist:**
- ✅ Same VPC as RDS instance
- ✅ Private subnet (not public)
- ✅ Security group with self-referencing All TCP rule
- ✅ IAM role with Glue, Secrets Manager, and S3 permissions

### 4. Iterative Validation Mindset
Proceeding with the **auto-populated PostgreSQL parameters** (`rds-pg-labs` and `pglab`) allows for immediate end-to-end testing in downstream ETL/crawler tasks. If issues arise:
1. **Test connection manually** via psql from VS Code Server
2. **Review CloudWatch Logs** for Glue job/crawler failures
3. **Escalate to workshop facilitator** with specific error messages
4. **Document workarounds** for future team members

This approach balances **speed (don't block on perfection)** with **safety (validate before production)**.

### 5. Tool Selection and Architecture
As a Cloud Data Engineer, the specific tools used across on-premises and cloud environments ultimately depend on the **Data Architect's design and system requirements**. Your role is to:
- **Implement** the architecture according to specifications
- **Recommend** alternatives based on cost, performance, and maintainability
- **Document** trade-offs and limitations
- **Collaborate** with architects and stakeholders on design decisions

**Example:** If the architect specifies Glue + Athena for analytics, you implement it. If you discover performance issues, you document findings and suggest alternatives (Redshift, Snowflake, BigQuery) with supporting data.

### 6. Reusability and Centralization
Glue connections are **reusable across**:
- Multiple Glue Crawlers (discover different schemas)
- Multiple Glue ETL jobs (extract different tables)
- Glue Development Endpoints (interactive notebooks)
- Glue DataBrew (visual data preparation)

**Benefit:** Create the connection once, use it everywhere. No need to duplicate credentials or network settings.

### 7. VPC Networking Is Essential for Security
Running Glue in a VPC ensures:
- **Private network access** to RDS (no public internet exposure)
- **Network isolation** via security groups and NACLs
- **Compliance** with regulations requiring private data access
- **Cost savings** (no NAT Gateway charges for S3 access via VPC endpoint)

**Production Setup:** Use VPC endpoints for S3 and Secrets Manager to keep all traffic within AWS network.

### 8. As an AWS Community Builder Applicant
Documenting this UI evolution from "Amazon RDS" to engine-specific connectors helps:
- **Career shifters** understand current AWS workflows (not outdated tutorials)
- **Students** troubleshoot when workshop instructions don't match console
- **Data engineers** adapt quickly to AWS's rapid UI iteration
- **Community** build collective knowledge of AWS best practices

**Your Value:** Bridging the gap between official documentation (often lags behind UI) and real-world implementation (what actually works today).

## Next Steps

With the Glue connection created, you can now:

1. **[03-02-create-glue-crawler](../03-02-create-glue-crawler/)** - Automatically discover RDS schema and populate Data Catalog
2. Use this connection in Glue ETL jobs to extract data from RDS
3. Query the Data Catalog tables via Amazon Athena (after crawler populates metadata)

## Additional Resources

- [AWS Glue Connections Documentation](https://docs.aws.amazon.com/glue/latest/dg/populate-add-connection.html)
- [AWS Glue VPC Networking](https://docs.aws.amazon.com/glue/latest/dg/setup-vpc-for-glue-access.html)
- [AWS Secrets Manager for Database Credentials](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html)
- [Troubleshooting Glue Connections](https://docs.aws.amazon.com/glue/latest/dg/troubleshooting-connection.html)
- [AWS Glue Best Practices](https://docs.aws.amazon.com/prescriptive-guidance/latest/serverless-etl-aws-glue/best-practices.html)

## Estimated Time

- **Connection creation**: 5-10 minutes
- **Testing (optional)**: 5 minutes
- **Total**: ~10-15 minutes

---

**Note**: The connection configuration persists beyond CloudFormation stack deletion. Remember to delete connections manually when cleaning up resources to avoid confusion in future projects.
