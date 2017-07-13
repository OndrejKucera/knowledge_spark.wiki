.... spark notes ... The main source for these notes is [Spark: The Definitive Guide](http://shop.oreilly.com/product/0636920034957.do)

## Introduction
* The first stable version of [Apache Spark](https://spark.apache.org/) was released in May 2014
* Spark is primarily written in Scala
* The Scala, Java, Python, R (and SQL) can be used to use Spark
* Spark is a framework for managing and coordinating the resources of a cluster for the goal to process a huge amount of data. 
* Spark has two API - The Unstructured and Structured
* The **Unstructured** API is lower level API, includes RDD, Accumulators and Broadcast variables. It is for work with raw Java objects
* The **Structured** API includes DataFrames, Datasets, Spark SQL. Is the interface that most users should use. It has some optimization work with structured data
* Spark organizes computation into two categories - **transformations** and **actions**.
* Core Spark data structures are **immutable**
* There are Spark Core, MLlib,  GraphX and SparkR
* Spark console `./bin/spark-shell`

### Basic architecture
* Cluster - group of machines
* Spark architecture consists of **driver** process and **executors** processes
* **Driver** process runs on Driver node and maintains information about Spark app, responses user's program, analyzing, distributing and scheduling work for executors. It is essential part of Spark
* **Executor** is responsible for executing code and reporting the state back to driver
* **Cluster Manager** controls physical machines and allocate resources to Spark application (i.e. Mesos, YARN, standalone)
* Spark has also **local mode**. Processes run on local machine instead of cluster -> it is the easiest way to run Spark

* **SparkSession** - It is the entrance point to execute code in Spark
* **DataFrame** - It is a table of data with rows and columns. It has **schema** that represents the name of a column. DataFrame has zero or more partitions. When the DataFrame is created the transformation is performed.
* **Partition** -  It is a collection of rows that sit on one physical machine in our cluster.

### Transformations
*
