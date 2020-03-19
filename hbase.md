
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
* schema设计
* * 不支持join操作
* * google bigtable
* * * 每个表只有一个索引（即行键）。 没有二级索引。
* * * 行按行键的字典顺序排列，即从最低字节字符串到最高字节字符串。行键以 big-endian（或网络）字节顺序排列，这是字母顺序的二进制版本。
列按列族分组，并在列族中按字典顺序排序。
* * * 所有行级操作都属于原子操作。 例如，如果您对表中的两个行进行更新，那么有可能其中一行成功更新，而另一行的更新失败。因此，请遵循以下准则：
* * * * 在设计架构时，请避免跨行原子性要求。
* * * * 一般情况下，将一个实体的所有信息保存在一行中。 但是，如果您的用例不要求您对实体进行原子更新或读取，则可以将实体拆分为多行。对于数百 MB 的大实体数据，建议将数据拆分到多个行中。
* * * 理想情况下，读取和写入操作都应均匀分布于表行空间中。
* * * 相关实体应存储在相邻行中，这可以提高读取效率。
* * * Cloud Bigtable 表属于稀疏表。 空列不会占用任何空间。因此，创建大量列通常是一个合理选择，即使大多数行中的大多数列都是空的。
* 修改scheme：  修改表或cf（eg：region或block的大小），storeFiles会重写，产生重大影响。
* Keep your column family names as short as possible. The column family names are stored for every value (ignoring prefix encoding). They should not be self-documenting and descriptive like in a typical RDBMS.
* * 

***
* master：运行在Namenode，master写WAL记录操作
* * 接口：Table (createTable, modifyTable, removeTable, enable, disable)，ColumnFamily (addColumn, modifyColumn, removeColumn)，Region (move, assign, unassign) For example, when the Admin method disableTable is invoked, it is serviced by the Master server.
* regionServer： 运行在dataNode，管理regions。
* * 接口： Data (get, put, delete, next, etc.)，Region (splitRegion, compactRegion, etc.) For example, when the Admin method majorCompact is invoked on a table, the client is actually iterating through all regions for the specified table and requesting a major compaction directly to each region.






