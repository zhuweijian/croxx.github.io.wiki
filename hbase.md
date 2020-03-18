
[https://hbase.apache.org/book.html](https://hbase.apache.org/book.html)

* 大表（billions of rows X millions of columns）
* 命令行：# hbase shell


* **table**:
* **row**:  row key唯一标识一行，按row key 字母顺序存储。region用row key 的（start，end）范围表示。
* **column family**： 同一列簇具有一组相同的存储属性，如是否cache、压缩。所有行具有相同的cf；cf必须在表创建前定义好；cf必须时可以打印的字符
* **column qualifier（column）**：不用事先定义好列，不同的行的列可以不一样。可以在写入数据的时候定义column；任意byte。column不存储在元数据里面，获取所有列的唯一办法是：遍历所有行的列。
* **cell**：(row,column,timestamp)坐标定位的单元格
* **timestamp**：代表版本，默认保留3个版本。每个cf可以设置保留多少个版本

***
设计原则

* row key、cf、column、value 等都按byte[]类型处理，hbase的所有东西都按byte[]类型存储，没有类型。
* 在row级别保证原子性。多行之间没有原子性，因此没有多行的事务
* column family


***
操作：
* **顺序**：All data model operations HBase return data in sorted order. First by row, then by ColumnFamily, followed by column qualifier, and finally timestamp (sorted in reverse, so newest records are returned first).


***

**理解hbase存储**：[Understanding HBase and BigTable](https://dzone.com/articles/understanding-hbase-and-bigtab)
* A Bigtable is a sparse, distributed, persistent multidimensional sorted map.
* The map is indexed by a row key, column key, and a timestamp; each value in the map is an uninterpreted array of bytes.

* [ Introduction to Basic Schema Design](http://0b4af6cdc2f0c5998459-c0245c5c937c5dedcca3f1764ecc9b2f.r43.cf2.rackcdn.com/9353-login1210_khurana.pdf)

***





