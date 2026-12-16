# Workshop 3: Query Using AWS Glue, Athena, and S3

> **📚 Based on AWS Workshop Studio**: [Analytics with Glue and Athena - Task 3](https://catalog.us-east-1.prod.workshops.aws/workshops/2a5fc82d-2b5f-4105-83c2-91a1b4d7abfe/en-US/3-intermediate/analytics-glue-athena/task3)
>
> This comprehensive workshop section demonstrates building a modern data lake architecture using AWS Glue ETL, Amazon S3, and Amazon Athena for high-performance analytics.

---

## 📋 Overview

This workshop section focuses on building a **production-ready data lake** architecture by extracting data from Amazon RDS PostgreSQL, transforming it using AWS Glue ETL jobs, storing it in Amazon S3 in optimized columnar format (Parquet), and querying it with Amazon Athena for blazing-fast analytics.

### Why Build a Data Lake?

Compared to the federated query approach (Workshop 2), the data lake architecture provides:

| Benefit | Description |
|---------|-------------|
| **30-50x Faster Queries** | Sub-second response times vs. 10-15 seconds with federated queries |
| **Zero Production Impact** | Queries run against S3, not operational RDS database |
| **Massive Scalability** | Support hundreds of concurrent analysts without performance degradation |
| **Cost Efficiency** | Columnar Parquet format reduces data scanned by 60-80% |
| **Historical Analysis** | Retain and query years of data cost-effectively in S3 |
| **Advanced Analytics** | Enable data science, ML, and complex analytical workloads |

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                    DATA LAKE ARCHITECTURE                            │
└─────────────────────────────────────────────────────────────────────┘

   ┌──────────────────┐
   │  RDS PostgreSQL  │  Operational Database
   │  (rds-pg-labs)   │  - pglab.hr schema
   │  107 employees   │  - 8 tables
   └────────┬─────────┘
            │
            │ AWS Glue Connection
            │ (rdspg-hr)
            ▼
   ┌──────────────────┐
   │  AWS Glue        │  Metadata Discovery
   │  Crawler         │  - Discovers schema
   │  (rdspg-hr)      │  - Creates table definitions
   └────────┬─────────┘  - Populates Data Catalog
            │
            │ Metadata stored in
            ▼
   ┌──────────────────┐
   │  AWS Glue Data   │  Central Metadata Repository
   │  Catalog         │  - Database: raw
   │  (raw database)  │  - 8 tables (employees, etc.)
   └────────┬─────────┘
            │
            │ Used by
            ▼
   ┌──────────────────┐
   │  AWS Glue ETL    │  Extract, Transform, Load
   │  Job             │  - Reads from RDS (via catalog)
   │  (Visual ETL)    │  - Transforms: Change Schema
   └────────┬─────────┘  - Writes to S3 Parquet
            │
            │ Output to
            ▼
   ┌──────────────────┐
   │  Amazon S3       │  Data Lake Storage
   │  (rdspg-bucket)  │  - Format: Parquet
   │  /output/        │  - Compression: Snappy
   └────────┬─────────┘  - 60-80% size reduction
            │
            │ Queried by
            ▼
   ┌──────────────────┐
   │  Amazon Athena   │  Serverless SQL Engine
   │  (Query Engine)  │  - Sub-second queries
   │                  │  - Pay per query
   └──────────────────┘  - Standard SQL interface
```

---

## 🎯 Learning Objectives

By completing this workshop section, you will:

✅ **Understand AWS Glue Components**
- AWS Glue Data Catalog as a centralized metadata repository
- AWS Glue Crawlers for automated schema discovery
- AWS Glue Connections for secure database access
- AWS Glue ETL Jobs (Visual ETL) for data transformation

✅ **Master Data Lake Design Patterns**
- Extract data from operational databases (RDS)
- Transform data types and optimize schema
- Load data into S3 in columnar format (Parquet)
- Query optimized data with Amazon Athena

✅ **Implement Production Best Practices**
- IAM role configuration for least privilege access
- VPC isolation for secure database connectivity
- Glue job bookmarks for incremental data processing
- Cost optimization through Parquet columnar format

✅ **Troubleshoot Real-World Challenges**
- Navigate AWS Console UI changes (2024-2026)
- Resolve Glue 4.0 upgrade requirements
- Fix Apache Calcite federated query errors
- Configure Lake Formation permissions

---

## 📚 Workshop Sections

### [Section 0: Requirements](./03-00-requirements/)
**Set Up AWS Glue Foundation**

**What You'll Do:**
- Create IAM role `AWSGlueServiceRoleDefault` with required policies
- Configure permissions for Glue, S3, Secrets Manager
- Create Glue Data Catalog database (`raw`) using AWS CLI
- Understand Glue 4.0 benefits vs. Glue 2.0

**Time:** 15 minutes  
**Key Takeaway:** Proper IAM configuration is critical for secure Glue operations

**🔗 [Start Section 0 →](./03-00-requirements/)**

---

### [Section 1: Create Connection](./03-01-create-connection/)
**Connect AWS Glue to RDS PostgreSQL**

**What You'll Do:**
- Create Glue connection `rdspg-hr` to RDS database
- Configure PostgreSQL-specific connector (not generic JDBC)
- Align VPC, subnet, and security group settings
- Integrate with AWS Secrets Manager for credentials

**Time:** 10 minutes  
**UI Change Alert:** New AWS Console now requires selecting specific database engine (PostgreSQL) instead of generic "Amazon RDS"

**Key Takeaway:** Network alignment (VPC, subnet, security group) is essential for Glue to access RDS

**🔗 [Start Section 1 →](./03-01-create-connection/)**

---

### [Section 2: Create Glue Crawler](./03-02-create-glue-crawler/)
**Automate Schema Discovery**

**What You'll Do:**
- Create Glue crawler `rdspg-hr-crawler`
- Configure data source: RDS PostgreSQL via Glue connection
- Set include path: `pglab/%` (all tables in `hr` schema)
- Run crawler and discover 8 tables automatically
- Verify metadata in Glue Data Catalog

**Time:** 15 minutes  
**Result:** 8 tables cataloged: `employees`, `departments`, `jobs`, `locations`, `countries`, `regions`, `job_history`, `emp_details_view`

**Key Takeaway:** Crawlers eliminate manual schema definition, keeping your Data Catalog synchronized with source systems

**🔗 [Start Section 2 →](./03-02-create-glue-crawler/)**

---

### [Section 3: Create Ingest Job](./03-03-create-ingest-job/)
**Build the ETL Pipeline**

**What You'll Do:**
- Create Glue ETL job using Visual ETL interface
- Design 3-node pipeline:
  1. **Source** → PostgreSQL RDS (via Data Catalog)
  2. **Transform** → Change Schema (cast 5 decimal fields to int)
  3. **Target** → S3 Parquet with Snappy compression
- Configure job details: workers, Glue version, IAM role
- Run job and hydrate S3 data lake

**Time:** 30 minutes  
**Output:** 20 Parquet files (~2-2.2 KB each, compressed from 100 KB source data)

**UI Change Alert:** `ApplyMapping` renamed to `Change Schema` in Visual ETL

**Key Takeaway:** Parquet columnar format with Snappy compression reduces storage by 60-80% and dramatically improves query performance

**📊 [Job Details Deep Dive →](./03-03-create-ingest-job/03-03-04-job-details/)**

**🔗 [Start Section 3 →](./03-03-create-ingest-job/)**

---

### [Section 4: Querying with Amazon Athena](./03-04-querying-with-amazon-athena/)
**Run High-Performance SQL Queries**

**What You'll Do:**
- Configure Athena query result location in S3
- Query S3 Parquet data with sub-second performance
- Run 6 sample queries (SELECT, COUNT, aggregate, joins)
- Compare performance: Federated (10-15s) vs. Data Lake (0.3-0.5s)
- Troubleshoot Apache Calcite federated join errors
- Configure Lake Formation permissions

**Time:** 30 minutes  
**Performance:** **30-50x faster** than federated queries against RDS

**Sample Queries:**
1. Basic SELECT with LIMIT (438 ms)
2. COUNT aggregate (405 ms, metadata only)
3. Federated join (S3 + RDS combined)
4. Filter by department
5. Aggregate by job title
6. Cross-catalog aggregation for data validation

**Key Takeaway:** Data lake queries are dramatically faster because Athena reads optimized Parquet files from S3 instead of querying operational databases

**🔗 [Start Section 4 →](./03-04-querying-with-amazon-athena/)**

---

## ⚡ Performance Comparison

### Federated Query (Workshop 2) vs. Data Lake (Workshop 3)

| Metric | Federated Query | Data Lake | Improvement |
|--------|----------------|-----------|-------------|
| **Query Latency** | 10-15 seconds | 0.3-0.5 seconds | **30-50x faster** |
| **Data Scanned** | Full table (~100 KB) | Columnar (~13 KB) | **87% reduction** |
| **Production Impact** | High (loads RDS) | None (queries S3) | **Zero DB load** |
| **Scalability** | 5-10 concurrent users | 100+ concurrent users | **10x capacity** |
| **Historical Data** | ❌ Current state only | ✅ Years of history | **Unlimited retention** |
| **Cost per 1,000 queries** | ~$5 (Lambda + Athena) | ~$0.50 (Athena only) | **90% cost reduction** |

**Use Case Guidance:**
- **Federated Query:** Real-time operational dashboards, ad-hoc queries (1-5 users)
- **Data Lake:** Analytics, BI reporting, data science, ML workloads (10+ users)
- **Hybrid:** Use both! Federated for real-time, data lake for analytics

---

## 💰 Cost Breakdown

**Workshop 3 Total Cost:** ~$5-8

| Resource | Usage | Cost |
|----------|-------|------|
| **Glue Crawler** | 1 run, ~5 min, 10 DPU | $0.44 |
| **Glue ETL Job** | 1 run, ~5 min, 2 × G.1X workers | $0.88 |
| **S3 Storage** | 100 MB, 1 month | $0.002 |
| **Athena Queries** | ~50 queries, 500 MB scanned | $0.03 |
| **RDS PostgreSQL** | db.t3.micro, 1 day | $0.40 |
| **Total** | | **~$1.75** |

**Production Monthly Estimate (1M employees, 100 queries/day):**
- Glue ETL (daily): $0.88 × 30 = $26.40
- Athena queries: 100 × 10 MB × 30 days = 30 GB → $0.15
- S3 storage: 1 GB × $0.023 = $0.023
- **Total: ~$26.58/month** (vs. $150-500/month for managed data warehouse)

**Cost Optimization Tips:**
1. Enable Glue job bookmarks (process only new data)
2. Partition S3 data by date (reduce Athena scan by 90%)
3. Use Parquet compression (60-80% storage savings)
4. Schedule ETL during off-peak hours

---

## 🎓 Key Takeaways

### 1. Data Lakes Enable Separation of Concerns
Decouple **operational workloads** (RDS transactions) from **analytical workloads** (Athena queries). This prevents analytics from impacting production systems.

### 2. Columnar Formats Unlock Performance
Parquet stores data by column, not row. Athena reads only required columns, reducing data scanned by 60-80% compared to row-based formats (CSV, JSON).

### 3. Schema Evolution is a First-Class Feature
Glue crawlers automatically detect schema changes. Add or remove columns in RDS, re-run the crawler, and the Data Catalog updates without ETL code changes.

### 4. Serverless = Pay for Value, Not Infrastructure
No servers to manage. Pay only for:
- Glue DPU-hours during ETL execution
- Athena data scanned per query
- S3 storage (compressed Parquet is cheap)

### 5. Security Through VPC Isolation
Glue jobs run in private VPC subnets, accessing RDS through internal networking. No public endpoints, no internet exposure.

### 6. Incremental Processing Reduces Costs
Glue job bookmarks track processed data. On subsequent runs, Glue processes only new/changed records, not the entire dataset.

### 7. Lake Formation Provides Fine-Grained Access Control
Grant table-level or column-level permissions to users. Sensitive columns (SSN, salary) can be hidden from specific IAM principals.

### 8. Metadata Centralization Enables Interoperability
The same Glue Data Catalog metadata is used by:
- AWS Glue ETL jobs
- Amazon Athena
- Amazon Redshift Spectrum
- Amazon EMR
- AWS Lake Formation

---

## 🔧 Troubleshooting Guide

### Issue 1: Glue Job Fails with "Enum Type Not Supported"
**Error:** `java.lang.UnsupportedOperationException: PostgreSQL enum type not supported`

**Solution:** Upgrade to Glue 4.0 (Spark 3.3, Python 3)
- Glue 2.0 has a bug parsing PostgreSQL enum types
- Glue 4.0 resolves this issue
- In job details, select: **Glue version 4.0**

---

### Issue 2: Apache Calcite InvalidInputException on Federated Joins
**Error:** `The connector failed to translate or prepare the SQL statement using Apache Calcite (InvalidInputException)`

**Root Cause:** Querying PostgreSQL views across catalogs (AwsDataCatalog + pglabcatalog2)

**Solution:** Query base tables instead of views with explicit INNER JOIN:
```sql
-- ❌ This fails
SELECT * FROM AwsDataCatalog."raw"."employees" a,
     pglabcatalog2."hr"."emp_details_view" b
WHERE a.employee_id = b.employee_id;

-- ✅ This works
SELECT * FROM AwsDataCatalog."raw"."employees" a
INNER JOIN pglabcatalog2."hr"."employees" b
    ON a.employee_id = b.employee_id;
```

---

### Issue 3: Insufficient Lake Formation Permissions
**Error:** `User: arn:aws:iam::ACCOUNT:user/USERNAME is not authorized to perform: lakeformation:GetDataAccess`

**Solution:** Grant Lake Formation permissions:
```bash
aws lakeformation grant-permissions \
  --principal DataLakePrincipalIdentifier=arn:aws:iam::ACCOUNT:user/USERNAME \
  --permissions "SELECT" "DESCRIBE" \
  --resource '{"Table":{"DatabaseName":"raw","Name":"employees"}}'
```

---

### Issue 4: Glue Connection Test Fails
**Error:** `Connection test failed`

**Common Causes:**
1. **Security group not self-referencing** → Add inbound rule: All TCP from same security group
2. **Wrong VPC/Subnet** → Must match RDS instance VPC and subnet
3. **Database credentials incorrect** → Verify Secrets Manager secret
4. **RDS not publicly accessible** → Glue requires VPC connection (not public endpoint)

**Solution:** See [Section 1: Create Connection](./03-01-create-connection/) for detailed network alignment steps

---

## 📖 Additional Resources

### Official AWS Documentation
- [AWS Glue Developer Guide](https://docs.aws.amazon.com/glue/)
- [Amazon Athena User Guide](https://docs.aws.amazon.com/athena/)
- [AWS Glue Best Practices](https://docs.aws.amazon.com/prescriptive-guidance/latest/serverless-etl-aws-glue/aws-glue-best-practices.html)
- [Lake Formation Documentation](https://docs.aws.amazon.com/lake-formation/)
- [Parquet File Format](https://parquet.apache.org/docs/)

### AWS Blog Posts
- [Introducing AWS Glue Studio](https://aws.amazon.com/blogs/big-data/introducing-aws-glue-studio/)
- [Best Practices for AWS Glue ETL Jobs](https://aws.amazon.com/blogs/big-data/best-practices-to-optimize-cost-and-performance-for-aws-glue-streaming-etl-jobs/)
- [Athena Performance Tuning](https://aws.amazon.com/blogs/big-data/top-10-performance-tuning-tips-for-amazon-athena/)

### Community Resources
- **GitHub Repository:** [AWS-RDS-S3-Glue-Athena](https://github.com/CardinalSeen/AWS-RDS-S3-Glue-Athena)
- **Author:** Marc Sandrino (AWS Community Builder Applicant)
- **Article:** [Building Modern Data Lakes on AWS](../COMMUNITY_BUILDER_ARTICLE.md)

---

## ✅ Workshop Completion Checklist

By the end of Workshop 3, you should have:

- [x] Created IAM role `AWSGlueServiceRoleDefault`
- [x] Created Glue Data Catalog database `raw`
- [x] Created Glue connection `rdspg-hr` to RDS PostgreSQL
- [x] Created and ran Glue crawler `rdspg-hr-crawler`
- [x] Verified 8 tables in Glue Data Catalog
- [x] Created Glue ETL job `rdspg-postgres-hr-ingest`
- [x] Ran ETL job successfully (20 Parquet files in S3)
- [x] Queried S3 data with Amazon Athena (sub-second queries)
- [x] Compared performance: Federated vs. Data Lake (30-50x faster)
- [x] Configured Lake Formation permissions (if needed)
- [x] Executed 6 sample queries (SELECT, COUNT, joins, aggregates)

**🎉 Congratulations!** You've built a production-ready data lake on AWS using modern serverless data engineering best practices.

---

## 🚀 Next Steps

### For Learning
1. **Explore Partitioning** — Partition S3 data by date for 90% cost reduction
2. **Try Glue Workflows** — Orchestrate multiple jobs with dependencies
3. **Implement Data Quality** — Use Glue Data Quality rules to validate data
4. **Enable Job Bookmarks** — Process only incremental changes
5. **Build Dashboards** — Connect Athena to Amazon QuickSight

### For Production
1. **Set Up Monitoring** — CloudWatch alarms for job failures
2. **Implement CI/CD** — Deploy Glue jobs via CloudFormation/Terraform
3. **Enable Versioning** — Track schema changes with Data Catalog versioning
4. **Configure Governance** — Use Lake Formation for fine-grained access control
5. **Optimize Costs** — Analyze query patterns, partition data, compress aggressively

### For Community
1. **Share Your Experience** — Blog about your implementation challenges
2. **Contribute Back** — Open issues or PRs on GitHub
3. **Help Others** — Answer questions on Stack Overflow, AWS Forums
4. **Build Something New** — Apply these patterns to your own projects

---

## 💬 Feedback & Support

**Found an issue?** Open an issue on [GitHub](https://github.com/CardinalSeen/AWS-RDS-S3-Glue-Athena/issues)

**Have a suggestion?** Submit a pull request with improvements

**Questions?** Connect on [LinkedIn](https://www.linkedin.com/in/marc-sandrino-78927b112/)

---

**Previous Workshop:** [02. Query Using Amazon Athena Federated Query](../02-query-using-amazon-athena-federated-query/)  
**Next:** [Main Project README](../README.md)

---

*This workshop section is part of the comprehensive AWS RDS-S3-Glue-Athena data engineering portfolio project. All content is based on hands-on implementation, real costs, and production-ready patterns.*

**Author:** Marc Sandrino | AWS Community Builder Applicant (Data Engineer Track)  
**Last Updated:** December 2026  
**Total Time:** ~2 hours  
**Total Cost:** ~$1.75
