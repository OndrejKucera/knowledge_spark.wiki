Creation of DataFrame
 * from files (scv,...)
 * from Row

val myManualSchema = new StructType(Array(
  new StructField("col1", StringType, true),
  new StructField("col2", LongType, false),
))
val myRows = Seq(Row("Hello", 1L))
val myRDD = spark.sparkContext.parallelize(myRows)
val myDf = spark.createDataFrame(myRDD, myManualSchema)

** Select & selectExpr
  * equivalent of SQL queries on a table of data.
  * _df.select("column_name")_ same as _SELECT column_name FROM df_
