# Prerequisites: Infrastructure Setup

> **📚 Based on AWS Workshop Studio**: [Analytics with Glue and Athena](https://catalog.us-east-1.prod.workshops.aws/workshops/2a5fc82d-2b5f-4105-83c2-91a1b4d7abfe/en-US/1-prerequisites/task2)
>
> This guide is adapted from the official AWS Workshop Studio content with additional troubleshooting, UI updates (2024-2026), and production best practices.

## Overview

Setting up the foundational infrastructure is the critical first step before building any data ingestion pipeline or federated analytics workflow. This prerequisite phase automates the deployment using AWS CloudFormation to provision the core compute, database, and browser-based development environment.

## What Gets Deployed

Using AWS CloudFormation, this setup deploys:
- **1 Root Stack** (`rds-pg-labs`)
- **3 Nested Stacks**:
  - `rdslabvRDSStack` - Database infrastructure
  - `rdslabvVSCodeStack` - VSCode Server development environment
  - `rdslabvPCStack` - VPC and networking components

The entire environment provisions in approximately **10 minutes** and includes:
- RDS PostgreSQL database instance
- VSCode Server accessed via AWS CloudFront (browser-based IDE)
- VPC with security groups and networking configuration
- S3 assets bucket for workshop materials

## Deployment Steps

### Step 1: Create the CloudFormation Stack

1. Navigate to **AWS CloudFormation Console**
2. Click **Create stack**
3. Specify stack details:
   - **Stack name**: `rds-pg-labs` (or your preferred name)
   - **Parameters**:
     - `AssetsBucketName`: Enter a unique S3 bucket name
     - `AssetsBucketPrefix`: Enter a prefix for organizing assets
     - `CreateInstance`: `true` (to create the database instance)
     - `EnvType`: Select deployment environment type

![Create Stack - Step 1](00-01-create-stack.png)

### Step 2: Monitor Stack Creation

The stack will create 3 nested stacks. Monitor the deployment progress:

1. Go to the **CloudFormation Console**
2. Select your main stack (`rds-pg-labs`)
3. Click the **Events** tab to track progress
4. Enable **View nested** to see all child stacks

**Expected nested stacks:**
- `rds-pg-labs-rdslabvRDSStack-*` (Database)
- `rds-pg-labs-rdslabvVSCodeStack-*` (Development Environment)
- `rds-pg-labs-rdslabvPCStack-*` (Networking)

Wait until all stacks show **CREATE_COMPLETE** status.

![Nested Stacks Creation](00-02-create-3-nested-stack.png)

### Step 3: Retrieve Access Credentials

Once all stacks are **CREATE_COMPLETE**:

1. Select the main stack (`rds-pg-labs`)
2. Click the **Outputs** tab
3. Copy the following values:

| Key | Description |
|-----|-------------|
| `DBSecGroup` | Database Security Group ID |
| `LabVPC` | Lab VPC ID |
| `VSCodeSvrPassword` | Password for VSCode Server access |
| `VSCodeSvrURL` | CloudFront URL for browser-based VSCode |

![Stack Outputs](00-03-stack-output-complete.png)

### Step 4: Access Your Development Environment

1. Open the `VSCodeSvrURL` in your browser
2. Enter the `VSCodeSvrPassword` when prompted
3. You now have a fully configured development workspace

## Architecture Components

### Network Infrastructure
- **VPC**: Isolated network environment for your resources
- **Security Groups**: Controls inbound/outbound traffic to RDS and EC2 instances
- **CloudFront Distribution**: Secure HTTPS access to VSCode Server

### Database Infrastructure
- **RDS PostgreSQL**: Managed relational database instance
- **Database Security Group**: Controls database access
- **Parameter Groups**: Database configuration settings

### Development Environment
- **VSCode Server**: Browser-based IDE (not AWS Cloud9)
- **CloudFront URL**: Secure HTTPS endpoint
- **Pre-configured workspace**: Ready for AWS Glue, S3, and Athena development

## Key Takeaways

### 1. Requirements-First Mindset
As a Cloud Data Engineer, validating project requirements before provisioning infrastructure is essential to:
- **Control cloud usage costs** (unless unlimited budget)
- **Meet Service Level Agreements (SLAs)**
- **Align with Team Lead's architectural direction**
- **Maintain thorough documentation** for client escalations

### 2. Infrastructure as Code (IaC) Efficiency
- **Eliminates manual setup errors**
- **Provides reproducible environments**
- **Deploys complete infrastructure in ~10 minutes**
- **Version-controlled infrastructure definitions**

### 3. Lifecycle Monitoring and Readiness Verification
- **Track stack events** until all nested stacks reach CREATE_COMPLETE
- **Guarantees dependent resources** are fully initialized
- **Prevents race conditions** in downstream ETL jobs

### 4. Secure Access via CloudFormation Outputs
- **Centralized credential management**
- **Generated passwords** via stack outputs
- **CloudFront-served VSCode** instead of AWS Cloud9
- **Immediate access** to development workspace

## Cost Considerations

### Estimated Monthly Costs
- **RDS PostgreSQL** (db.t3.micro): ~$15-30/month
- **EC2 for VSCode Server** (t3.medium): ~$30-40/month
- **CloudFront**: Minimal (first 1TB free)
- **VPC & Networking**: Free tier eligible

**Total estimated cost**: $45-70/month for a development environment

### Cost Optimization Tips
- Delete the stack when not in use
- Use `CreateInstance: false` parameter to skip RDS creation for testing
- Schedule automatic stack deletion after hours
- Monitor AWS Cost Explorer regularly

## Troubleshooting

### Stack Creation Fails
- **Check IAM permissions**: Ensure you have CloudFormation, RDS, EC2, and VPC creation rights
- **Verify service quotas**: Ensure you haven't exceeded RDS or EC2 limits
- **Review CloudFormation Events**: Check the Events tab for specific error messages

### Cannot Access VSCode Server
- **Check CloudFront distribution**: Ensure it's deployed and enabled
- **Verify security groups**: Ensure proper inbound rules
- **Confirm password**: Copy-paste from Outputs tab (avoid manual typing)

### RDS Connection Issues
- **Security group rules**: Verify database security group allows traffic from VSCode instance
- **VPC configuration**: Ensure proper subnet and routing table setup
- **Database status**: Confirm RDS instance is in "Available" state

## Next Steps

After completing the prerequisites:

1. **[01-prepare-the-environment](../01-prepare-the-environment/)** - Configure the database and S3 bucket
2. **[02-query-using-amazon-athena-federated-query](../02-query-using-amazon-athena-federated-query/)** - Set up Athena federated queries
3. **[03-query-using-glue-athena-s3](../03-query-using-glue-athena-s3/)** - Build ETL pipelines with AWS Glue

## Additional Resources

- [AWS CloudFormation Documentation](https://docs.aws.amazon.com/cloudformation/)
- [AWS RDS PostgreSQL Guide](https://docs.aws.amazon.com/rds/postgresql/)
- [AWS CloudFront Documentation](https://docs.aws.amazon.com/cloudfront/)
- [Infrastructure as Code Best Practices](https://docs.aws.amazon.com/prescriptive-guidance/latest/patterns/infrastructure-as-code-best-practices.html)

---

**Note**: This setup creates resources in your AWS account that will incur charges. Remember to delete the CloudFormation stack when finished to avoid unnecessary costs.
