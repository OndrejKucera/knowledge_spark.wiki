Strutured API refer to operations on DataFrames, Datasets, and in Spark SQL. Most operation apply both batch and stream computation.

Spark has two notions of “structured” data structures: DataFrames and Datasets

DataFrames and Datasets are (distributed) tables with rows and columns.

When we perform an action on a DataFrame we instruct Spark to perform the actual transformations that represent that DataFrame

* Schema: One core concept that differentiates the Structured APIs from the lower level APIs