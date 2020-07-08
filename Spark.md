

# Spark SQL   

#### Reading CSV files into a Spark dataframe
```
from pyspark.sql import SparkSession
spark = SparkSession.builder.getOrCreate()
data_path = '/MyPath/data'
file_path = os.path.join(data_path, 'location_temp.csv')
df1 = spark.read.format("csv").option("header", "true").load(file_path)
```
#### Reading JSON files  
```
json_df2_path = data_path + "/utilization.json"
df2 = spark.read.format("json").load(json_df2_path)  
```
