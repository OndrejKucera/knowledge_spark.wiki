.... spark notes ... The main source for these notes is [Spark: The Definitive Guide](http://shop.oreilly.com/product/0636920034957.do)

**Spark** is a distributed programming model where the user specifies [transformations](https://github.com/OndrejKucera/spark_knowledge/wiki/Transformations), which build up a [directed-acyclic-graph]() of instructions, and [actions](), which begin the process of executing that graph of instructions, as a single job, by breaking it down into stages and tasks to execute across the cluster. (note: quite complicated right :D )

It is more than computing model but an ecosystem of a variety of packages, libraries, and systems built on top of the Core of Spark.

## Introduction
* Spark is primarily written in Scala and can be used also with Java, Python, R (and SQL).
* The first stable version of [Apache Spark](https://spark.apache.org/) was released in May 2014
* Spark is a framework for managing and coordinating the resources of a cluster for the goal to process a huge amount of data.
* Spark has two API - The Unstructured and Structured
* Spark has several core abstractions: [Datasets](), [DataFrames](), [SQL Tables](), and [Resilient Distributed Datasets]() (RDDs). These abstractions all represent distributed collections of data however they have different interfaces for working with that data.
* The **Unstructured** API is lower level API, includes **RDD**, **Accumulators** and **Broadcast variables**. It is mainly for manipulation of raw Java objects.
* The **Structured** API includes **DataFrames**, **Datasets**, **Spark SQL**. Is the interface that most users should use. It does some optimization work with structured data. It organizes data into the table.
* Spark organizes computation into two categories - **transformations** and **actions**.
* Core Spark data structures are **immutable**.
* Spark console - `./bin/spark-shell`

### Spark components
Outside of Spark Core, there are other components: SparkSQL, MLlib, Spark Streaming, GraphX.
* **SparkSQL**:
* **MLlib**:
* **Spark Streaming**:
* **GraphX**:


### Basic architecture
* Cluster - a group of machines
* Spark application - consists of **driver process** and **executors processes**.
* **Driver process** - runs on **Driver node** and maintains information about Spark app, responses user's program, analyzing, distributing and scheduling work for executors. It is an essential part of Spark (the heart of a spark app).
* **Executor** - is responsible for executing code and reporting the state back to the driver.
* **Cluster Manager** - controls physical machines and allocate resources to Spark application. Spark supports three cluster managers: Standalone Cluster Manager, Apache Mesos, and Hadoop YARN. Thanks to that, there can be multiple Spark applications running at same time. If you use the Standalone Cluster Manager then installing Spark on each node of the cluster is required.
* Spark can also run in **local mode**. Processes run on local machine instead of a cluster -> it is the easiest way to run Spark.
* **SparkSession** - It is the entrance point to execute code in Spark.
* **[DataFrame](https://github.com/OndrejKucera/spark_knowledge/wiki/DataFrames)** - It is a table of data with rows and columns that are defined by a schema. DataFrame has zero or more partitions (data can be on more computers). When the DataFrame is created the transformation is performed.
* **Partition** -  It is a collection of rows that sit on one physical machine in the cluster. Spark will operate on each partition in parallel unless an operation calls for a shuffle, where multiple partitions need to share data.
  * The **partitioning scheme** defines how that is broken up, this can be set to be based on values in a certain column or non-deterministically.

### Transformations
* Core structures are immutable (cannot be changed). If you want to create a new data structure (DataFrame), you have to create set of instructions. They are called transformations.
* DataFrame **transformations do not trigger Spark** to execute your code, they are lazily evaluated.
* Lazy evaluation - Spark waits until the very last moment to execute your transformations.
* In Spark, there is build transformation **plan** first and then the transformations are applied.

### Actions
* Actions trigger computation.
* i.e. compute a result of series of the transformation. The simplest one is _count_
* Three types of actions:
  * for viewing data in the console
  * to collect data to native objects
  * for writing data to output source

### Spark UI
* You can monitor the progress of their job through the Spark UI that is available at http://localhost:4040 if you run in local mode or at the driver node.

### Data Flow

### DataFrames and SQL
* There is no performance difference between writing SQL queries or writing DataFrame code.


Note: Method Dataset.explain() - Prints the physical plan to the console for debugging purposes.
