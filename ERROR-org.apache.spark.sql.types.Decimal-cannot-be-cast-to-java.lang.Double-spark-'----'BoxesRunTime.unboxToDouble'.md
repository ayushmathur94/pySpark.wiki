Faced this error in pyspark code where I was extracting data from a hive external table to a dataframe using spark.sql(select ...) query 
Job was failing with error org.apache.spark.sql.types.Decimal cannot be cast to java.lang.Double spark '  'BoxesRunTime.unboxToDouble'

My Initial attempts was to that I defined a specific schema using StructType , but still was getting the same error. <br>
2nd attempt was that I casted all the columns of the query to String so that no conversion of decimal to double take place. But to my surprise , the error was still there.

the  df.printSchema() was giving the schema that i defined  / or all string in second case.

so what could be the problem then ?
 

<b>Solution of this is : </b> <br>
set a config for spark sql with hive ie: 
<pre>
 .config("spark.sql.hive.convertMetastoreOrc", "false")

</pre> 

eg: 
<pre>
spark = SparkSession.builder.appName("MyApp") \
    .config("spark.sql.hive.convertMetastoreOrc", "false") \
    .enableHiveSupport() \
    .getOrCreate()
</pre>