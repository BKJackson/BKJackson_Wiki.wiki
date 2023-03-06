![8 structures that power modern databases](https://github.com/BKJackson/BKJackson_Wiki/blob/master/modern_database_structures_2023.png)  
[Source](https://www.youtube.com/watch?v=W_v05d_2RTo)  

Skiplist: probabilistic data structure used to implement a sorted set, ex. Redis    
B-tree: balanced tree, where each node can have multiple children, data is stored in leaf nodes, used in MySQL, PostgreSQL, and Oracle  
Hash index: hash table, key-value pairs, allow for fast lookup, used in redis, MySQL, PostreSQL    
Inverted index: used to efficiently store and search documents, maps words to documents, used in elasticsearch   
SSTable: sorted string table, file-based data structure, highly compressed and efficient format   
Suffix tree: finds all instances of a search term in a large collection of documents   
LSM tree: secret sauce behind nosql, used in Cassandra, RocksDB, and levelDB  
R-tree: for spatial data, examples: PostGIS, mongoDB, elasticsearch  



#### Big Data Machine Learning Tools  
* See also [ML Pipelines & Stacks](https://github.com/BKJackson/BKJackson_Wiki/wiki/Machine-Learning-Pipelines-And-Stacks) page.  


#### Postgres  
[Postgress default settings for Mac OSX](https://postgresapp.com)  


[Everything a Data Scientist Should Know About Data Management](https://towardsdatascience.com/everything-a-data-scientist-should-know-about-data-management-6877788c6a42)  

#### Apache Spark
[Apache Spark Home](https://spark.apache.org) A fast and general engine for large-scale data processing   
[Spark SQL](https://spark.apache.org/sql/) Apache Spark's module for working with structured data  
[Spark Streaming](https://spark.apache.org/streaming/) Build scalable fault-tolerant streaming applications  
[MLib](https://spark.apache.org/mllib/) Apache Spark's scalable machine learning library  
[GraphX](https://spark.apache.org/graphx/) Apache Spark's API for graphs and graph-parallel computation  
[Spark RDD](https://spark.apache.org/docs/latest/api/scala/index.html#org.apache.spark.rdd.RDD) A Resilient Distributed Dataset (RDD), the basic abstraction in Spark.    
![ClouderaSpark2016](https://raw.githubusercontent.com/BKJackson/BKJackson_Wiki/master/clouderspark2016.jpeg)


**Spark Tutorials**
[Spark Python Tutorial Notebooks](https://github.com/jadianes/spark-py-notebooks) This is a collection of IPython notebook/Jupyter notebooks intended to train the reader on different Apache Spark concepts, from basic to advanced, by using the Python language.   
[Spark & Python: SQL & DataFrames Tutorial](https://www.codementor.io/spark/tutorial/python-spark-sql-dataframes)  
Code Project Apache Spark/Cassandra Tutorial Series:  
[Part 1 : Introduction to Apache Spark (general purpose grid computation engine)](http://www.codeproject.com/Articles/1023037/Introduction-to-Apache-Spark)  
[Part 2 : Installing Apache Cassandra](http://www.codeproject.com/Articles/1073158/Apache-Spark-Cassandra-of)  
[Part 3 : Saving/Retrieving data to/from Cassandra into/from Apache Spark](http://www.codeproject.com/Articles/1077934/Apache-Spark-Cassandra-of)    
[Docker Spark Notebook Demo](https://hub.docker.com/r/andypetrella/spark-notebook-demo/) Spark notebook demo by Andy Petrella  

**Spark Related Apps & Tools**
[Spark-config-gen](http://ehiggs.github.io/spark-config-gen/) Small web app for generating spark configuration parameters.  
[Salt library](http://unchartedsoftware.github.io/salt/) A library for creating interactive visualizations of massive datasets. Useful for geographic data visualization. Generate with Salt and visualize with Leaflet.        
[sparkpipe](http://unchartedsoftware.github.io/sparkpipe-core/) A modular, non-linear data pipeline framework for Apache Spark.     


#### Elasticsearch
Elasticsearch is an open source project built in Java that acts as a database and search engine for JSON documents. It is an alternative to traditional document stores. Along with Logstash and Kibana, it forms the ELK stack. Logstash is a document ingestion and transformation pipeline and Kibana is a visual front end service.  
[Elasticsearch at Yelp](http://engineeringblog.yelp.com/2015/10/elastalert-alerting-at-scale-with-elasticsearch.html) We decided to use Elasticsearch for indexing our logs for fast retrieval, powerful search tools and great visualizations.  With ELK, we are able to parse and ingest logs, store them, create dashboards for them, and perform full text search on them.   
[Scaling Elasticsearch to Hundreds of Developers](http://engineeringblog.yelp.com/2014/11/scaling-elasticsearch-to-hundreds-of-developers.html) Yelp uses Elasticsearch to rapidly prototype and launch new search applications.  
[Beginner's Guide to ElasticSearch](https://www.codementor.io/javascript/tutorial/getting-started-with-elasticsearch) JavaScript Tutorial  

#### SQL  
[Databases and SQL](http://swcarpentry.github.io/sql-novice-survey/) Tutorial by Software Carpentry. (~4 hour lesson plan)  
[Programming with SQL Databases](http://swcarpentry.github.io/sql-novice-survey/10-prog/) Tutorial on using Python with SQlite3 (~45 minutes)   
[Data Management with SQL](http://www.datacarpentry.org/sql-ecology-lesson/) Data Carpentry Tutorial w/4 lessons    
[Accessing SQLite Databases with Python & Pandas](http://www.datacarpentry.org/python-ecology-lesson/08-working-with-sql) Tutorial by Data Carpentry. Storing your data in an SQLite database can provide substantial performance improvements when reading/writing compared to CSV.      