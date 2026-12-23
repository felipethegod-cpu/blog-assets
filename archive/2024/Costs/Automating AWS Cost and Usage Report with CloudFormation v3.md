
# Automating AWS Cost and Usage Report with CloudFormation
In this blog post, we'll explore how to automatically set up AWS Cost and Usage Report (CUR) using AWS CloudFormation. This includes creating an S3 bucket for storing your reports, configuring the CUR to export data in Parquet format, and setting up Athena and Glue for querying the data. By the end of this post, you'll have a comprehensive, automated solution for managing and analyzing your AWS cost and usage data.

![[cover-292020-aws-ip.jpg]]
## Pre-requisites

Before diving into the CloudFormation template, you'll need:

- An AWS account
- AWS CLI installed and configured
- Appropriate permissions to create AWS resources (S3, IAM, Athena, Glue, CUR)

## Project Structure

For this goal, we'll need to upload our stack yaml to a S3 bucket (if you already have one go to step 2), for these tasks we gona use AWS CLI.

In sequence, we'll run a CloudFormation stack that performs the following tasks:

1. Configure the Cost and Usage Report export
2. Create an Athena/Glue database

With the table done, we gona see an example of an Athena query for cost analysis.

In the end we shall have this simplified folder structure:

```
project_folder

│
├── cloudformation
│ ├── CURReport.yaml # CloudFormation template for CUR
│ ├── GlueDatabase.yaml # CloudFormation template for Glue database
│ ├── AthenaNamedQuery.yaml # CloudFormation template for Athena Named Query
│ ├── MasterTemplate.yaml # Main CloudFormation template referencing others
│
├── athena
│ ├── example_query.sql # Example SQL query for Athena
│
├── README.md
```

### Detailed Steps

#### 1. Create the S3 Bucket
Given that the bucket name must be unique, I put my Initials in the end of it, you need to change. Also, I am used to work in us-east-1 so I use this region

```bash
aws s3 mb s3://your-cur-reports-bucket-fg --region us-east-1
```

#### 2. Upload CloudFormation Templates to S3

I separeted the master stack by files, so to upload we need to run it recursively.

```bash
aws s3 cp cloudformation s3://your-cur-reports-bucket-fg/cloudformation/ --recursive --region us-east-1
```

#### 3. Configure the Cost and Usage Report

The processing of costs data is made daily by AWS. in this step you will need to wait 24 hours ( max) for your data to be available. Also, if you want to customize, or integrate with other services like redshift, you can adapt this yaml file ;)
##### `cloudformation/CURReport.yaml`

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
			AdditionalSchemaElements:
				- RESOURCES
			AdditionalArtifacts:
				- ATHENA
			RefreshClosedReports: true
			ReportVersioning: 'OVERWRITE_REPORT'
```

#### 4. Create an Athena/Glue Database

If you have a database, you can also skip this part. but remember to update the other files to reference correctly you database name.
##### `cloudformation/GlueDatabase.yaml`

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Resources:
	GlueDatabase:
		Type: 'AWS::Glue::Database'
		Properties:      
			CatalogId: !Ref AWS::AccountId
			DatabaseInput:
			Name: 'YourCURReport'
```

#### 5. Master Template

The master template references the other CloudFormation templates and set the hirarchy ( the table needs the database):

##### `cloudformation/MasterTemplate.yaml`

```yaml

AWSTemplateFormatVersion: '2010-09-09'
Resources:
  CURReportStack:
    Type: 'AWS::CloudFormation::Stack'
    Properties:
      TemplateURL: 'https://s3.us-east-1.amazonaws.com/your-cur-reports-bucket-fg/cloudformation/CURReport.yaml'

  GlueDatabaseStack:
    Type: 'AWS::CloudFormation::Stack'
    Properties:
      TemplateURL: 'https://s3.us-east-1.amazonaws.com/your-cur-reports-bucket-fg/cloudformation/GlueDatabase.yaml'
  
```

### Running the CloudFormation Stack

Finally, use AWS CLI to create the stack using the `MasterTemplate.yaml`:

```bash
aws cloudformation create-stack --stack-name your-cur-stack --template-body file://cloudformation/MasterTemplate.yaml --capabilities CAPABILITY_NAMED_IAM
```

Now your export are set up, but you dont have any data yet lol

See you tomorrow!


#### 6. Create an Athena Table 

In the next day, log into your account and open your s3 bucket, the file of yesterday will be there! 

In my case I could find it in : 
s3://your-cur-reports-bucket-fg/cur-reports/YourCURReport

Inside this folder, you will find a code to create the table in athena:
/20240601-20240701/YourCURReport-create-table.sql

This file must contains all the columns of the report. (You can also take a look into these folder, it have more jsons and metadata of the process)

Open your athena console, select the Database and run the query from the file. Next if you try to direct select the table, it'll return missing (Relax, it is expected to work in this way). You need to run a code to glue to search the newer partitions: 

```sql
msck repair table YourCURReport.your_c_u_r_report 
```


Now you can run your query and retrieve real data about your usage!!

##### `athena/example_query.sql`

```sql
SELECT
	line_item_usage_account_id,
	product_servicecode,
	product_product_name,
	SUM(line_item_blended_cost) as cost
FROM your_c_u_r_report
GROUP BY 
	line_item_usage_account_id, 
	product_servicecode, 
	product_product_name
ORDER BY cost DESC;
```

This query will group by account and service the costs, you can't do this in the console, because you can only group by 1 variable (and filter by the others). With a big environment, this grouping ability can show explicitly where your biggest sources of cost are. I suggest looking into few variables: service, usage type, region, usage type, unblended cost.
There are some query examples from aws
[Well-Architected Cost Optimization (workshops.aws)](https://catalog.workshops.aws/well-architected-cost-optimization/en-US/2-expenditure-and-usage-awareness/70-cost-and-usage-analysis-sql/cur-analysis)
## Conclusion
![[cover-292020-aws-ip.jpg]]
In this blog post, we've automated the setup of the AWS Cost and Usage Report using CloudFormation. By following these steps, you can efficiently track and manage your AWS costs. Feel free to expand this template to suit your specific requirements. If you have any troubles with the tutorial, try using the repo directly.

This case is interesting because in most situations, the business data is the most looked, but without the control over cloud costs, your IT may face several problems. applying a data drive approach to you IT challenges can be a strong tool.

Take care of the cost of this process, (storage and requests in S3, Bytes readed in Athena), so its a good measure to create transformations process that show your specific views, aligned with your business, and not look direct into this raw data.

In the next posts I will talk more about good practices, and the framework for cost reduction for your enviroment!
