Structured API refer to operations on DataFrames, Datasets, and in Spark SQL. Most operations apply both batch and stream computation.

Spark has two notions of “structured” data structures: DataFrames and Datasets

**DataFrames and Datasets** are distributed tables with rows and columns. Columns have type information.

The plan specifies how to perform a series of transformations over DataFrame to generate the correct output.
When we perform an action on a DataFrame we instruct Spark to perform the actual transformations that represent that DataFrame.

Schema:
* One core concept that differentiates the Structured APIs from the lower level APIs.
* A schema defines the column names and types of a DataFrame.
* It can be defined by the data source or user can define it.

Distinct APIs within the In the Structured APIs
- **DataFrames** - untyped API, goes across languages. The 'untyped API' does have types but it only operates on Spark types at runtime.
- **Datasets** - typed API, only available to JVM based languages (Scala and Java). The “typed API” allows you to define your own types to represent each record in your dataset with “case classes or Java Beans” and types are checked at compile time.
- **Columns** - they can represent a simple type like an integer or string, complex types like an array or map, or a null value
- **Rows** - Row objects are the most general way of getting data into, and out of, Spark and are available in all languages. Each record in a DataFrame must be of Row type.
- **Spark Value Types** - 
- **Encoders** - Using Spark from Scala and Java allows you to define your own JVM types to use in place of Rows that consist of the above data types.

Spark Execution:
- Write DataFrame/Dataset/SQL Code
- If valid code, Spark converts this to a 'Logical Plan'
- Spark transforms this 'Logical Plan' into a 'Physical Plan'
- Spark then executes this 'Physical Plan' on the cluster

Logical Planning:
- user code into an unresolved logical plan
-

Physical Planning:
-
