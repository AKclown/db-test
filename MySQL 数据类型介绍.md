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

`INT` 是最常用的整数类型，占用` 4 个字节`，适合绝大多数业务编号和计数字段。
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

# 日期时间类型

日期类型用于保存`年、月、日、时、分、秒`等信息。MYSQL提供了很多时间类型，不同类型适用不同粒度和不同语义的时间数据

常见类型:

- YEAR
- DATE
- TIME
- DATETIME
- TIMESTAMP

## YEAR类型

YEAR 用于保存年份信息。`YYYY`

适合的场景：

- 出生年份
- 入学年份
- 毕业年份

```sql
CREATE TABLE student_profile (
  id int NOT NULL AUTO_INCREMENT,
  enroll_year year DEFAULT NULL,
  PRIMARY KEY (id)
);
```

如果字段只需要表达“年份”，使用 YEAR 会比字符串更清晰

## DATE类型

`DATE` 用于`保存日期，不包含时分秒`，格式通常为 `YYYY-MM-DD`。

适合的场景：

- 生日
- 活动日期
- 结算日期

```sql
CREATE TABLE holiday (
  id int NOT NULL AUTO_INCREMENT,
  holiday_date date NOT NULL,
  PRIMARY KEY (id)
);
```

## TIME类型

`TIME` 用于保存时间值，可以表示一天中的`某个时间点`，也可以表示一个时间间隔。格式为: `HH:MM:SS`

适合的场景：

- 上班时间
- 持续时长
- 每日提醒时间

```sql
CREATE TABLE work_time (
  id int NOT NULL AUTO_INCREMENT,
  start_time time NOT NULL,
  PRIMARY KEY (id)
);
```

## DATETIME类型

`DATETIME` 用于保存完整日期和时间，格式通常为 `YYYY-MM-DD HH:MM:SS`。

适合的场景：

- 创建时间
- 预约时间
- 发布时间

```sql
CREATE TABLE article (
  id int NOT NULL AUTO_INCREMENT,
  publish_time datetime NOT NULL,
  PRIMARY KEY (id)
);
```

`DATETIME` 更偏向“业务时间”，它保存的是一个具体时间值，**本身不强调时区转换**。

## TIMESTAMP类型

TIMESTAMP 同样可以保存日期和时间，但它更常用于`记录系统时间`，例如`创建时间、更新时间`。

```sql
CREATE TABLE user_log (
  id int NOT NULL AUTO_INCREMENT,
  created_at timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP
    ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (id)
);

```

这个例子里：

- `created_at` 在插入时自动写入当前时间
- `updated_at` 在更新记录时自动刷新

因此 `TIMESTAMP` 很适合审计字段。

## DATETIME和TIMESTAMP的区别

可以这样理解：

- `DATETIME` 更适合业务层面的“真实时间点”
- `TIMESTAMP` 更适合系统自动维护的时间字段

常见实践：

- 订单创建时间、日志时间：常用 `TIMESTAMP`
- 活动开始时间、预约时间：常用 `DATETIME`

> `DATETIME`：不需要根据时区自动转换，保存固定的日期和时间。 (例如上班时间都是`09:00 无论那个国家都是则采用DATETIME`)
> `TIMESTAMP`：需要表示一个确定的时间点，并且希望根据不同时区自动转换展示。

## 小结

如果只需要年份，用`YEAR`; 只需要日期，用`date`；只需要时间用`TIME`；需要完整的日期时间常用`DATETIME`或者`TIMESTAMP`之间选择。选型的关键不只是格式，换要考虑字段的业务语义

# 字符串类型

字符串类型用于保存`姓名、标题、手机号、地址、说明文字`等文本信息。MySQL 中最常用的字符串类型包括：

- CHAR
- VARCHAR
- TEXT
- ENUM
- SET

## CHAR和VARCHAR类型

`CHAR` 是定长字符串，`VARCHAR` 是变长字符串。

它们的主要区别在于：

- CHAR 长度固定
- VARCHAR 按实际内容长度存储

适用场景通常如下：

- CHAR：**长度基本固定的数据**，例如性别代码、身份证校验位、状态码
- VARCHAR：**长度变化明显的数据**，例如姓名、标题、邮箱、手机号

```sql
CREATE TABLE member (
  id int NOT NULL AUTO_INCREMENT,
  gender char(1) NOT NULL DEFAULT 'U',
  name varchar(50) NOT NULL,
  mobile varchar(20) NOT NULL DEFAULT '',
  PRIMARY KEY (id)
);
```

