# Setting up a Scala and Spark ETL Process on Ubuntu: From CSV to Parquet

In today's world, efficient data processing is essential for making informed decisions. Apache Spark, in combination with Scala, provides a powerful framework for big data processing, enabling seamless extraction, transformation, and loading (ETL) processes. This guide will walk you through setting up an ETL process on an Ubuntu machine to convert a CSV file to an aggregated Parquet format using Snappy compression.

## Prerequisites

Before diving into the technical details, ensure that your Ubuntu machine is equipped with the following:

1. **Java Development Kit (JDK)**

2. **Scala**

3. **Apache Spark**

4. **SBT (Scala Build Tool)**

### Installing Java Development Kit

Spark requires Java to run. Use the following commands to install JDK 11:

```sh

sudo apt update

sudo apt install openjdk-11-jdk -y

java -version

```

### Installing Scala

Next, install Scala:

```sh

sudo apt install scala -y

scala -version

```

### Installing Apache Spark

To install Spark, download it and set it up:

```sh

wget https://archive.apache.org/dist/spark/spark-3.2.1/spark-3.2.1-bin-hadoop3.2.tgz

tar xvf spark-3.2.1-bin-hadoop3.2.tgz

sudo mv spark-3.2.1-bin-hadoop3.2 /opt/spark

# Set environment variables

echo "export SPARK_HOME=/opt/spark" >> ~/.bashrc

echo "export PATH=\$PATH:\$SPARK_HOME/bin" >> ~/.bashrc

source ~/.bashrc

```

### Installing SBT

Finally, install SBT:

```sh

echo "deb https://dl.bintray.com/sbt/debian /" | sudo tee -a /etc/apt/sources.list.d/sbt.list

sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 2EE0EA64E40A89B84B2DF73499E82A75642AC823

sudo apt-get update

sudo apt-get install sbt -y

```

### Alternative: Use Launchpad PPA for sbt

If you're still encountering issues, another reliable source for sbt is using the Launchpad PPA. Here's how you can add it:

```sh

echo "deb https://repo.scala-sbt.org/scalasbt/debian all main" | sudo tee /etc/apt/sources.list.d/sbt.list

echo "deb https://repo.scala-sbt.org/scalasbt/debian /" | sudo tee /etc/apt/sources.list.d/sbt_old.list

curl -sL "https://keyserver.ubuntu.com/pks/look?op=get&search=0x99E82A75642AC823" | sudo apt-key add

sudo apt-get update

sudo apt-get install sbt -y

```

With these prerequisites installed, you're ready to kickstart your ETL process.

## Setting Up the Spark Project Using sbt Template

Generate the project structure using the `sbt new` command:

```sh

sbt new scala/hello-world.g8

```

You'll be prompted to fill in a few details such as the name of your project. For our purposes, you might name it `spark-etl-project`.

After running the command, you should have a folder structure similar to the following:

```

spark-etl-project
│── build.sbt
├── project
│   └── build.properties
├── input
│   ├── student.csv
├── output
├── src
│   ├── main
│   │   └── scala
│   │       │── WriteParquet.scala
│   │       └── ReadParquet.scala
│   │       └── ReadParquetSql.scala
└── target
```

### Download the Input Data

Download and unzip the files into the `input` directory:

```sh
kaggle datasets download -d rabieelkharoua/students-performance-dataset
unzip students-performance-dataset.zip
```

### Configuring build.sbt

Edit the `build.sbt` file to include the necessary dependencies for Spark:

```scala
name := "SparkETLProject"
version := "0.1"
scalaVersion := "2.12.15"
libraryDependencies ++= Seq(
"org.apache.spark" %% "spark-core" % "3.2.1",
"org.apache.spark" %% "spark-sql" % "3.2.1"
)
```

### Writing the ETL Script

Update the `Main.scala` file located at `src/main/scala/Main.scala` to include the ETL logic. Also, rename it to `WriteParquet.scala`:

```scala

package hello_spark_scala
import org.apache.spark.sql.SparkSession
import org.apache.spark.sql.functions._
object WriteParquet {
def main(args: Array[String]): Unit = {
	val spark = SparkSession.builder()
	.appName("CSV to Parquet Converter")
	.master("local[*]")
	.getOrCreate()
	
	// Read CSV
	val inputFile = "input/student.csv"
	val df = spark.read.option("header", "true").csv(inputFile)
	// Perform Aggregation
	val aggDf = df.groupBy("StudentID")
	.agg(mean("GradeClass").alias("aggregatedmean"))
	// Write to Parquet with Snappy compression
	aggDf.write.option("compression", "snappy").parquet("output/student.parquet")
	
	spark.stop()
	}
}
```


### Running the ETL Process

Navigate to the root directory of your project and compile it using SBT:

```sh
sbt package
```

Now run your Spark application using `spark-submit`:

```sh

spark-submit --class hello_spark_scala.WriteParquet target/scala-2.12/sparketlproject_2.12-0.1.jar

```

The command is spark-submit --class project name .function target/scala-name and version come from build.

### What about reading back and querying with SQL?

Make a file `ReadParquet.scala` in order to read the Parquet files you've saved, and print it:

```scala

package hello_spark_scala
import org.apache.spark.sql.SparkSession

object ReadParquetSql {
    def main(args: Array[String]): Unit = {
    val spark = SparkSession.builder()
        .appName("Parquet Reader with SQL")
        .master("local[*]")
        .getOrCreate()
  
    // Read Parquet files
    val parquetFile = "output/student.parquet.snappy"
    val df = spark.read.parquet(parquetFile)
  
    // Create a temporary view
    df.createOrReplaceTempView("students")
  
    // Run SQL query
![[top_students.PNG]]    val resultDf = spark.sql("SELECT * FROM students order by 2 desc limit 10")
  
    // Show the content of the DataFrame
    resultDf.show()
  
    // Stop the Spark session
    spark.stop()
    }
}
```

After saving the changes, you'll always need to run this (to compile the updates):

```sh

sbt package

```

Then run:

```sh

spark-submit --class hello_spark_scala.ReadParquet target/scala-2.12/sparketlproject_2.12-0.1.jar

```

This will show you the mean of the top 10 students and then end the session.
![[top_students.PNG]]
### Summary

In this guide, you've successfully set up an ETL process on an Ubuntu machine using Scala and Apache Spark. Here’s a summary of the steps:

1. **Install Prerequisites**: Java, Scala, Spark, and SBT.
2. **Setup Project Structure**: Use the sbt template to create the project structure.
3. **Download Input Data**: Download the required CSV files.
4. **Configure build.sbt**: Add necessary dependencies.
5. **Write ETL Script**: Write Scala code to read CSV, perform aggregation, and save the output in Compressed Parquet format.
6. **Run ETL Process**: Compile and run the ETL process with Spark.
7. **Read Parquet Data**: Write and execute a Scala script to read the Parquet files and display the data.

By following these steps, you have effectively utilized Spark and Scala to perform an efficient ETL process, harnessing the power of big data processing on your Ubuntu machine. Happy data engineering!