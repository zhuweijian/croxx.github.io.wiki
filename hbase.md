
[https://hbase.apache.org/book.html](https://hbase.apache.org/book.html)

* 大表（billions of rows X millions of columns）
* 命令行：# hbase shell


* **table**:
* **row**:  row key + 1个或多个列 + 值。 按row key 字母顺序存储
* **column**： column family:column qualifier, eg, content:html, content:pdf
* **column family**： 同一列簇具有一组相同的存储属性，如是否cache、压缩
* **column qualifier**：
* **cell**：(row,column,timestamp)坐标定位的单元格
* **timestamp**：代表版本


***

**理解hbase存储**：[Understanding HBase and BigTable](https://dzone.com/articles/understanding-hbase-and-bigtab)



***





