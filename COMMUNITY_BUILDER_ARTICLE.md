# Building Modern Data Lakes on AWS: When to Use Federated Queries vs. ETL Pipelines

**A Practical Guide for AWS Community Builders and Aspiring Data Engineers**

*By Marc Sandrino | AWS Community Builder Applicant (Data Engineer Track)*

---

## Introduction: Why This Article Matters

As data engineers, we often face a critical decision: should we query operational databases directly or invest in building a data lake? This question becomes even more complex when working with AWS services like Athena, Glue, and RDS. Through hands-on experience (and yes, some AWS bills), I've built a comprehensive workshop that answers this question with real performance metrics, cost analysis, and production insights.

This is my second technical write-up as an AWS Community Builder applicant under the Data Engineer track. While AWS Glue isn't included in the free tier, I invested in creating this resource because **knowledge shared is knowledge multiplied** — especially for those aspiring to become Community Builders or pursue careers in cloud data engineering.

**Repository:** [AWS-RDS-S3-Glue-Athena](https://github.com/CardinalSeen/AWS-RDS-S3-Glue-Athena)

---

## The Challenge: Real-Time vs. Analytics at Scale

Imagine you're building analytics capabilities for an organization with operational data stored in Amazon RDS PostgreSQL. Your users need to run SQL queries for reporting and business intelligence. You have two architectural approaches:

### **Approach 1: Federated Queries** 
Query RDS directly using Amazon Athena's federated query capability via Lambda connectors.

### **Approach 2: Data Lake ETL**
Extract data from RDS using AWS Glue, transform it to Parquet format, store it in S3, and query it with Athena.

Which one should you choose? The answer, as always in data engineering, is: **it depends**.

---

## Architecture Comparison

### Federated Query Architecture

```
┌─────────────────────┐
│   Amazon Athena     │
│  (SQL Interface)    │
└──────────┬──────────┘
           │
           ▼
┌──────────────────────┐
│  Lambda Connector    │
│  (PostgreSQL)        │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  Amazon RDS          │
│  PostgreSQL          │
│  (Operational DB)    │
└──────────────────────┘
```

**Flow:** User → Athena → Lambda → RDS → Lambda → Athena → User

**Query Time:** 10-15 seconds

---

### Data Lake Architecture

```
┌─────────────┐    ┌──────────────┐    ┌─────────────┐
│   RDS       │───▶│  AWS Glue    │───▶│  Amazon S3  │
│ PostgreSQL  │    │  ETL Job     │    │  (Parquet)  │
└─────────────┘    └──────────────┘    └──────┬──────┘
                                               │
                                               ▼
                                      ┌─────────────────┐
                                      │ Amazon Athena   │
                                      │ (Fast Queries)  │
                                      └─────────────────┘
```

**Flow:** RDS → Glue ETL → S3 Parquet → Athena (queries S3 directly)

**Query Time:** 0.3-0.5 seconds

---

## Performance Showdown: The Numbers Don't Lie

I ran the same analytical queries against both architectures using an HR dataset with 107 employee records. Here are the real-world results:

| Metric | Federated Query | Data Lake | Winner |
|--------|----------------|-----------|--------|
| **Query Latency** | 10-15 seconds | 0.3-0.5 seconds | 🏆 Data Lake (**30-50x faster**) |
| **Data Scanned** | Full table (~100 KB) | Columnar scan (~13 KB) | 🏆 Data Lake (87% less) |
| **Cost per Query** | Lambda + Athena | Athena only | 🏆 Data Lake (at scale) |
| **Production Impact** | High (loads DB) | None (queries S3) | 🏆 Data Lake |
| **Data Freshness** | Real-time | Batch (minutes-hours) | 🏆 Federated |
| **Setup Time** | 20-30 minutes | 2-3 hours | 🏆 Federated |
| **Historical Data** | ❌ Current only | ✅ Years retained | 🏆 Data Lake |

**Key Finding:** For analytical workloads with multiple users, the data lake approach provides **30-50x better performance** while eliminating production database load.

---

## The Honest Pros and Cons

### Approach 1: Federated Query (Athena + Lambda + RDS)

#### ✅ Pros

1. **Real-time data access** — Query live operational data without any delay
2. **No data duplication** — Single source of truth remains in RDS
3. **Quick setup** — 20-30 minutes from zero to first query
4. **No ETL maintenance** — No pipelines to monitor, no job failures to debug
5. **Simplicity** — Fewer moving parts = fewer things that can break
6. **Cost-effective for small datasets** — Pay only for queries you run

#### ❌ Cons

1. **Slower query performance** — 10-15 seconds per query is a poor user experience
2. **Production database load** — Every analytical query impacts operational workloads
3. **Limited scalability** — Performance degrades rapidly with 10+ concurrent users
4. **No historical analysis** — Can only query current state (unless you build audit tables)
5. **Lambda cold starts** — First query in a session takes even longer
6. **Network dependency** — Requires stable VPC connectivity
7. **Higher cost at scale** — Lambda invocations add up quickly with frequent queries

---

### Approach 2: Data Lake (S3 + Glue + Athena)

#### ✅ Pros

1. **Blazing fast queries** — Sub-second response times delight users
2. **Zero production impact** — Operational databases remain undisturbed
3. **Massive scalability** — Handle hundreds of concurrent analysts without performance degradation
4. **Cost-efficient at scale** — Parquet columnar format reduces scan costs by 60-80%
5. **Historical analysis** — Retain and query years of data cost-effectively
6. **Schema evolution** — Adapt to changing data structures gracefully
7. **Decoupled architecture** — Analytics is independent from operational systems
8. **Advanced optimizations** — Leverage partitioning, compression, different file formats

#### ❌ Cons

1. **Data latency** — Batch processing introduces delay (minutes to hours depending on schedule)
2. **Higher initial setup** — 2-3 hours to configure Glue connections, crawlers, and ETL jobs
3. **ETL complexity** — Requires monitoring, error handling, retries, and troubleshooting
4. **Storage costs** — Data stored in both RDS and S3 (though S3 is much cheaper)
5. **Learning curve** — Requires understanding Glue, Parquet, partitioning strategies
6. **⚠️ Not in AWS Free Tier** — Glue ETL jobs incur charges (~$0.44 per crawler run, ~$0.88 per ETL job run)
7. **Operational overhead** — ETL pipelines need ongoing maintenance
8. **Data governance** — Must manage Lake Formation permissions and access control

---

## Decision Framework: Which Approach Should You Choose?

Based on my hands-on experience, here's a practical decision matrix:

| **Use Case** | **Recommended Approach** | **Why** |
|-------------|-------------------------|---------|
| **Real-time dashboards** (< 1 min latency required) | Federated Query | Data freshness is critical |
| **Ad-hoc operational queries** (1-5 users) | Federated Query | Simple setup, low frequency |
| **Regulatory queries** (audit trail, live data) | Federated Query | Must query source of truth |
| **Analytics & BI reporting** (10+ users) | Data Lake | Performance and scalability |
| **Historical trend analysis** (3+ years of data) | Data Lake | Cost-effective long-term storage |
| **Data science & ML workloads** | Data Lake | Need denormalized, optimized datasets |
| **Cost-sensitive high-volume queries** | Data Lake | 60-80% reduction in scan costs |
| **Hybrid: operational + analytical needs** | **Both!** | Use federated for real-time, data lake for analytics |

### My Recommendation: Start Hybrid, Scale Strategically

**Phase 1 (Week 1):** Deploy federated queries for immediate business needs. Get stakeholders querying data within hours.

**Phase 2 (Month 1):** Monitor query patterns. If you see:
- 10+ concurrent users
- Repeated queries on the same data
- Performance complaints
- Production database load issues

...then it's time to build a data lake.

**Phase 3 (Month 2+):** Migrate heavy analytical queries to the data lake. Keep federated queries for real-time operational needs.

---

## Real-World Implementation: What I Learned

### Challenge 1: AWS Console UI Changes (2024-2026)

One of the most valuable aspects of building this workshop was documenting how AWS console interfaces have evolved. Here are the major changes I encountered:

1. **Glue Studio → Visual ETL** — AWS rebranded the interface
2. **ApplyMapping → Change Schema** — Transform node renamed
3. **Generic JDBC → Engine-based connectors** — Now select PostgreSQL specifically
4. **Console database creation removed** — Must use AWS CLI: `aws glue create-database`
5. **Cloud9 deprecated** — Workshop uses VS Code Server instead
6. **Glue 2.0 → Glue 4.0** — Required upgrade to fix PostgreSQL enum parsing errors
7. **View-based federated joins fail** — Apache Calcite errors require using base tables with explicit JOINs
8. **Lake Formation permissions** — Must explicitly grant IAM users SELECT and DESCRIBE privileges

**For Community Builders:** Documenting these UI changes and workarounds demonstrates adaptability and problem-solving in evolving cloud environments — a critical skill for community leaders.

---

### Challenge 2: Apache Calcite InvalidInputException

When running cross-catalog federated queries joining S3 data with RDS views, I encountered this error:

```
GENERIC_INTERNAL_ERROR: The connector failed to translate 
or prepare the SQL statement using Apache Calcite (InvalidInputException)
```

**Root Cause:** Apache Calcite (Athena's federated query engine) struggles with view translation across different data sources.

**Solution:** Query base tables instead of views, using explicit INNER JOIN syntax:

```sql
-- ❌ This fails with InvalidInputException
SELECT *
FROM AwsDataCatalog."raw"."employees" a,
     pglabcatalog2."hr"."emp_details_view" b
WHERE a.employee_id = b.employee_id;

-- ✅ This works
SELECT s3_emp.*, rds_emp.salary
FROM AwsDataCatalog."raw"."employees" s3_emp
INNER JOIN pglabcatalog2."hr"."employees" rds_emp
    ON s3_emp.employee_id = rds_emp.employee_id;
```

**Lesson:** When federated queries fail on views, rewrite against base tables. For production, consider materializing complex views as base tables in S3.

---

### Challenge 3: Cost Management

Let's talk money. Here's what I actually spent on this workshop:

| **Resource** | **Usage** | **Cost** |
|------------|----------|---------|
| RDS PostgreSQL (db.t3.micro) | 2 days | ~$0.80 |
| EC2 VS Code Server (t3.small) | 2 days | ~$1.10 |
| Glue Crawler | 3 runs | ~$1.32 |
| Glue ETL Job | 5 test runs | ~$4.40 |
| Athena Queries | ~50 queries, 500 MB scanned | ~$0.03 |
| S3 Storage | 100 MB, 1 month | ~$0.002 |
| Lambda (Federated) | 50 invocations | ~$0.01 |
| **Total Workshop Cost** | | **~$7.66** |

**Key Insight:** While Glue isn't free tier, the total cost was less than a coffee at Starbucks. The knowledge gained was invaluable.

**Production Cost Optimization Tips:**
1. Enable Glue job bookmarks to process only new data
2. Partition S3 data by date to reduce Athena scan volume by 90%+
3. Use Glue 4.0 (Spark 3.3) for better performance = shorter job run times
4. Configure Athena workgroups with query limits to prevent runaway costs
5. Schedule ETL jobs during off-peak hours to reduce RDS load

---

## Technical Deep Dive: The ETL Pipeline

Here's the architecture I built using AWS Glue Visual ETL:

```
┌─────────────┐
│   Source    │  PostgreSQL RDS via Glue Connection
│ (PostgreSQL)│  - Reads from pglab.hr schema
└──────┬──────┘  - 8 tables: employees, departments, etc.
       │
       ▼
┌─────────────┐
│  Transform  │  Change Schema
│   (Glue)    │  - Cast decimal → int (5 fields)
└──────┬──────┘  - Optimize for Athena performance
       │
       ▼
┌─────────────┐
│   Target    │  Amazon S3
│    (S3)     │  - Format: Parquet
└─────────────┘  - Compression: Snappy
                 - Location: s3://rdspg-<account>/output/
```

### Why Parquet + Snappy?

**Parquet** is a columnar storage format that:
- Stores data by column, not by row
- Enables Athena to read only required columns (not full rows)
- Reduces data scanned by 60-80% compared to CSV
- Supports schema evolution (add/remove columns without reprocessing)

**Snappy** compression:
- Balances compression ratio (~2-3x) with decompression speed
- Faster than GZIP (but slightly lower compression)
- Ideal for analytical queries where speed matters

**Real Result:** 107 employee records compressed from ~100 KB (in RDS) to ~13 KB (in S3 Parquet + Snappy). That's **87% storage reduction** and dramatically faster queries.

---

## Best Practices for Production

Based on my implementation, here are the production-ready patterns I recommend:

### 1. Security & Access Control

```python
# AWS Glue IAM Role Permissions (minimum required)
{
  "Policies": [
    "AWSGlueServiceRole",           # Core Glue permissions
    "AmazonS3FullAccess",           # Read source & write target
    "SecretsManagerReadWrite"       # Access RDS credentials
  ]
}

# Lake Formation Permissions
aws lakeformation grant-permissions \
  --principal DataLakePrincipalIdentifier=arn:aws:iam::ACCOUNT:user/USERNAME \
  --permissions "SELECT" "DESCRIBE" \
  --resource '{"Table":{"DatabaseName":"raw","Name":"employees"}}'
```

**Key Principles:**
- Use AWS Secrets Manager for database credentials (never hardcode!)
- Enable Lake Formation for fine-grained table/column-level access control
- Apply IAM roles with least privilege principle
- Isolate Glue jobs in VPC private subnets

---

### 2. Performance Optimization

```sql
-- ❌ Bad: Scans all columns
SELECT * FROM "raw"."employees";

-- ✅ Good: Scans only 3 columns (87% less data)
SELECT employee_id, last_name, department_id 
FROM "raw"."employees";

-- ✅ Even Better: Use partitions
SELECT * FROM "raw"."employees"
WHERE year=2024 AND month=12;  -- Scans only Dec 2024 partition
```

**Key Strategies:**
1. **Partition by date/region** — Reduce scan volume by 90%+
2. **Select only required columns** — Leverage Parquet columnar format
3. **Enable query result reuse** — Cache identical queries for 60 minutes
4. **Use Glue job bookmarks** — Process only new/changed data

---

### 3. Monitoring & Alerting

```bash
# Set up CloudWatch Alarms for Glue job failures
aws cloudwatch put-metric-alarm \
  --alarm-name glue-job-failure \
  --metric-name JobRunFailed \
  --namespace AWS/Glue \
  --statistic Sum \
  --period 300 \
  --threshold 1 \
  --comparison-operator GreaterThanOrEqualToThreshold
```

**Key Metrics to Monitor:**
- Glue job success/failure rate
- ETL job run duration (track for performance regression)
- Athena query execution time
- S3 bucket size (cost tracking)
- RDS connections (avoid connection pool exhaustion)

---

### 4. Data Quality Checks

```python
# AWS Glue Data Quality Rules
rules = [
    "RowCount > 100",                          # Expect at least 100 rows
    "IsComplete 'employee_id'",                # No nulls in employee_id
    "IsUnique 'employee_id'",                  # employee_id is unique
    "ColumnValues 'department_id' in [10,20,30,40,50,60,70,80,90]"
]
```

Add data quality checks in your ETL pipeline to catch issues early.

---

## Knowledge Sharing: Why I Built This Workshop

### My Journey

As a Filipino software engineer aspiring to become an AWS Community Builder, I've seen how powerful community-driven learning can be. This is my **second technical write-up** for the Data Engineer track.

**Why I invested in this project:**

1. **Give back to the community** — I learned so much from other builders; now it's my turn
2. **Document real-world challenges** — Not just happy paths, but actual errors and workarounds
3. **Help aspiring Data Engineers** — Especially those in the Philippines and Southeast Asia
4. **Demonstrate commitment** — Building this cost me ~$8 and many hours, but sharing knowledge is priceless

**Kahit nagastusan ako ng kaunti dito, ang mahalaga ay nabahagi ko yung project ko.** Para na rin sa mga gusto din maging community builder o maging cloud data engineer, specially focused on AWS Data Engineering products.

*(Translation: Even though I spent a bit of money on this, what's important is that I've shared my project. This is also for those who want to become community builders or cloud data engineers, especially those focused on AWS Data Engineering products.)*

---

## What You Can Build With This Knowledge

After completing this workshop, you'll be equipped to:

### For Businesses
- **Migrate from legacy ETL tools** (Informatica, Talend) to serverless AWS Glue
- **Reduce operational database load** by 90%+ with analytics offloading
- **Enable self-service analytics** for 100+ business users via Athena
- **Cut analytics infrastructure costs** by 60-80% with Parquet columnar format

### For Your Career
- **Build production data lakes** using modern AWS best practices
- **Demonstrate cloud expertise** for AWS Community Builder applications
- **Create portfolio projects** that showcase real-world problem-solving
- **Understand cost optimization** strategies for cloud data platforms

### For the Community
- **Share your learnings** — Blog about your implementation challenges
- **Contribute back** — Document new UI changes or optimizations you discover
- **Help others** — Answer questions on GitHub issues
- **Inspire beginners** — Show that data engineering is accessible

---

## Repository & Resources

### Workshop Repository
**GitHub:** [AWS-RDS-S3-Glue-Athena](https://github.com/CardinalSeen/AWS-RDS-S3-Glue-Athena)

**What's Included:**
- 📚 10 comprehensive step-by-step guides with 50+ screenshots
- 🏗️ CloudFormation templates for infrastructure deployment
- 🐘 Sample PostgreSQL HR schema (8 tables, 107 records)
- 🔧 Troubleshooting guides for 8 major AWS UI changes (2024-2026)
- 💰 Detailed cost breakdown and optimization strategies
- 📊 Performance comparison metrics (federated vs. data lake)

### Time Investment
- **Quick Start:** 1 hour (federated queries only)
- **Full Workshop:** 4-6 hours (both approaches with deep dives)
- **Learning Value:** Equivalent to a $500+ commercial course

### Cost Investment
- **Minimal:** ~$5-10 total for complete workshop
- **Cleanup:** Delete CloudFormation stack = $0 ongoing cost
- **ROI:** Priceless knowledge and portfolio project

---

## Key Takeaways for AWS Community Builders

1. **Transparency Builds Trust** — I openly shared costs, challenges, and even failed approaches. Community members value honesty over perfection.

2. **Document the Journey, Not Just the Destination** — The Apache Calcite error workaround and Glue 4.0 upgrade are more valuable than the happy path alone.

3. **Make Knowledge Accessible** — I included bilingual content (English + Tagalog) to reach the Filipino developer community specifically.

4. **Show, Don't Just Tell** — Real performance metrics (30-50x faster) with actual query times and costs are more credible than generic "it's faster" claims.

5. **Solve Real Problems** — This workshop solves a genuine architectural decision every data engineer faces: when to use federated queries vs. data lakes.

6. **Invest in Community** — Yes, I spent ~$8 on AWS resources. But the value created for the community is exponentially greater. That's the Community Builder mindset.

7. **Keep Learning & Sharing** — This is my second write-up. The goal is continuous contribution, not one-off content.

---

## Call to Action

### If You're Reading This...

**For Aspiring Community Builders:**
⭐ Star the [repository](https://github.com/CardinalSeen/AWS-RDS-S3-Glue-Athena) if it helped you  
🍴 Fork it and build something even better  
🐛 Open issues if you find errors or have suggestions  
📝 Write your own article about your implementation experience

**For Data Engineers:**
🚀 Build this workshop hands-on (4-6 hours)  
💡 Apply these patterns to your production workloads  
📊 Measure the performance improvements in your environment  
🤝 Share your results with the community

**For Organizations:**
📧 Use this as training material for your data engineering teams  
🎓 Reference this architecture when designing analytics platforms  
💰 Calculate your potential cost savings with the data lake approach  
🏗️ Start your cloud data platform modernization journey

---

## Final Thoughts

Building data lakes on AWS doesn't have to be complicated or expensive. With the right architectural decisions—choosing federated queries for real-time needs and data lakes for analytical scale—you can build world-class data platforms.

**The hardest part isn't the technology—it's making the right architectural choice.** I hope this article, backed by real implementation experience and transparent cost/performance data, helps you make that decision with confidence.

**Maraming salamat** (Thank you very much) for reading. If this helped you, please share it with others who might benefit. Knowledge grows when shared.

---

## About the Author

**Marc Sandrino**  
AWS Community Builder Applicant (Data Engineer Track)  
Focus Areas: Data Engineering, Serverless Architecture, Cost Optimization

**Connect:**
- GitHub: [@CardinalSeen](https://github.com/CardinalSeen)
- LinkedIn: [Marc Sandrino](https://www.linkedin.com/in/marc-sandrino-78927b112/)
- Repository: [AWS-RDS-S3-Glue-Athena](https://github.com/CardinalSeen/AWS-RDS-S3-Glue-Athena)

---

*This article is based on hands-on implementation, real costs, and production-ready patterns. All code, configurations, and documentation are available in the GitHub repository under educational use license.*

**Published:** December 2026  
**Last Updated:** December 2026  
**Reading Time:** 20 minutes  
**Skill Level:** Intermediate to Advanced Data Engineers
