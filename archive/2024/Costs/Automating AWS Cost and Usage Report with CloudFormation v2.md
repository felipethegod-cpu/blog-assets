#aws #cloudformation #athena #costmanagement

In this blog post, we'll explore how to automatically set up AWS Cost and Usage Report (CUR) using AWS CloudFormation. This includes creating an S3 bucket for storing your reports, configuring the CUR to export data in Parquet format, and setting up Athena and Glue for querying the data. By the end of this post, you'll have a comprehensive, automated solution for managing and analyzing your AWS cost and usage data.

## Pre-requisites

Before diving into the CloudFormation template, you'll need:

- An AWS account

- AWS CLI installed and configured

- Appropriate permissions to create AWS resources (S3, IAM, Athena, Glue, CUR)

## Project Structure

We'll create a CloudFormation stack that performs the following tasks:

1. Create an S3 bucket via AWS CLI

2. Upload CloudFormation templates to the S3 bucket

3. Configure the Cost and Usage Report export

4. Create an Athena/Glue database

5. Create an Athena table

6. Provide an example of an Athena query for cost analysis

7. Create an IAM role/policy allowing the necessary permissions

Here’s the simplified folder structure:

```

project_folder

│

├── cloudformation

│ ├── CURReport.yaml # CloudFormation template for CUR

│ ├── GlueDatabase.yaml # CloudFormation template for Glue database

│ ├── AthenaNamedQuery.yaml # CloudFormation template for Athena Named Query

│ ├── IAMRolePolicy.yaml # CloudFormation template for IAM role and policy

│ ├── MasterTemplate.yaml # Main CloudFormation template referencing others

│

├── athena

│ ├── example_query.sql # Example SQL query for Athena

│

├── README.md

```

### Detailed Steps

### 1. Create the S3 Bucket

Start by creating an S3 bucket where your CloudFormation templates and CUR reports will be stored:

```bash

aws s3 mb s3://your-cur-reports-bucket-fg --region us-east-1

```

### 2. Upload CloudFormation Templates to S3

Next, upload the CloudFormation templates to the S3 bucket:

```bash

aws s3 cp cloudformation s3://your-cur-reports-bucket-fg/cloudformation/ --recursive --region us-east-1

```

### 3. Configure the Cost and Usage Report

#### `cloudformation/CURReport.yaml`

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

### 4. Create an Athena/Glue Database

#### `cloudformation/GlueDatabase.yaml`

```yaml

AWSTemplateFormatVersion: '2010-09-09'

Resources:

GlueDatabase:

Type: 'AWS::Glue::Database'

Properties:

DatabaseInput:

Name: 'aws_cur_db'

```

### 5. Create an Athena Table

#### `cloudformation/AthenaNamedQuery.yaml`

```yaml

AWSTemplateFormatVersion: '2010-09-09'

Resources:

AthenaNamedQuery:

Type: 'AWS::Athena::NamedQuery'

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

LOCATION 's3://your-cur-reports-bucket-fg/cur-reports/'

```

### 6. Example Athena Query

Create a file with an example Athena query:

#### `athena/example_query.sql`

```sql

SELECT

line_item_usage_account_id,

product_servicecode,

product_product_name,

SUM(line_item_blended_cost) as cost

FROM your_cur_table

GROUP BY line_item_usage_account_id, product_servicecode, product_product_name

ORDER BY cost DESC;

```

### 7. Create IAM Role and Policy

#### `cloudformation/IAMRolePolicy.yaml`

```yaml

AWSTemplateFormatVersion: '2010-09-09'

Resources:

CURIAMPolicy:

Type: 'AWS::IAM::Policy'

Properties:

PolicyName: 'CURAccessPolicy'

PolicyDocument:

Statement:

- Effect: 'Allow'

Action:

- 'cur:*'

- 's3:*'

- 'glue:*'

- 'athena:*'

Resource: '*'

Roles:

- Ref: CURIAMRole

CURIAMRole:

Type: 'AWS::IAM::Role'

Properties:

AssumeRolePolicyDocument:

Version: '2012-10-17'

Statement:

- Effect: 'Allow'

Principal:

Service: 'cur.amazonaws.com'

Action: 'sts:AssumeRole'

```

