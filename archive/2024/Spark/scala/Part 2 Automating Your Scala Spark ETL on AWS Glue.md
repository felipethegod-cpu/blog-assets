# Automating Your Scala Spark ETL Process on AWS Glue with Infrastructure as Code

Welcome to the second part of our blog series! In part one, we demonstrated how to set up a Scala Spark ETL process on your local machine, reading a CSV from an S3 bucket, transforming it, and writing the result as a Parquet file to another S3 bucket. Now, we will automate this procedure using AWS Glue, leveraging Infrastructure as Code (IaC) with AWS CloudFormation.

### Goals

In this part, we'll achieve the following:

1. **Compile and Upload Your JAR**: Update the Scala code to be compatible with AWS Glue, compile it into a JAR file, and upload this JAR to an S3 bucket.

2. **CloudFormation Setup**: Use a CloudFormation template to create necessary resources such as S3 buckets, IAM roles, and the AWS Glue job.

3. **Scheduled Execution**: Configure the Glue job to run on a schedule, automating the data processing task.

### Prerequisites

Ensure you have:

1. **AWS Account**: An AWS account with permissions to manage Glue jobs, S3 buckets, and IAM roles.

2. **AWS CLI**: Installed and configured to interact with your AWS account.

3. **AWS CloudFormation Knowledge**: Basic understanding of CloudFormation to create and manage resources.

### Step 1: Set Up AWS Credentials

To interact with AWS services programmatically and via the CLI, you'll need to set up your AWS credentials.

#### Configure AWS CLI

If you haven't configured the AWS CLI yet, you can do so by running:

```sh

aws configure

```

You'll be prompted to enter your AWS Access Key ID, Secret Access Key, default region, and output format. These credentials can be obtained from the AWS Management Console under IAM > Users > [Your User] > Security credentials.

Alternatively, manually create a credentials file `~/.aws/credentials` with the following content:

```ini

[default]

aws_access_key_id = YOUR_AWS_ACCESS_KEY_ID

aws_secret_access_key = YOUR_AWS_SECRET_ACCESS_KEY

```

And a config file `~/.aws/config` with the following content:

```ini

[default]

region = YOUR_AWS_REGION

output = json

```

Replace `YOUR_AWS_ACCESS_KEY_ID`, `YOUR_AWS_SECRET_ACCESS_KEY`, and `YOUR_AWS_REGION` with your actual AWS credentials and desired region.

### Step 2: Update and Compile Your Scala Code

First, update your Scala code to be compatible with AWS Glue.

#### Update Scala Code (`WriteParquetGlue.scala`)

Create or update the `WriteParquetGlue.scala` file in your project:

```scala

package hello_spark_scala
import com.amazonaws.services.glue.GlueContext
import com.amazonaws.services.glue.util.Job
import org.apache.spark.sql.SparkSession
import org.apache.spark.sql.functions._
import org.apache.spark.SparkContext
object WriteParquetGlue {
def main(args: Array[String]): Unit = {
val spark: SparkSession = SparkSession.builder()
.appName("CSV to Parquet Converter on Glue")
.getOrCreate()
val glueContext: GlueContext = new GlueContext(new SparkContext())
val argsMap = args.map { arg =>
val Array(key, value) = arg.split("=")
key -> value
}.toMap
Job.init(argsMap("JOB_NAME"), glueContext, argsMap)
// Read CSV from S3 raw bucket
val inputFile = argsMap("INPUT_FILE")
val df = spark.read.option("header", "true").csv(inputFile)
// Perform Aggregation
val aggDf = df.groupBy("StudentID")
.agg(mean("GradeClass").alias("aggregatedmean"))
// Write to Parquet with Snappy compression in S3 curated bucket
val outputDir = argsMap("OUTPUT_DIR")
aggDf.write.option("compression", "snappy").parquet(outputDir)
Job.commit()
spark.stop()
}
}
```

Ensure the file is updated with placeholders for input and output paths.

#### Compile Your Scala Project

Navigate to your project directory and compile the Scala code using `sbt`:

```sh
sbt package
```

This will generate a JAR file in the `target/scala-2.12/` directory, named similarly to `sparketlproject_2.12-0.1.jar`.

### Step 3: Upload Your JAR File to S3

Use the AWS CLI to create the S3 bucket if it doesn't already exist and then upload the compiled JAR file to the bucket.

#### Create the Raw S3 Bucket (if it doesn't exist)

```sh
aws s3 mb s3://your-raw-bucket-name
```

Replace `your-raw-bucket-name` with the desired bucket name.

#### Upload the JAR File to S3

```sh
aws s3 cp target/scala-2.12/sparketlproject_2.12-0.1.jar s3://your-raw-bucket-name/path/to/jar/
```

### Step 4: Create AWS Glue Resources with CloudFormation

We'll automate the setup using a CloudFormation template. This template will create S3 buckets, an IAM role, an AWS Glue job, and a scheduled trigger.

#### CloudFormation Template

Create a YAML file named `glue-job-setup.yml` with the following content:

