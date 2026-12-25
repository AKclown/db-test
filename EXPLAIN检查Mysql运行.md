**EXPLAIN 用来查看 MySQL 准备怎样执行 SQL**。 你可以用它验证：选择了哪个索引、怎样扫描、有没有覆盖索引或索引下推。

继续使用字段为 id、name、age、city 的用户表，主键是 id，联合索引是：

```sql
INDEX idx_age_name(age, name)
```

在查询前加上 `EXPLAIN` 就能查看计划。这里明确使用表格格式，方便学习：

```sql
EXPLAIN FORMAT=TRADITIONAL
SELECT id, age, name
FROM user
WHERE age > 20 AND name = '张三';
```

**先掌握 4 个字段：type、key、rows、Extra**
| 字段 | 你要关注的问题 |
|---|---|
| `type` | 通过什么方式访问数据？ |
| `key` | 选择了哪个索引？ |
| `rows` | 预计需要检查多少行？ |
| `Extra` | 有没有覆盖索引、索引下推等额外信息？ |

注意：看到 type = index，不能理解成“高效定位到了数据”，它表示全索引扫描。也不要仅凭 type 判断查询速度，还要结合数据量与查询需求。

再看 Extra，这里能对应上你刚学的知识。

| 内容 | 含义 |
|---|---|
| `Using index` | 覆盖索引，所需数据可从索引中获得 |
| `Using index condition` | 使用了索引下推，先检查索引条件，再读取符合条件的完整行 |
| `Using where` | 还需要进行条件过滤；不能单凭它判断有没有回表 |


