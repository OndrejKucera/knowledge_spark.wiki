Structured API refer to operations on DataFrames, Datasets, and in Spark SQL. Most operations apply both batch and stream computation.

Spark has two notions of “structured” data structures: DataFrames and Datasets

DataFrames and Datasets are (distributed) tables with rows and columns.

When we perform an action on a DataFrame we instruct Spark to perform the actual transformations that represent that DataFrame

## Schema:
* One core concept that differentiates the Structured APIs from the lower level APIs.
* A schema defines the column names and types of a DataFrame.
* It can be defined by the data source or user can define it.

Distinct APIs within the In the Structured APIs
- DataFrames - untyped API, goes across languages
- Dataset

Note: Method Dataset.explain() - Prints the physical plan to the console for debugging purposes.