> **实际建表时，大部分文本字段都会优先使用 `VARCHAR`**。

## TEXT类型

TEXT 用于保存较长文本。

适合的场景：

- 文章正文
- 商品详情
- 备注信息
- 长说明字段

```sql
CREATE TABLE article_content (
  id int NOT NULL AUTO_INCREMENT,
  title varchar(100) NOT NULL,
  content text,
  PRIMARY KEY (id)
);
```

如果字段内容可能`远超普通 VARCHAR 的常用长度`，就更适合使用`TEXT`。

## ENUM类型

`ENUM` 是枚举类型，字段值必须是预先定义好的若干个值之一

适合的场景：

- 性别
- 订单状态
- 支付方式

```sql
CREATE TABLE orders (
  id int NOT NULL AUTO_INCREMENT,
  status enum('pending', 'paid', 'closed') NOT NULL DEFAULT 'pending',
  PRIMARY KEY (id)
);
```

这样可以`限制字段只能取指定范围内的值`，减少脏数据。

> TIPS: 但如果业务状态经常变化，**ENUM 后期维护会相对麻烦**，这时也可以**考虑改用字典表或整数状态码**。

## SET类型

SET 用于保存一组可选值中的`一个或多个值`。

适合的场景：

- 用户兴趣标签
- 星期选择
- 权限标记

```sql
CREATE TABLE user_tag (
  id int NOT NULL AUTO_INCREMENT,
  hobby set('music', 'movie', 'sports', 'travel') DEFAULT NULL,
  PRIMARY KEY (id)
);
```

例如一条记录可以`同时保存 music,sports 这样的组合`。

> 不过 SET 在复杂查询和规范化建模方面不一定理想，业务较复杂时通常还是拆成关联表更清晰。

## 小结

`普通短文本优先用 VARCHAR，固定长度数据可以考虑 CHAR，长文本用 TEXT`。ENUM 和 SET 能提供一定的取值约束，但使用前应评估业务是否真的适合把规则写死在字段定义里。

## 二进制类型

二进制类型用于保存`原始字节数据`，而`不是普通文本`。它们更适合`图片、文件片段、哈希值、协议数据、二进制标识`等场景。

MySQL 中常见的二进制类型包括：

- BIT
- BINARY
- VARBINARY
- BLOB

## BIT类型

BIT 用于保存位值数据，适合表示开关、标志位等非常紧凑的数据。

```sql
CREATE TABLE feature_flag (
  id int NOT NULL AUTO_INCREMENT,
  enabled bit(1) NOT NULL DEFAULT b'0',
  PRIMARY KEY (id)
);

```

如果只需要表示“是/否”、“开/关”这类状态，也可以直接使用 TINYINT(1)，业务中往往更直观。

## BINARY和VARBINARY类型

BINARY 是定长二进制字符串，VARBINARY 是变长二进制字符串。

它们和 CHAR / VARCHAR 的区别在于：

- 前者存储的是原始字节
- 后者存储的是字符数据

适用场景：

- 加密后的短字节串
- 二进制摘要
- 固定长度的字节标识

```sql
CREATE TABLE api_secret (
  id int NOT NULL AUTO_INCREMENT,
  token binary(16) NOT NULL,
  secret varbinary(64) NOT NULL,
  PRIMARY KEY (id)
);
```

## BLOB类型

BLOB 用于保存较大的二进制对象（Binary Large Object）。

适合的场景：

- 图片二进制内容
- 文件内容
- 音频片段
- 序列化后的二进制数据

```sql
CREATE TABLE attachment (
  id int NOT NULL AUTO_INCREMENT,
  file_name varchar(100) NOT NULL,
  file_data blob,
  PRIMARY KEY (id)
);
```

> 需要注意，`大对象直接存数据库虽然方便，但在很多系统里也可能带来备份、传输和查询性能压力`，因此有些项目会把文件放对象存储，只在数据库里保存 URL 或元信息。

## 小结

二进制类型主要处理“字节”，而不是“字符”。短而固定的二进制数据可以考虑 BINARY，长度变化的可以用 VARBINARY，大块二进制内容则使用 BLOB。

## 运算符
运算符用于对值进行计算、比较和逻辑判断，是 SQL 表达式的重要组成部分。在 `SELECT、WHERE、ORDER BY、UPDATE` 等语句中都会频繁用到。