### 8. Master Template

The master template references other CloudFormation templates and ensures dependencies are respected:

#### `cloudformation/MasterTemplate.yaml`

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

DependsOn: CURReportStack

AthenaNamedQueryStack:

Type: 'AWS::CloudFormation::Stack'

Properties:

TemplateURL: 'https://s3.us-east-1.amazonaws.com/your-cur-reports-bucket-fg/cloudformation/AthenaNamedQuery.yaml'

DependsOn:

- CURReportStack

- GlueDatabaseStack

IAMRolePolicyStack:

Type: 'AWS::CloudFormation::Stack'

Properties:

TemplateURL: 'https://s3.us-east-1.amazonaws.com/your-cur-reports-bucket-fg/cloudformation/IAMRolePolicy.yaml'

DependsOn: CURReportStack

```

### Running the CloudFormation Stack

Finally, use AWS CLI to create the stack using the `MasterTemplate.yaml`:

```bash

aws cloudformation create-stack --stack-name your-cur-stack --template-body file://cloudformation/MasterTemplate.yaml --capabilities CAPABILITY_NAMED_IAM

```

## Conclusion

In this blog post, we've automated the setup of the AWS Cost and Usage Report using CloudFormation. By following these steps, you can efficiently track and manage your AWS costs. Feel free to expand this template to suit your specific requirements.

Stay tuned for more detailed posts on analyzing your AWS cost data using the powerful combination of Athena and Glue!

## Full `README.md`

```markdown

# AWS Cost and Usage Report Automation with CloudFormation

## Introduction

This project automates the setup of the AWS Cost and Usage Report (CUR) using AWS CloudFormation. The stack creates an S3 bucket for storing the reports, configures CUR to export data in Parquet format, and sets up AWS Glue and Athena for querying the data.

With this setup, you can efficiently track and manage your AWS costs, utilizing services like S3, Glue, Athena, and IAM.

## Folder Structure

```

project_folder

│

├── cloudformation

│ ├── CURReport.yaml # CloudFormation template for CUR

│ ├── GlueDatabase.yaml # CloudFormation template for Glue database

│ ├── AthenaNamedQuery.yaml # CloudFormation template for Athena Named Query

│ ├── IAMRolePolicy.yaml # CloudFormation template for IAM role and policy

│ ├── MasterTemplate.yaml # Main CloudFormation template referencing others

│

├── athena

│ ├── example_query.sql # Example SQL query for Athena

│

├── README.md

```

## Pre-requisites

Before you start, ensure you have:

- An AWS account

- AWS CLI installed and configured

- Appropriate permissions to create AWS resources (S3, IAM, Athena, Glue, CUR)

## Deployment Steps

### 1. Create an S3 Bucket

First, create an S3 bucket where your CloudFormation templates and CUR reports will be stored:

```bash

aws s3 mb s3://your-cur-reports-bucket-fg --region us-east-1

```

### 2. Upload CloudFormation Templates to S3

Upload the CloudFormation templates to the S3 bucket:

```bash

aws s3 cp cloudformation s3://your-cur-reports-bucket-fg/cloudformation/ --recursive --region us-east-1

```

### 3. Update `MasterTemplate.yaml`

Ensure the `TemplateURL` fields in `cloudformation/MasterTemplate.yaml` point to the right S3 locations where you uploaded the templates.

### 4. Deploy CloudFormation Stack

Use AWS CLI to deploy the master template:

```bash

aws cloudformation create-stack --stack-name your-cur-stack --template-body file://cloudformation/MasterTemplate.yaml --capabilities CAPABILITY_NAMED_IAM

```

## Conclusion

This project automates the setup of the AWS Cost and Usage Report, making it easy to manage and analyze your AWS expenses. By leveraging CloudFormation, you ensure that your infrastructure is created in a repeatable and reliable manner.

For any further customization, feel free to modify the individual CloudFormation templates and re-deploy as needed.

## Contributing

Please fork the repository and create pull requests for any improvements or bug fixes.

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.

```

Follow these steps to automate AWS Cost and Usage Report setup using CloudFormation. Happy coding!