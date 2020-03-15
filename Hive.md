# Hive 提供特性
* Tools to enable easy access to data via SQL, thus enabling data warehousing tasks such as extract/transform/load (ETL), reporting, and data analysis.
* A mechanism to impose structure on a variety of data formats
* Access to files stored either directly in Apache HDFS™ or in other data storage systems such as Apache HBase™ 
* Query execution via Apache Tez™, Apache Spark™, or MapReduce
* Procedural language with HPL-SQL
* Sub-second query retrieval via Hive LLAP, Apache YARN and Apache Slider.

Hive不擅长online transaction processing (OLTP)，擅长ETL（）
Hive is not designed for online transaction processing (OLTP) workloads. It is best used for traditional data warehousing tasks.
* 组件
* * **HCatalog** 表和存储管理层is a table and storage management layer for Hadoop that enables users with different data processing tools — including Pig and MapReduce — to more easily read and write data on the grid.
* * **WebHCat** Hcatelog的http接口服务

* 数据单元
* * **数据库** 
* * **表** 
* * **分区（partitions）** ：每个表有一个或多个列作为分区的key。分区键和数据内容的逻辑关系需要用户去处理，eg：分区下（/user/hive/warehouse/mytable/y=2015/m=12/d=02）分区下的文件内容不一定是2015.12.02的数据，需要用户去维护这个逻辑。
* * **桶（buckets/clusters）** ：只能有一列作为作为桶的key，通过key的hash值分到不同的桶内。
* * **举例**： CREATE TABLE mytable ( name string,city string,employee_id int ) PARTITIONED BY (year STRING, month STRING, day STRING) CLUSTERED BY (employee_id) INTO 4 BUCKETS。  Hive会将数据保存为如下的文件夹：/user/hive/warehouse/mytable/y=2015/m=12/d=02， 每个分区下（/user/hive/warehouse/mytable/y=2015/m=12/d=02）有4个文件（分为4个桶），类似这样的：attempt_201005221636_0016_r_000000_0、attempt_201005221636_0016_r-000001_0、attempt_201005221636_0016_r_000002_0、attempt_201005221636_0016_r_000003_0 。

* 数据类型
* * **基础数据类型** ：整型、浮点、布尔、字符串、日期、dicimal、二进制
* * **复杂数据类型** ：structed、map、数组


todo： [https://cwiki.apache.org/confluence/display/Hive](https://cwiki.apache.org/confluence/display/Hive)
