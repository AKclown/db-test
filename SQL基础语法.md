# 增删改查

### 插入数据

```ts
INSERT INTO user
VALUES (10, 'root', 'root', 'xxxx@163.com');
```

### 更新数据

```ts
UPDATE user SET username='robot', password='robot' WHERE username = 'root';
```

### 删除数据

```sql
DELETE FROM user WHERE username = 'robot';
```

### 清空表中的数据

```sql
TRUNCATE TABLE user;
```

### 查询数据

SELECT 语句用于从数据库中查询数据。
DISTINCT 用于返回唯一不同的值。它作用于所有列，也就是说所有列的值都相同才算相同。
LIMIT 限制返回的行数。可以有两个参数，第一个参数为起始行，从 0 开始；第二个参数为返回的总行数。
ASC ：升序（默认）
DESC ：降序

```sql
SELECT prod_id, prod_name, prod_price FROM products;

-- 查询不同的值
SELECT DISTINCT vend_id FROM products;

-- 返回前 5 行
SELECT * FROM products LIMIT 5;
SELECT * FROM products LIMIT 0, 5;
-- 返回第 3 ~ 5 行
SELECT * FROM products LIMIT 2, 3;
```

### 过滤数据（WHERE）

子查询是嵌套在较大查询中的 SQL 查询。子查询也称为**内部查询或内部选择**，而包含子查询的语句也称为**外部查询或外部选择**。

- 子查询可以嵌套在 SELECT，INSERT，UPDATE 或 DELETE 语句内或另一个子查询中。
- 子查询通常会在另一个 SELECT 语句的 WHERE 子句中添加。
- 您可以使用比较运算符，如 >，<，或 =。比较运算符也可以是多行运算符，如 IN，ANY 或 ALL。
- 子查询必须被圆括号 () 括起来。
- 内部查询首先在其父查询之前执行，以便可以将内部查询的结果传递给外部查询。执行过程可以参考下图：

```sql
SELECT cust_name, cust_contact
FROM customers
WHERE cust_id IN (SELECT cust_id
                  FROM orders
                  WHERE order_num IN (SELECT order_num
                                      FROM orderitems
                                      WHERE prod_id = 'RGAN01'));
```

### WHERE 子句

在 SQL 语句中，数据根据 **WHERE** 子句中指定的搜索条件进行过滤。

```sql
SELECT ……(列名) FROM ……(表名) WHERE ……(子句条件)
```

#### SELECT 语句中的 WHERE 子句

```sql
SELECT * FROM Customers
WHERE cust_name = 'Kids Place';
```

#### UPDATE 语句中的 WHERE 子句

```sql
UPDATE Customers
SET cust_name = 'Jack Jones'
WHERE cust_name = 'Kids Place';
```

#### DELETE 语句中的 WHERE 子句

```sql
DELETE FROM Customers
WHERE cust_name = 'Kids Place';
```

### 范围操作符

- BETWEEN 在某个范围内
- IN 指定针对某个列的多个可能值

```sql
SELECT *
FROM products
WHERE vend_id IN ('DLL01', 'BRS01');
```

```sql
SELECT *
FROM products
WHERE prod_price BETWEEN 3 AND 5;
```

### 逻辑操作符

AND、OR、NOT 是用于对过滤条件的逻辑处理指令。

- AND 优先级高于 OR，为了明确处理顺序，可以使用 ()。AND 操作符表示左右条件都要满足。
- OR 操作符表示左右条件满足任意一个即可。
- NOT 操作符用于否定一个条件。

```sql
SELECT prod_id, prod_name, prod_price
FROM products
WHERE vend_id = 'DLL01' AND prod_price <= 4;
```

```sql
SELECT prod_id, prod_name, prod_price
FROM products
WHERE vend_id = 'DLL01' AND prod_price <= 4;
```

```sql
SELECT *
FROM products
WHERE prod_price NOT BETWEEN 3 AND 5;
```

### 通配符

LIKE 操作符在 WHERE 子句中使用，作用是确定字符串是否匹配模式。只有字段是文本值时才使用 LIKE。

LIKE 支持以下通配符匹配选项：

- % 表示任何字符出现任意次数。
- _ 表示任何字符出现一次。
- [] 必须匹配指定位置的一个字符。

> 注意：不要滥用通配符，通配符位于开头处匹配会非常慢。

```sql
SELECT prod_id, prod_name, prod_price
FROM products
WHERE prod_name LIKE '%bean bag%';
```

