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
