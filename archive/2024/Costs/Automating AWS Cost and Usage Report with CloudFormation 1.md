# Automating AWS Cost and Usage Report with CloudFormation

#aws #cloudformation #athena #costmanagement

In this blog post, we'll explore how to automatically set up AWS Cost and Usage Report (CUR) using AWS CloudFormation. This includes creating an S3 bucket for storing your reports, configuring the CUR to export data in Parquet format, and setting up Athena and Glue for querying the data. By the end of this post, you'll have a comprehensive, automated solution for managing and analyzing your AWS cost and usage data.

## Pre-requisites

Before diving into the CloudFormation template, you'll need:

- An AWS account

- Appropriate permissions to create AWS resources (S3, IAM, Athena, Glue, CUR)

## Project Structure

We'll create a CloudFormation stack that performs the following tasks:

1. Create an S3 output bucket

2. Configure the Cost and Usage Report export

3. Create an Athena/Glue database

4. Create an Athena table

5. Provide an example of an Athena query for cost analysis

6. Create an IAM role/policy allowing the necessary permissions

All the code related to the CloudFormation template will be contained in separate YAML files for better modularity and maintainability. Here’s the suggested folder structure:

```

project_folder

│

├── cloudformation

│ ├── CURBucket.yaml # CloudFormation file for S3 bucket

│ ├── CURReport.yaml # CloudFormation file for CUR

│ ├── GlueDatabase.yaml # CloudFormation file for Glue database

│ ├── AthenaNamedQuery.yaml # CloudFormation file for Athena Named Query

│ ├── IAMRolePolicy.yaml # CloudFormation file for IAM role and policy

│ ├── MasterTemplate.yaml # Main CloudFormation template referencing others

│

├── athena

│ ├── example_query.sql # Example SQL query for Athena

```

### 1. Create the S3 Output Bucket

Start by creating an S3 bucket to store your Cost and Usage Reports.

```yaml

# cloudformation/CURBucket.yaml

AWSTemplateFormatVersion: '2010-09-09'

Resources:

CostAndUsageReportBucket:

Type: 'AWS::S3::Bucket'

Properties:

BucketName: 'your-cur-reports-bucket'

VersioningConfiguration:

Status: 'Enabled'

PublicAccessBlockConfiguration:

BlockPublicAcls: true

BlockPublicPolicy: true

IgnorePublicAcls: true

RestrictPublicBuckets: true

```

### 2. Create the Export Configuration

Next, configure the CUR to export data in Parquet format. AWS CUR supports the following compression types:

- **GZIP** (General-purpose compression)

- **ZIP** (Traditional zip compression)

- **Parquet** (Columnar storage format with inherent compression)

**Recommended Compression Type:**

- **Parquet**: This is highly efficient for both storage and querying performance, especially when using Athena.

```yaml

# cloudformation/CURReport.yaml

AWSTemplateFormatVersion: '2010-09-09'

Resources:

CostAndUsageReportDefinition:

Type: 'AWS::CUR::ReportDefinition'

Properties:

ReportName: 'YourCURReport'

TimeUnit: 'HOURLY'

Format: 'Parquet'

Compression: 'Parquet'

S3Bucket: !Ref 'CostAndUsageReportBucket'

S3Prefix: 'cur-reports/'

AdditionalSchemaElements:

- RESOURCES

AdditionalArtifacts:

- ATHENA

RefreshClosedReports: true

ReportVersioning: 'OVERWRITE_REPORT'

```

### 3. Athena/Glue Database

Create a Glue database that Athena will use for querying the S3 data.

```yaml

# cloudformation/GlueDatabase.yaml

AWSTemplateFormatVersion: '2010-09-09'

Resources:

GlueDatabase:

Type: 'AWS::Glue::Database'

Properties:

DatabaseInput:

Name: 'aws_cur_db'

```

### 4. Create Athena Table

Use an Athena start query to create a table for the CUR data.