```sql
SELECT prod_id, prod_name, prod_price
FROM products
WHERE prod_name LIKE '__ inch teddy bear';  // 一个_代表一个字符
```

```sql
SELECT prod_id, prod_name, prod_price FROM products
WHERE prod_name LIKE '[张李]%';
```

### 排序（ORDER BY）
ORDER BY 有两种排序模式：
- ASC ：升序（默认）
- DESC ：降序

可以按多个列进行排序，并且为每个列指定不同的排序方式。
```sql
SELECT * FROM products
ORDER BY prod_price DESC, prod_name ASC;
```

## 数据定义（CREATE、ALTER、DROP）
### 数据库
#### 创建数据库
```sql
CREATE DATABASE IF NOT EXISTS db_tutorial;
```

#### 删除数据库
```sql
DROP DATABASE IF EXISTS db_tutorial;
```

#### 选择数据库
```sql
USE db_tutorial;
```

#### 删除数据表

```sql
DROP TABLE IF EXISTS user;
DROP TABLE IF EXISTS vip_user;
```

### 创建数据表

#### 普通创建
```sql
CREATE TABLE user (
    id       INT(10) UNSIGNED NOT NULL COMMENT 'Id',
    username VARCHAR(64)      NOT NULL DEFAULT 'default' COMMENT '用户名',
    password VARCHAR(64)      NOT NULL DEFAULT 'default' COMMENT '密码',
    email    VARCHAR(64)      NOT NULL DEFAULT 'default' COMMENT '邮箱'
) COMMENT ='用户表';
```

#### 根据已有的表创建新表
```sql
CREATE TABLE vip_user AS
SELECT *
FROM user;
```

### 修改数据表

#### 添加列
```sql
ALTER TABLE user
ADD age int(3);
```

#### 删除列
```sql
ALTER TABLE user
DROP COLUMN age;
```

#### 修改列
```sql
ALTER TABLE `user`
MODIFY COLUMN age tinyint;
```

## 索引（INDEX）
> 通过索引可以更加快速高效地查询数据。用户无法看到索引，它们只能被用来加速查询。

**更新一个包含索引的表需要比更新一个没有索引的表花费更多的时间，这是由于索引本身也需要更新**。因此，理想的做法是仅仅在常常被搜索的列（以及表）上面创建索引。

**唯一索引：**唯一索引表明此索引的每一个索引值只对应唯一的数据记录



#### 创建索引

```sql
CREATE INDEX idx_email
    ON user(email);

```

#### 创建唯一索引

```sql
CREATE UNIQUE INDEX uniq_username
    ON user(username);
```

####  删除索引

```sql
ALTER TABLE user
DROP INDEX idx_email;

ALTER TABLE user
DROP INDEX uniq_username;
```

#### 添加主键

```sql
ALTER TABLE user
ADD PRIMARY KEY (id);
```

#### 删除主键

```sql
ALTER TABLE user
DROP PRIMARY KEY;
```



## 约束

> SQL 约束用于规定表中的数据规则。

- 如果存在违反约束的数据行为，行为会被约束终止。
- 约束可以在创建表时规定（通过 CREATE TABLE 语句），或者在表创建之后规定（通过 ALTER TABLE 语句）。
- 约束类型
  - `NOT NULL` - 指示某列不能存储 NULL 值。
  - `UNIQUE` - 保证某列的每行必须有唯一的值。
  - `PRIMARY KEY` - NOT NULL 和 UNIQUE 的结合。确保某列（或两个列多个列的结合）有唯一标识，有助于更容易更快速地找到表中的一个特定的记录。
  - `FOREIGN KEY` - 保证一个表中的数据匹配另一个表中的值的参照完整性。
  - `CHECK` - 保证列中的值符合指定的条件。
  - `DEFAULT` - 规定没有给列赋值时的默认值。

创建表时使用约束条件：

```sql
CREATE TABLE Users (
  Id INT(10) UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '自增Id',
  Username VARCHAR(64) NOT NULL UNIQUE DEFAULT 'default' COMMENT '用户名',
  Password VARCHAR(64) NOT NULL DEFAULT 'default' COMMENT '密码',
  Email VARCHAR(64) NOT NULL DEFAULT 'default' COMMENT '邮箱地址',
  Enabled TINYINT(4) DEFAULT NULL COMMENT '是否有效',
  PRIMARY KEY (Id)
) ENGINE=InnoDB AUTO_INCREMENT=2 DEFAULT CHARSET=utf8mb4 COMMENT='用户表';

```

