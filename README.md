# From RDS PostgreSQL to an S3 Data Lake: A Hands-On AWS Glue and Athena Workshop

[![AWS](https://img.shields.io/badge/AWS-Data%20Engineering-orange?logo=amazon-aws)](https://aws.amazon.com/)
[![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-blue?logo=postgresql)](https://www.postgresql.org/)
[![Glue](https://img.shields.io/badge/ETL-AWS%20Glue-red?logo=amazon-aws)](https://aws.amazon.com/glue/)
[![Athena](https://img.shields.io/badge/Query-Amazon%20Athena-purple?logo=amazon-aws)](https://aws.amazon.com/athena/)

## 📋 Overview

This comprehensive hands-on workshop demonstrates building a complete data engineering pipeline on AWS, transforming operational data from Amazon RDS PostgreSQL into a queryable data lake using AWS Glue and Amazon Athena. The workshop covers both **federated query** (direct RDS access) and **ETL pipeline** (data lake) approaches, showcasing modern hybrid cloud/on-premise data architectures.

This workshop is based on the AWS Workshop Studio titled "Analytics with Glue and Athena" ([AWS Workshop Studio — Analytics with Glue and Athena](https://catalog.us-east-1.prod.workshops.aws/workshops/2a5fc82d-2b5f-4105-83c2-91a1b4d7abfe/en-US/3-intermediate/analytics-glue-athena)).

**Perfect for:** AWS Community Builder applications, data engineering portfolios, and learning modern data lake architectures.

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                         DATA SOURCES                                 │
├─────────────────────────────────────────────────────────────────────┤
│  Amazon RDS PostgreSQL (rds-pg-labs)                                │
│  └── pglab database → hr schema → 8 tables                          │
│      (employees, departments, jobs, locations, countries,            │
│       regions, job_history, emp_details_view)                       │
└──────────────────┬──────────────────────────────────────────────────┘
                   │
                   ├─────────────────┬─────────────────────────────────┐
                   │                 │                                 │
         ┌─────────▼─────────┐  ┌───▼──────────────┐   ┌─────────────▼────────┐
         │  APPROACH 1:      │  │  APPROACH 2:     │   │   METADATA LAYER     │
         │  Federated Query  │  │  Data Lake ETL   │   │                      │
         ├───────────────────┤  ├──────────────────┤   │  AWS Glue Data       │
         │ Athena Connector  │  │  AWS Glue        │   │  Catalog             │
         │ (pglabcatalog2)   │  │  - Connection    │   │  └── raw database    │
         │                   │  │  - Crawler       │   │      └── 8 tables    │
         │ Direct RDS Query  │  │  - ETL Job       │   │          (metadata)  │
         │ via Lambda        │  │                  │   │                      │
         │                   │  │  Visual ETL:     │   └──────────────────────┘
         │ Pros:             │  │  PostgreSQL →    │
         │ • Real-time data  │  │  Change Schema → │
         │ • No ETL needed   │  │  S3 Parquet      │
         │                   │  │                  │
         │ Cons:             │  │  Glue 4.0        │
         │ • Slower queries  │  │  Spark 3.3       │
         │ • Prod load       │  │  Python 3        │
         └─────────┬─────────┘  └────────┬─────────┘
                   │                     │
                   │                     ▼
                   │            ┌────────────────────┐
                   │            │   Amazon S3        │
                   │            │   rdspg-<account>  │
                   │            │                    │
                   │            │   /raw/            │
                   │            │   └── Parquet +    │
                   │            │       Snappy       │
                   │            │       (columnar)   │
                   │            └──────────┬─────────┘
                   │                       │
                   └───────────────┬───────┘
                                   │
                        ┌──────────▼──────────┐
                        │  Amazon Athena      │
                        │  (SQL Query Engine) │
                        ├─────────────────────┤
                        │  • Federated joins  │
                        │  • S3 queries       │
                        │  • Parquet columnar │
                        │  • Cost-optimized   │
                        └─────────────────────┘
```

## 🎯 Learning Objectives

By completing this workshop, you will:

✅ **Infrastructure as Code**: Deploy multi-tier AWS environments using CloudFormation nested stacks  
✅ **Database Management**: Configure RDS PostgreSQL with security groups and schema design  
✅ **Federated Queries**: Query operational databases directly from Athena without ETL  
✅ **ETL Pipelines**: Build serverless ETL jobs using AWS Glue Visual ETL  
✅ **Data Lake Design**: Store data efficiently using Parquet columnar format with Snappy compression  
✅ **Metadata Management**: Use AWS Glue Data Catalog as a centralized metadata repository  
✅ **Cost Optimization**: Compare federated vs. data lake approaches (30-50x performance improvement)  
✅ **Troubleshooting**: Resolve real-world AWS console UI changes and version compatibility issues

## 📚 Workshop Sections

### [00. Prerequisites](./00-prerequisites/)
**Deploy the Foundation**
- CloudFormation nested stack deployment
- 3 automated infrastructure stacks (VPC, RDS, VSCode Server)
- Output validation and resource verification

**Time:** 15 minutes | **Cost:** ~$5-10/day

---

### [01. Prepare the Environment](./01-prepare-the-environment/)
**Set Up Your Workspace**
- Download and load HR sample schema (8 tables, 107 rows)
- Configure RDS security groups (self-referencing rule)
- Create S3 bucket for data lake storage
- Validate PostgreSQL connectivity

**Time:** 20 minutes | **Prerequisites:** Section 00 complete

---

### [02. Query Using Amazon Athena Federated Query](./02-query-using-amazon-athena-federated-query/)
**Direct RDS Queries Without ETL**
- Configure Athena data source (PostgreSQL connector)
- Deploy Lambda connector via AWS Serverless Application Repository
- Run federated SQL queries against live RDS data
- Analyze query performance and costs

**Key Insight:** Real-time data access but slower performance (~10-15 seconds/query)

**Time:** 30 minutes | **Cost:** Lambda execution charges apply

---

### [03. Query Using Glue, Athena, and S3](./03-query-using-glue-athena-s3/)
**Build a Modern Data Lake**

#### [03-00. Requirements](./03-query-using-glue-athena-s3/03-00-requirements/)
- Create IAM role (AWSGlueServiceRoleDefault)
- Configure Glue Data Catalog database (`raw`)
- Understand Glue 4.0 benefits

#### [03-01. Create Connection](./03-query-using-glue-athena-s3/03-01-create-connection/)
- PostgreSQL-specific connector setup
- Network alignment (VPC, subnet, security group)
- AWS Secrets Manager integration

#### [03-02. Create Glue Crawler](./03-query-using-glue-athena-s3/03-02-create-glue-crawler/)
- Automated schema discovery
- Include path patterns (`pglab/%`)
- Metadata extraction (8 tables discovered)

#### [03-03. Create Ingest Job](./03-query-using-glue-athena-s3/03-03-create-ingest-job/)
- Visual ETL pipeline design
- Transform: Change Schema (5 decimal → int casts)
- Target: S3 Parquet + Snappy compression
- [Job Details](./03-query-using-glue-athena-s3/03-03-create-ingest-job/03-03-04-job-details/): Worker configuration, job bookmarks, cost analysis

#### [03-04. Querying with Amazon Athena](./03-query-using-glue-athena-s3/03-04-querying-with-amazon-athena/)
- Query S3 data lake (30-50x faster than federated)
- Federated joins (RDS + S3 combined queries)
- Lake Formation permissions
- Production query optimization

**Time:** 2 hours | **Performance:** Sub-second Athena queries on Parquet data

---

## 🚀 Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/CardinalSeen/AWS-RDS-S3-Glue-Athena.git
cd AWS-RDS-S3-Glue-Athena

# 2. Deploy CloudFormation stack (see 00-prerequisites/)
# Launch in AWS Console: us-east-1 or your preferred region

# 3. Connect to VS Code Server
# Use credentials from CloudFormation outputs

# 4. Download sample data
wget -O rdspg-scripts.zip "<provided-url>"
unzip rdspg-scripts.zip

# 5. Load HR schema
psql pglab -f postgres-hr.sql

# 6. Follow sections 02-03 for federated queries and ETL pipeline
```

## 💡 Key Technologies

| Technology | Purpose | Version/Config |
|------------|---------|----------------|
| **Amazon RDS** | Operational database | PostgreSQL 13.x |
| **AWS Glue** | ETL and metadata catalog | Glue 4.0 (Spark 3.3, Python 3) |
| **Amazon Athena** | Serverless SQL query engine | Standard pricing |
| **Amazon S3** | Data lake storage | Standard storage class |
| **AWS Lambda** | Federated query connector | Python 3.9 runtime |
| **CloudFormation** | Infrastructure as Code | Nested stacks (3 levels) |
| **Parquet** | Columnar storage format | Snappy compression |

## 🔧 Troubleshooting & UI Changes Documented

This workshop includes detailed documentation of **2024-2026 AWS Console UI changes** that differ from original tutorials:

### Major Changes Addressed
1. **Glue Studio → Visual ETL** (terminology change)
2. **ApplyMapping → Change Schema** (transform renamed)
3. **Generic JDBC → Engine-based connectors** (PostgreSQL-specific)
4. **Console database creation removed** → CLI alternative provided
5. **Cloud9 deprecated** → VS Code Server alternative
6. **Glue 2.0 enum parsing bug** → Upgrade to Glue 4.0
7. **View-based federated joins fail** → Base table INNER JOIN workaround
8. **Lake Formation permissions** → IAM user grant required

**Perfect for AWS Community Builder applications** - demonstrates adaptability and problem-solving in evolving cloud environments.

## 📊 Performance & Cost Comparison

| Metric | Federated Query (Approach 1) | Data Lake (Approach 2) |
|--------|------------------------------|------------------------|
| **Query Latency** | 10-15 seconds | 0.3-0.5 seconds |
| **Performance** | Baseline | **30-50x faster** |
| **Data Freshness** | Real-time | Scheduled (batch) |
| **Production Impact** | High (direct DB load) | None (queries S3) |
| **Initial Setup** | Low (20 min) | High (2 hours) |
| **Operational Cost** | Lambda + Athena scan | Glue ETL + Athena scan |
| **Best For** | Ad-hoc operational queries | Analytics & reporting |

## ⚖️ Pros and Cons

### Approach 1: Federated Query (Athena + RDS)

#### ✅ Pros
- **Real-time data access** - Query live operational data without delay
- **No data duplication** - Single source of truth remains in RDS
- **Quick setup** - 20-30 minutes to configure Lambda connector
- **No ETL maintenance** - No pipelines to monitor or debug
- **Cost-effective for small datasets** - Pay only for queries executed
- **Simplicity** - Fewer moving parts to manage

#### ❌ Cons
- **Slower query performance** - 10-15 seconds per query (30-50x slower than data lake)
- **Production database load** - Direct queries impact operational workloads
- **Limited scalability** - Performance degrades with concurrent users
- **No historical data** - Can only query current state (unless RDS has audit tables)
- **Lambda cold starts** - First query may take longer
- **Network dependency** - Requires stable VPC connectivity
- **Higher cost at scale** - Lambda invocations add up with frequent queries

### Approach 2: Data Lake (S3 + Glue + Athena)

#### ✅ Pros
- **Blazing fast queries** - 0.3-0.5 seconds (sub-second performance)
- **Zero production impact** - Queries run against S3, not operational databases
- **Massive scalability** - Handle hundreds of concurrent analysts
- **Cost-efficient at scale** - Columnar format reduces scan costs by 60-80%
- **Historical analysis** - Retain and query years of historical data
- **Schema evolution** - Adapt to changing data structures easily
- **Decoupled architecture** - Analytics independent from operational systems
- **Advanced optimizations** - Partitioning, compression, file formats

#### ❌ Cons
- **Data latency** - Batch processing introduces delay (minutes to hours)
- **Higher initial setup** - 2-3 hours to configure Glue, crawlers, ETL jobs
- **ETL complexity** - Requires monitoring, error handling, retries
- **Storage costs** - Must store data in both RDS and S3 (though compressed)
- **Learning curve** - Requires understanding of Glue, Parquet, partitioning
- **Not in AWS Free Tier** - Glue ETL jobs incur charges (see cost section)
- **Operational overhead** - ETL pipelines need ongoing maintenance
- **Data governance** - Must manage Lake Formation permissions

### 🎯 Which Approach Should You Choose?

| Use Case | Recommended Approach |
|----------|---------------------|
| **Real-time dashboards** (< 1 min latency) | Federated Query |
| **Ad-hoc operational queries** (small team) | Federated Query |
| **Regulatory queries on live data** | Federated Query |
| **Analytics & BI reporting** (100+ users) | Data Lake |
| **Historical trend analysis** (years of data) | Data Lake |
| **Data science & ML workloads** | Data Lake |
| **Cost-sensitive high-volume queries** | Data Lake |
| **Hybrid: operational + analytical** | **Both approaches combined** |

**Best Practice:** Start with federated queries for immediate needs, then build a data lake as analytical requirements grow.

## 🎓 Key Takeaways for Data Engineers

1. **Hybrid Architectures**: Combine federated queries (operational) and data lakes (analytical) for comprehensive data access strategies

2. **Columnar Formats**: Parquet with Snappy compression reduces storage costs by 60-80% and improves query performance dramatically

3. **Metadata Centralization**: AWS Glue Data Catalog serves as a unified metadata layer for both RDS and S3 data sources

4. **Serverless Benefits**: No server management, automatic scaling, pay-per-query pricing model

5. **Schema Evolution**: Glue crawlers automatically detect schema changes, making data lakes adaptable

6. **Security Best Practices**: 
   - Secrets Manager for credentials
   - VPC isolation for Glue jobs
   - Lake Formation for fine-grained access control
   - IAM roles with least privilege

7. **Cost Optimization**:
   - Partition data in S3 by date/region
   - Use Glue job bookmarks to process only new data
   - Configure appropriate Athena workgroups with query limits

8. **Production Readiness**:
   - Enable Glue job bookmarks for incremental loads
   - Set up CloudWatch alarms for job failures
   - Implement data quality checks in ETL pipeline
   - Use Glue workflows for complex multi-job orchestration

## 💰 Estimated Costs

**Workshop Duration:** 4-6 hours  
**Keep-alive Duration:** 1-2 days (for learning/testing)

| Service | Usage | Estimated Cost |
|---------|-------|----------------|
| RDS PostgreSQL | db.t3.micro (20 GB storage) | $0.017/hour = ~$0.40/day |
| EC2 (VS Code Server) | t3.small | $0.023/hour = ~$0.55/day |
| Glue Crawler | 10 DPU-minutes | $0.44/run |
| Glue ETL Job | 2 x G.1X workers × 5 min | $0.88/run |
| Athena Queries | ~10 GB scanned | $0.05 total |
| S3 Storage | 100 MB | $0.002/month |
| Lambda (Federated) | 50 invocations | $0.01 total |
| **Total Workshop Cost** | | **~$5-10** |

**💡 Cost Saving Tip:** Delete resources after completion using CloudFormation stack deletion (Section 00)

## 🧹 Cleanup

```bash
# 1. Delete Glue resources
aws glue delete-job --job-name rdspg-postgres-hr-ingest
aws glue delete-crawler --name rdspg-hr-crawler
aws glue delete-connection --connection-name rdspg-hr
aws glue delete-database --name raw

# 2. Empty S3 bucket
aws s3 rm s3://rdspg-<AccountId> --recursive

# 3. Delete Athena data source
# (Via AWS Console: Athena → Data sources → pglabcatalog2 → Delete)

# 4. Delete CloudFormation stack
aws cloudformation delete-stack --stack-name aws-glue-rds-s3-athena

# 5. Verify all resources deleted
aws cloudformation describe-stacks --stack-name aws-glue-rds-s3-athena
# Should return: "Stack with id aws-glue-rds-s3-athena does not exist"
```

**Estimated cleanup time:** 10-15 minutes (wait for CloudFormation deletion to complete)

## 📖 Additional Resources

### AWS Workshop Studio
- ([AWS Workshop Studio — Analytics with Glue and Athena](https://catalog.us-east-1.prod.workshops.aws/workshops/2a5fc82d-2b5f-4105-83c2-91a1b4d7abfe/en-US/3-intermediate/analytics-glue-athena)).

### Official AWS Documentation
- [AWS Glue Developer Guide](https://docs.aws.amazon.com/glue/)
- [Amazon Athena User Guide](https://docs.aws.amazon.com/athena/)
- [RDS PostgreSQL Best Practices](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_PostgreSQL.html)
- [Lake Formation Permissions](https://docs.aws.amazon.com/lake-formation/)

### Related Workshop Content
- [AWS Data Engineering Immersion Day](https://catalog.workshops.aws/)
- [Glue Studio Visual ETL](https://aws.amazon.com/blogs/big-data/introducing-aws-glue-studio/)
- [Athena Federated Query](https://docs.aws.amazon.com/athena/latest/ug/connect-to-a-data-source.html)

### Community
- **Author:** [Marc Sandrino ](https://www.linkedin.com/in/marc-sandrino-78927b112/)
- **GitHub:** [CardinalSeen/AWS-RDS-S3-Glue-Athena](https://github.com/CardinalSeen/AWS-RDS-S3-Glue-Athena)
- **Focus Areas:** Data Engineering, Serverless Architecture, Cost Optimization

## 🤝 Contributing

Found an AWS UI change not documented? Have optimization suggestions? Contributions welcome!

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-ui-update`)
3. Commit your changes (`git commit -m 'Document new Glue UI change'`)
4. Push to the branch (`git push origin feature/new-ui-update`)
5. Open a Pull Request

## 📝 License

This workshop is provided as-is for educational purposes. AWS service usage is subject to AWS pricing and terms of service.

---

## 🏆 Why This Workshop Matters

**For AWS Community Builders:**
- Demonstrates hands-on expertise with AWS data services
- Documents problem-solving in evolving cloud environments
- Shows ability to adapt to console UI changes and service updates
- Provides comprehensive learning resource for the community

**For Data Engineers:**
- Real-world hybrid architecture patterns
- Production-ready ETL pipeline design
- Performance optimization techniques
- Cost-effective data lake implementation

**For Organizations:**
- Migrate from legacy ETL tools to serverless AWS Glue
- Reduce operational database query load with data lakes
- Enable self-service analytics with Athena
- Modernize data infrastructure with cloud-native services

---

## 💭 Personal Insights from the Author

### My Journey as an AWS Community Builder Applicant

This is my **second technical write-up** for AWS Community Builder under the **Data Engineer** track. Through this hands-on project, I wanted to share real-world knowledge and best practices with the broader community.

### Why I Created This Workshop

**AWS Glue is not included in the AWS Free Tier** - and yes, I invested my own money to build this comprehensive guide. But for me, what matters most is that **I've shared this project with the community**, especially for those who:

- 🎯 Aspire to become AWS Community Builders
- 🚀 Want to pursue a career as a Cloud Data Engineer
- 📚 Are learning AWS Data Engineering products and services
- 💡 Need real-world examples beyond basic tutorials

### The Cost of Knowledge Sharing

While I incurred some expenses running Glue jobs, RDS instances, and other AWS services, the value I gained was far greater:

- ✅ Deep hands-on experience with AWS data services
- ✅ Understanding of real-world challenges and UI changes
- ✅ Ability to troubleshoot and document workarounds
- ✅ Satisfaction of contributing to the community

**Kahit nagastusan ako ng kaunti dito, ang mahalaga ay nabahagi ko yung project ko.** Para na rin sa mga gusto din maging community builder o maging cloud data engineer, specially focused on AWS Data Engineering products.

*(Translation: Even though I spent a bit of money on this, what's important is that I've shared my project. This is also for those who want to become community builders or cloud data engineers, especially those focused on AWS Data Engineering products.)*

### What I Hope You Gain

If you're reading this, I hope you:

1. **Learn** the practical aspects of building data lakes on AWS
2. **Avoid** the mistakes and errors I encountered
3. **Understand** the real costs and trade-offs
4. **Feel empowered** to build your own projects
5. **Share** your knowledge with others in return

**Maraming salamat** (Thank you very much) for taking the time to explore this workshop. If it helped you, please ⭐ star the repository and share it with others who might benefit!

---

**For AWS Community Builder applicants:** This project demonstrates not just technical skills, but also commitment to community education and willingness to invest in knowledge sharing.

---

**Ready to build your data lake?** Start with [Section 00: Prerequisites](./00-prerequisites/)

**Questions or feedback?** Open an issue on [GitHub](https://github.com/CardinalSeen/AWS-RDS-S3-Glue-Athena/issues)
