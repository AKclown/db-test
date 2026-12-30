# MySQL 数据类型介绍

## 数据类型的分类

MYSQL 常用的数据类型大致可以分为以下几类:

- 数值类型: 例如 `TINYINT`、`INT`、`BIGINT`、`FLOAT`、`DOUBLE`、`DECIMAL`
- 日期时间类型: 例如 `YEAR`、`DATE`、`TIME`、`DATETIME`、`TIMESTAMP`
- 字符串类型: 例如 `CHAR`、`VARCHAR`、`TEXT`、`ENUM`、`SET`
- 二进制类型: 例如 `BIT`、`BINARY`、`VARBINARY`、`BLOB`

不同类型决定了数据的`存储方式`，`取值范围`、`比较规则`以及`空间占用`, 因此在建表阶段就应该尽量选对类型

## 如何选择数据类型

选择数据类型时，通常遵循以下原则:

1. 满足业务需求即可，不要盲目选择更大的类型
2. 能用`数值类型`就不要用`字符串类型`
3. 定长数据优先考虑`CHAR`, 变长数据优先考虑`VARCHAR`
4. `金额`、`精确计算`等场景游戏使用`DECIMAL`,避免浮点误差
5. `日期时间信息应使用专门的时间类型`，不要自行用字符串保存
6. 文本内容较长时使用`TEXT`, 二进制大对象使用`BLOB`

字段类型选得合适，不仅有助于节省存储空间，也会直接影响查询效率、索引效果和后续维护成本。

---

# 整数类型

`整数类型用于保护没有小数部分的数值`，例如年龄、数量、状态码、编号等。MYSQL提供了多种整数类型，主要区别在于`占用空间和可表示的数值范围`

常见的整数类型有:

- TINYINT
- SMALLINT
- MEDIUMINT
- INT
- BIGINT

> 通常遵循一个简单原则：`能满足业务范围即可，不要盲目使用更大的类型`。

| 类型      | 占用空间 | UNSIGNED 范围            |
| --------- | -------- | ------------------------ |
| TINYINT   | 1 字节   | 0 ~ 255                  |
| SMALLINT  | 2 字节   | 0 ~ 65535                |
| MEDIUMINT | 3 字节   | 0 ~ 16777215             |
| INT       | 4 字节   | 0 ~ 4294967295           |
| BIGINT    | 8 字节   | 0 ~ 18446744073709551615 |

## TINYINT类型

TINYINT 占用 `1 个字节`，适合保存范围较小的整数。

常见场景：

- 性别
- 布尔状态
- 很小范围的枚举值
  示例：

```sql
CREATE TABLE user_status (
  id int NOT NULL AUTO_INCREMENT,
  status tinyint NOT NULL DEFAULT 0 COMMENT '0禁用，1启用',
  PRIMARY KEY (id)
);
```

如果**字段永远不会出现负数**，可以配合 `unsigned`使用，获得更大的整数范围

## SMALLINT类型

`SMALLINT `占用`2个字节`，适合保存范围中等偏小的整数。

常见场景：

- 年份编号
- 库存数量较小的商品
- 区域编号、分类编号

```sql
CREATE TABLE course (
  id int NOT NULL AUTO_INCREMENT,
  course_no smallint unsigned NOT NULL,
  PRIMARY KEY (id)
);
```

## MEDIUMINT类型

MEDIUMINT 占用` 3 个字节`，介于 `SMALLINT` 和 `INT` 之间。

它在很多业务里不如 `INT` 常见，但在一些对存储空间敏感、同时数据量又超过 `SMALLINT` 范围的场景里仍然有价值。

```sql
CREATE TABLE city_stat (
  id int NOT NULL AUTO_INCREMENT,
  population mediumint unsigned NOT NULL DEFAULT 0,
  PRIMARY KEY (id)
);
```

## INT类型

`INT` 是最常用的整数类型，占用 4 个字节，适合绝大多数业务编号和计数字段。
常见场景：

- 用户 ID
- 订单 ID
- 浏览次数
- 商品数量

```sql
CREATE TABLE article (
  id int unsigned NOT NULL AUTO_INCREMENT,
  title varchar(100) NOT NULL,
  view_count int unsigned NOT NULL DEFAULT 0,
  PRIMARY KEY (id)
);
```

如果不确定用哪种整数类型，INT 通常是最稳妥的默认选择。

## BIGINT类型

BIGINT 占用 8 个字节，适合非常大的整数范围。
常见场景：

- 超大规模主键 ID
- 雪花算法 ID
- 金额分单位后的超大整数存储
- 高并发日志流水号

```sql
CREATE TABLE order_log (
  id bigint unsigned NOT NULL AUTO_INCREMENT,
  order_no bigint unsigned NOT NULL,
  PRIMARY KEY (id)
);
```

当数据量可能达到数`十亿级时`，主键通常会优先考虑 `BIGINT`。

## 小结

整数类型的核心差别在于`“范围”和“空间”`。范围够用即可，`过大只会浪费存储；过小则可能溢出`。业务里最常见的是 `TINYINT、INT` 和 `BIGINT。`

---

# 浮点数类型和定点数类型

当数据带有小数部分时，就需要使用`浮点数类型或定点类型`。他们都能表示小数，但`底层存储方式`和`精度表现并不相同`。

MySQL 中常见的这类类型有:

- FLOAT
- DOUBLE
- DECIMAL

## FLOAT类型

`FLOAT`是单精度浮点数， 适合对精度要求不高、但更关注存储空间和速度的场景

常见场景:

- 温度
- 身高体重
- 近似统计值

```sql
CREATE TABLE weather (
  id int NOT NULL AUTO_INCREMENT,
  temperature float DEFAULT NULL,
  PRIMARY KEY (id)
);

```

需要注意，`FLOAT`在计算和存储时可能出现精度误差，因此不适合保存金额等精确数据。

## DOUBLE类型

DOUBLE 是`双精度浮点数`，精度和范围都比 FLOAT 更高。

常见场景：

- 科学计算
- 更大范围的近似数值
- 对误差容忍度稍低但仍不要求绝对精确的业务

```sql
CREATE TABLE position_log (
  id int NOT NULL AUTO_INCREMENT,
  longitude double NOT NULL,
  latitude double NOT NULL,
  PRIMARY KEY (id)
);
```

`DOUBLE`比`FLOAT`更精确，但本质上仍然是浮点数，也可能存在精度问题

## DECIMAL类型

`DECIMAL`是`定点数据类型`，适合`要求精确计算`的场景

最典型的场景就是:

- 金额
- 账务数据
- 税率
- 结算数据

语法通常写为：

```sql
DECIMAL(M, D)
```

其中：

- `M` 表示总位数
- `D` 表示小数位数

例如：

```sql
CREATE TABLE account (
  id int NOT NULL AUTO_INCREMENT,
  balance decimal(10,2) NOT NULL DEFAULT 0.00,
  PRIMARY KEY (id)
);
```

这里的`decimal(10,2)`表示总共 10 位，其中 2 位小数位，也就是最多能表示 8 位整数加 2 位小数

## 如何选择

选择规则可以概括为：

1. 金额和精确计算，优先使用 DECIMAL
2. 对精度要求不高的普通小数，可使用 FLOAT
3. 范围更大、精度略高的近似小数，可使用 DOUBLE

例如：

- 商品价格：DECIMAL(10,2)
- 经纬度：DOUBLE
- 体温记录：FLOAT

## 小结
`FLOAT`和`DOUBLE`是近似值，`DECIMAL` 是精确值。只要涉及**金额、结算、财务、积分等不能容忍误差的业务**，应该优先使用`DECIMAL`