```yaml

AWSTemplateFormatVersion: '2010-09-09'

Resources:

RawBucket:

Type: 'AWS::S3::Bucket'

Properties:

BucketName: your-raw-bucket-name

CuratedBucket:

Type: 'AWS::S3::Bucket'

Properties:

BucketName: your-curated-bucket-name

GlueServiceRole:

Type: 'AWS::IAM::Role'

Properties:

AssumeRolePolicyDocument:

Version: '2012-10-17'

Statement:

- Effect: 'Allow'

Principal:

Service: 'glue.amazonaws.com'

Action: 'sts:AssumeRole'

Policies:

- PolicyName: 'GlueS3FullAccess'

PolicyDocument:

Version: '2012-10-17'

Statement:

- Effect: 'Allow'

Action:

- 's3:*'

Resource: 'arn:aws:s3:::*'

- PolicyName: 'GlueBasicRole'

PolicyDocument:

Version: '2012-10-17'

Statement:

- Effect: 'Allow'

Action:

- 'glue:*'

Resource: '*'

GlueJob:

Type: 'AWS::Glue::Job'

Properties:

Name: 'SparkETLJob'

Role: !GetAtt [GlueServiceRole, Arn]

Command:

Name: 'glueetl'

ScriptLocation: 's3://your-raw-bucket-name/path/to/jar/sparketlproject_2.12-0.1.jar'

PythonVersion: '3'

Arguments:

'--class': 'hello_spark_scala.WriteParquetGlue'

'--INPUT_FILE': 's3://your-raw-bucket-name/input/student.csv'

'--OUTPUT_DIR': 's3://your-curated-bucket-name/output/'

DefaultArguments:

'--class': 'hello_spark_scala.WriteParquetGlue'

'--INPUT_FILE': 's3://your-raw-bucket-name/input/student.csv'

'--OUTPUT_DIR': 's3://your-curated-bucket-name/output/'

ExecutionProperty:

MaxConcurrentRuns: 1

WorkerType: 'G.1X'

NumberOfWorkers: 2

GlueVersion: '2.0'

GlueTrigger:

Type: 'AWS::Glue::Trigger'

Properties:

Actions:

- JobName: !Ref GlueJob

Type: 'SCHEDULED'

Schedule: 'cron(0 0 * * ? *)' # Every day at midnight

Outputs:

GlueJobName:

Description: 'Name of the Glue Job'

Value: !Ref GlueJob

```

Replace `your-raw-bucket-name`, `your-curated-bucket-name`, and the `ScriptLocation` with your actual bucket names and path.

#### Deploying the CloudFormation Stack

Deploy the CloudFormation stack using the AWS CLI:

```sh

aws cloudformation create-stack --stack-name GlueETLStack --template-body file://glue-job-setup.yml --capabilities CAPABILITY_NAMED_IAM

```

### Step 5: Verify Your Setup

After deploying the CloudFormation stack, verify that all AWS Glue resources are correctly set up.

- **S3 Buckets**: Ensure that the raw and curated data buckets are created.

- **IAM Role**: Verify that the IAM role with necessary permissions is created.

- **AWS Glue Job**: Confirm that the Glue job is configured to use the JAR you uploaded to S3 and has the correct arguments set.

- **Trigger**: Check that the scheduled trigger is set up to run the Glue job daily.

### Explanation of CloudFormation Resources

1. **S3 Buckets (`RawBucket` and `CuratedBucket`)**:

- `RawBucket` stores the input CSV file.

- `CuratedBucket` stores the output Parquet file.

2. **IAM Role (`GlueServiceRole`)**:

- Grants AWS Glue permissions to interact with S3 and other AWS services necessary for the job.

- Includes policies for full S3 access and basic Glue operations.

3. **Glue Job (`GlueJob`)**:

- Defines an AWS Glue job that executes the Scala Spark ETL process.

- Points to the JAR file in the S3 bucket and specifies the entry class (`hello_spark_scala.WriteParquetGlue`) along with input and output parameters.

4. **Trigger (`GlueTrigger`)**:

- Schedules the Glue job to run daily at midnight using a cron expression.
# Deleting everything

To avoid unnecessary costs, use the following sequence of commands to delete all resources created during the setup:

(WARNING!) Be carefull every time you are deleting resources

```sh

aws cloudformation delete-stack --stack-name GlueETLStack # Delete the CloudFormation stack, including IAM roles, Glue jobs, and triggers

aws cloudformation wait stack-delete-complete --stack-name GlueETLStack # Wait for the stack deletion to complete

# Next, delete the objects in the S3 buckets if necessary:

aws s3 rm s3://your-raw-bucket-name --recursive # Delete objects in the raw bucket

aws s3 rm s3://your-curated-bucket-name --recursive # Delete objects in the curated bucket

# Finally, delete the S3 buckets:

aws s3 rb s3://your-raw-bucket-name # Remove the raw bucket (after it's empty)

aws s3 rb s3://your-curated-bucket-name # Remove the curated bucket (after it's empty)

```

### Summary

In this second part of our blog series, we've successfully automated the execution of our Scala Spark ETL process using AWS Glue and Infrastructure as Code with AWS CloudFormation. Here's a recap of what we've accomplished:

1. **Configured AWS CLI**: Set up AWS credentials to interact with AWS services programmatically.

2. **Updated and Compiled Code**: Adapted the Scala code for AWS Glue, compiled the project, and uploaded the JAR to S3.

3. **CloudFormation Template**: Created a CloudFormation template to set up the entire infrastructure required for our Glue job.

4. **Deployed Resources**: Deployed the template using the AWS CLI, setting up S3 buckets, IAM roles, a Glue job, and a scheduled trigger.

5. Cleaned your environment to avoid unnecessary costs

By leveraging AWS Glue and CloudFormation, we have automated and streamlined our data pipeline, ensuring a reliable, scalable, and maintainable solution.

Stay tuned for more insights into cloud-based ETL processes and advanced data engineering techniques! Happy data processing!