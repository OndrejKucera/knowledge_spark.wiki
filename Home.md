* In Spark, there is build transformation **plan** first and then the transformations are applied.
* There is no performance difference between writing SQL queries or writing DataFrame code.
Note: Method Dataset.explain() - Prints the physical plan to the console for debugging purposes.

* SparkContext - represent the connection between a Spark cluster and one running Spark application

* The persist() stores and RDD as a deserialized object in memory