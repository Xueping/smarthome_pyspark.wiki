Smarthome is a project to analyze and model air conditioning data collected from third party, and then to provide personalized prediction about temperature, mode, wind speed and wind direction.

#Spark Configure

##1.Download Spark
User can download lastest or old version from apache spark official website.
http://spark.apache.org/downloads.html

##2.Set up defauld Driver Memory
1. Add or create a file named "spark-defaults.conf" in $SPARK_HOME/conf/.
1. Add a line "spark.driver.memory                300g"
1. This conf can avoid generating exception like "java.lang.OutOfMemoryError: unable to create new native thread".

##3.Submit Job to Spark
1. Master node configure
 * Execute “spark-shell”, “pyspark” in command line.
 * Run a built-in Classification algorithm.
1. Yarn configure
 * Submit spark job to Spark, e.g.: “spark-submit”.
 * The master config is “ --master yarn”.
 * Note: if giving "–master" configure in spark context in your algorihtm, this configure would not work. If you want to set up "–master" config automatically, you should leave it empty and set the config in command line.
1. Number of work nodes
 * The config of total number of YARN containers is “--num-executors 3”.
1. Cores on work nodes
 * The config of number of processor cores to allocate on each executor is “--executor-cores 16”.
1. Memory on work nodes
 * The master config is “—executor-memory 5g”.
1. Check history of spark jobs
 * History Link.
