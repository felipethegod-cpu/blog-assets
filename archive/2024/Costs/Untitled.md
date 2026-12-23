# ![[results_CUR_Athena.PNG]]

In this blog post, we'll explore how to set up AWS Cost and Usage Report (CUR) automatically using AWS CloudFormation. This includes creating an S3 bucket for storing your reports, configuring the CUR to export data in Parquet format, and setting up Athena and Glue for querying the data. By the end of this post, you'll have a comprehensive, automated solution for managing and analyzing your AWS cost and usage data.

![[cover-292020-aws-ip.jpg]]
## Prerequisites

Before diving into the CloudFormation template, you'll need:

- An AWS account
- AWS CLI installed and configured
- Appropriate permissions to create AWS resources (S3, IAM, Athena, Glue, CUR)

## Project Structure

To achieve our goal, we'll run a CloudFormation stack locally using a single YAML file. This stack will perform the following tasks:

1. Configure the Cost and Usage Report export
2. Create an Athena/Glue database

Once the table is created, we'll see an example of an Athena query for cost analysis.

By the end of this process, we will have a simplified folder structure:

```
project_folder
│
├── cloudformation
│ ├── MasterTemplate.yaml # Combined CloudFormation template
│
├── athena
│ ├── YourCURReport-create-table.sql # The query created by aws
│ ├── example_query.sql # Example SQL query for Athena
│
├── README.md
```

### Detailed Steps

#### 1. Create the S3 Bucket

Given that the bucket name must be unique, I added my initials at the end. You will need to change this. I usually work in us-east-1 so I use this region:

```bash
aws s3 mb s3://your-cur-reports-bucket-fg --region us-east-1
```

#### 3. Configure the Cost and Usage Report

In this session we gonna create with cloudformation the Cost and Usage CUR report and the athena database to integrate it into a SQL queryable env. If you want to customize or integrate with other services like Redshift, you can adapt this YAML file.

If you have an existing database, you can skip the second part of the yaml related to Glue/Athena but remember to update any references correctly.

##### `cloudformation/MasterTemplate.yaml`

```yaml

AWSTemplateFormatVersion: '2010-09-09'
Resources:
  CostAndUsageReportDefinition:
    Type: 'AWS::CUR::ReportDefinition'
    Properties:
      ReportName: 'YourCURReport'
      TimeUnit: 'HOURLY'
      Format: 'Parquet'
      Compression: 'Parquet'
      S3Bucket: 'your-cur-reports-bucket-fg'
      S3Prefix: 'cur-reports/'
      S3Region: 'us-east-1'
      AdditionalSchemaElements:
        - RESOURCES
      AdditionalArtifacts:
        - ATHENA
      RefreshClosedReports: true
      ReportVersioning: 'OVERWRITE_REPORT'
 
  GlueDatabase:
    Type: 'AWS::Glue::Database'
    Properties:
      CatalogId: !Ref AWS::AccountId
      DatabaseInput:
        Name: 'yourcurreport'
```

### Running the CloudFormation Stack

Use AWS CLI to create the stack using `MasterTemplate.yaml`:

```bash
aws cloudformation create-stack --stack-name your-cur-stack --template-body file://cloudformation/MasterTemplate.yaml --capabilities CAPABILITY_NAMED_IAM
```

AWS processes cost data daily. In this step, you will need to wait up to 24 hours for your data to be available. If you want to create the table with my query, you can, but it'll be empty.

### Create an Athena Table

The next day, log into your account and open your S3 bucket. The files from yesterday will be there!

For instance, you might find it in `s3://your-cur-reports-bucket-fg/cur-reports/YourCURReport`
Inside this folder, you will also find a SQL file to create the table in Athena:

/YYYYMMDD-YYYYMMDD/YourCURReport-create-table.sql

This file contains all the columns of the report. Open your Athena console, select the database, and run the query from the file. Initially, if you try to directly select the table, it might return as missing. (Relax, This is expected behavior.) You need to run a command to ask Glue to search the newer partitions¹:

```sql
msck repair table yourcurreport.YourCURReport
```

Now you can run your query and retrieve real data about your usage!

##### `athena/example_query.sql`

```sql

SELECT

  line_item_usage_account_id,

  product_servicecode,

  product_product_name,

  SUM(line_item_blended_cost) as cost

FROM yourcurreport.your_cur_table

GROUP BY line_item_usage_account_id, product_servicecode, product_product_name

ORDER BY cost DESC;

```

This query will group costs by account and service. You can't do this in the console because it allows grouping by only one variable (and filtering by the others). In a large environment, this grouping capability can clearly show where your biggest sources of cost are. I suggest looking into a few variables: service, usage type, region, unblended cost. There are some query examples from AWS [Well-Architected Cost Optimization](https://catalog.workshops.aws/well-architected-cost-optimization/en-US/2-expenditure-and-usage-awareness/70-cost-and-usage-analysis-sql/cur-analysis).

¹You can configure a crawler in glue to keep updating its partitions, but it will generate costs
## Conclusion

![[cover-292020-aws-ip.jpg]]

In this blog post, we've automated the setup of the AWS Cost and Usage Report using a single CloudFormation template executed locally. By following these steps, you can efficiently track and manage your AWS costs. Feel free to expand this template to suit your specific requirements. If you encounter any issues with the tutorial, consider using the repo directly.

This case is interesting because, in most situations, business data is the primary focus. However, without control over cloud costs, your IT department may face significant challenges. Applying a data-driven approach to your IT challenges can be a powerful tool.

Be mindful of the costs associated with this process (storage and requests in S3, bytes read in Athena), so it's a good idea to create transformation processes that provide views aligned with your business needs, rather than looking directly into raw data.

In future posts, I will discuss good practices and frameworks for cost reduction in your environment!