```yaml

# cloudformation/AthenaNamedQuery.yaml

AWSTemplateFormatVersion: '2010-09-09'

Resources:

AthenaNamedQuery:

Type: "AWS::Athena::NamedQuery"

Properties:

Database: !Ref GlueDatabase

QueryString: >

CREATE EXTERNAL TABLE IF NOT EXISTS aws_cur_db.your_cur_table (

invoice_id string,

payer_account_id string,

linked_account_id string,

record_type string,

usage_start_date string,

usage_end_date string,

product_code string,

usage_type string,

operation string,

line_item_type string,

usage_amount double,

usage_quantity double,

unblended_rate double,

unblended_cost double,

resource_id string,

cost_category string,

availability_zone string,

region string,

currency_code string,

availability_zone_id string,

blended_rate double,

blended_cost double,

...

cost_category string

)

PARTITIONED BY (dt string)

ROW FORMAT SERDE 'org.apache.hadoop.hive.ql.io.parquet.serde.ParquetHiveSerDe'

STORED AS INPUTFORMAT 'org.apache.hadoop.hive.ql.io.parquet.MapredParquetInputFormat'

OUTPUTFORMAT 'org.apache.hadoop.hive.ql.io.parquet.MapredParquetOutputFormat'

LOCATION 's3://your-cur-reports-bucket/cur-reports/'

```

### 5. Example Athena Query

Here’s an example of a query you can use to group costs by service.

```sql

# athena/example_query.sql

SELECT

line_item_usage_account_id,

product_servicecode,

product_product_name,

SUM(line_item_blended_cost) as cost

FROM your_cur_table

GROUP BY line_item_usage_account_id, product_servicecode, product_product_name

ORDER BY cost DESC;

```

### 6. Create IAM Role and Policy

Create an IAM role and policy that allows necessary permissions for CUR, S3, Glue, and Athena.

```yaml

# cloudformation/IAMRolePolicy.yaml

AWSTemplateFormatVersion: '2010-09-09'

Resources:

CURIAMPolicy:

Type: "AWS::IAM::Policy"

Properties:

PolicyName: "CURAccessPolicy"

PolicyDocument:

Statement:

- Effect: "Allow"

Action:

- "cur:*"

- "s3:*"

- "glue:*"

- "athena:*"

Resource: "*"

Roles:

- Ref: "CURIAMRole"

CURIAMRole:

Type: 'AWS::IAM::Role'

Properties:

AssumeRolePolicyDocument:

Version: "2012-10-17"

Statement:

- Effect: "Allow"

Principal:

Service: "cur.amazonaws.com"

Action: "sts:AssumeRole"

```

### Master Template

This master template imports all other CloudFormation templates.

```yaml

# cloudformation/MasterTemplate.yaml

AWSTemplateFormatVersion: '2010-09-09'

Resources:

CURBucketStack:

Type: 'AWS::CloudFormation::Stack'

Properties:

TemplateURL: 'https://s3.amazonaws.com/your-bucket/cloudformation/CURBucket.yaml'

CURReportStack:

Type: 'AWS::CloudFormation::Stack'

Properties:

TemplateURL: 'https://s3.amazonaws.com/your-bucket/cloudformation/CURReport.yaml'

GlueDatabaseStack:

Type: 'AWS::CloudFormation::Stack'

Properties:

TemplateURL: 'https://s3.amazonaws.com/your-bucket/cloudformation/GlueDatabase.yaml'

AthenaNamedQueryStack:

Type: 'AWS::CloudFormation::Stack'

Properties:

TemplateURL: 'https://s3.amazonaws.com/your-bucket/cloudformation/AthenaNamedQuery.yaml'

IAMRolePolicyStack:

Type: 'AWS::CloudFormation::Stack'

Properties:

TemplateURL: 'https://s3.amazonaws.com/your-bucket/cloudformation/IAMRolePolicy.yaml'

```

### Running the CloudFormation Stack

You can now save your CloudFormation YAML configurations and deploy the master template using AWS CLI:

```bash

aws cloudformation create-stack --stack-name your-cur-stack --template-body file://cloudformation/MasterTemplate.yaml --capabilities CAPABILITY_NAMED_IAM

```

## Conclusion

In this blog post, we've automated the setup of the AWS Cost and Usage Report using CloudFormation. By following these steps, you can efficiently track and manage your AWS costs. Feel free to expand this template to suit your specific requirements.

Stay tuned for more detailed posts on analyzing your AWS cost data using the powerful combination of Athena and Glue!