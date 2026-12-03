## 表



### 查看表的基本信息

```sql
SELECT * FROM information_schema.tables
WHERE table_schema = 'test' AND table_name = 'user';
```



### 查看表的列信息

```sql
SELECT * FROM information_schema.columns
WHERE table_schema = 'test' AND table_name = 'user';
```



### 如何批量删除大量数据

> 如果要根据时间范围批量删除大量数据，最简单的语句如下：

````sql
delete from orders
where timestamp < SUBDATE(CURDATE(),INTERVAL 3 month);
````

上面的语句，大概率执行会报错，提示删除失败，因为需要删除的数据量太大了，所以需要分批删除。

可以先通过一次查询，找到符合条件的历史订单中最大的那个订单 ID，然后在删除语句中把删除的条件转换成按主键删除。

```sql
select max(id) from orders
where timestamp < SUBDATE(CURDATE(),INTERVAL 3 month);

-- 分批删除，? 填上一条语句查到的最大 ID
delete from orders
where id <= ?
order by id limit 1000;
```



### 修改表的编码格式

utf8mb4 编码是 utf8 编码的超集，兼容 utf8，并且能存储 4 字节的表情字符。如果表的编码指定为 utf8，在保存 emoji 字段时会报错。

```sql
ALTER TABLE <tableName> CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
```



## 其他





















