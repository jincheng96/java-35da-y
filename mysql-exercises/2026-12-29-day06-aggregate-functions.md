# Day06 分组函数（聚合函数）

- 日期：2026-12-29
- 来源：《MySQL》第 19 节（分组函数：count / sum / avg / max / min）
- 规则：先独立做完 9 道题，再看 `answers/` 里的参考答案；每题把你写的 SQL 贴在本题下方，方便晚间核对。
- 本套场景：学生选课成绩（与 Day04 emp、Day05 电商订单轮换）。`score` 为 NULL 表示缺考/未出分，`score = 0` 表示真的考了 0 分，两者故意同时出现；还有两个 90 分，故意用来练 distinct。注意：今天只用聚合函数本身，`group by` 是明天 Day07 的内容，今天不要用。

## 准备：初始化测试数据

```sql
CREATE DATABASE IF NOT EXISTS exercise DEFAULT CHARACTER SET utf8mb4;
USE exercise;

DROP TABLE IF EXISTS score;
CREATE TABLE score (
  id           INT PRIMARY KEY,
  student_name VARCHAR(20) NOT NULL,
  course_name  VARCHAR(20) NOT NULL,
  score        INT              -- NULL = 缺考/未出分；0 = 真的 0 分
);

INSERT INTO score VALUES
(1,  '张三', 'Java', 92),
(2,  '张三', 'MySQL', 88),
(3,  '张三', '前端', 95),
(4,  '李四', 'Java', 76),
(5,  '李四', 'MySQL', NULL),
(6,  '李四', '前端', 82),
(7,  '王五', 'Java', 59),
(8,  '王五', 'MySQL', 61),
(9,  '王五', '前端', NULL),
(10, '赵六', 'Java', 100),
(11, '赵六', 'MySQL', 94),
(12, '赵六', '前端', 90),
(13, '钱七', 'Java', 0),
(14, '钱七', 'MySQL', 45),
(15, '孙八', 'Java', NULL),
(16, '周九', '前端', 90);
```

## 初级（3 道）

### 1. count 一家子：数行、数非空、数不同值
用一条查询显示：
（a）总记录数（别名 `total_rows`，用 `COUNT(*)`）；
（b）有成绩的记录数（别名 `scored_rows`，用 `COUNT(score)`）；
（c）缺考/未出分记录数（别名 `absent_rows`，用上面两个相减的口径写）；
（d）参加选课的不同学生数（别名 `student_count`）；
（e）不同课程数（别名 `course_count`）。
先预测 5 个数分别是多少。想一想：`COUNT(score)` 为什么不等于总行数？(d)(e) 要在 count 里加什么关键字？

我的 SQL / 预测：

```sql

```

### 2. sum / avg / max / min 全表统计
用一条查询显示全表成绩的：总分（`SUM(score)`，别名 `total_score`）、平均分（`AVG(score)`，别名 `avg_score`）、平均分保留 2 位小数（别名 `avg_score_2`，用 `ROUND`）、最高分（别名 `max_score`）、最低分（别名 `min_score`）。
先预测：最低分是 0 还是 NULL？平均分的分母是 16 还是 13？为什么？

我的 SQL / 预测：

```sql

```

### 3. 带条件的聚合：只统计 Java 课程
只看 `course_name = 'Java'` 的记录，用一条查询显示：选课人数（`COUNT(*)`，别名 `java_rows`）、有成绩人数（别名 `java_scored`）、Java 总分（别名 `java_total`）、Java 平均分保留 2 位（别名 `java_avg`）、Java 最高分（别名 `java_max`）、Java 最低分（别名 `java_min`）。
先预测 6 个值。特别注意：Java 里有 1 个 NULL 和 1 个 0，最低分和平均分分母分别受谁影响？

我的 SQL / 预测：

```sql

```

## 中级（3 道）

### 4. 一条 SQL 数出及格 / 不及格 / 缺考 / 优秀
不用 `group by`，用一条查询同时显示：
（a）及格人数 `score >= 60`（别名 `pass_count`）；
（b）不及格人数 `score < 60`（别名 `fail_count`）；
（c）缺考人数 `score IS NULL`（别名 `absent_count`）；
（d）优秀人数 `score >= 90`（别名 `excellent_count`）。
提示：结合 Day05 的 `IF`，用 `SUM(IF(条件, 1, 0))` 的套路。
再预测两个坑写法（先想再运行验证）：
（e）`COUNT(IF(score >= 60, 1, 0))` 会得到多少？为什么不是及格人数？
（f）`COUNT(score >= 60)` 会得到多少？为什么也不是？

我的 SQL / 预测：

```sql

```

### 5. avg 的 NULL 坑：缺考到底算不算 0 分
用一条查询显示四种「平均分」：
（a）`AVG(score)`（别名 `avg1`）；
（b）`AVG(IFNULL(score, 0))`（别名 `avg2`）；
（c）`SUM(score) / COUNT(score)`（别名 `avg3`）；
（d）`SUM(score) / COUNT(*)`（别名 `avg4`）。
都保留 2 位小数。先预测哪几个相等、哪几个不等，分别是多少。
再回答：教务处公布「本课程平均分」时，缺考学生应该进分母吗？如果业务规定「缺考按 0 分计入平均」，该用哪种写法？为什么不能指望 `AVG` 自己处理？

我的 SQL / 回答：

```sql

```

### 6. 聚合里的 distinct：两个 90 分去哪了
用一条查询显示：
（a）`COUNT(score)`（别名 `c1`）；
（b）`COUNT(DISTINCT score)`（别名 `c2`）；
（c）`SUM(score)`（别名 `s1`）；
（d）`SUM(DISTINCT score)`（别名 `s2`）；
（e）`AVG(DISTINCT score)` 保留 2 位（别名 `a1`）。
先预测 5 个值，并解释 c1 与 c2、s1 与 s2 的差额来自哪一行数据。
再想一想：`COUNT(DISTINCT student_name)` 是合理需求，那 `SUM(DISTINCT score)` 在真实业务里通常是什么信号？什么时候聚合里加 distinct 是对的，什么时候是写错了？

我的 SQL / 回答：

```sql

```

## 高级（3 道）

### 7. 空集合聚合：查一门不存在的课程
先预测下面这条查询返回几行、每列是什么，再运行验证：

```sql
SELECT COUNT(*)   AS c,
       SUM(score) AS s,
       AVG(score) AS a,
       MAX(score) AS mx,
       MIN(score) AS mn
FROM score
WHERE course_name = 'Python';
```

追问：（1）为什么没有匹配行时不是「返回 0 行」，而是返回 1 行？count 和其他四个函数的返回值为什么不一样？
（2）这条 SQL 搬到 Java 后端（比如 MyBatis 查一个统计 DTO），`s / a / mx / mn` 映射成 `BigDecimal` / `Integer` 后直接拆箱或参与运算会出什么问题？用 `COALESCE(SUM(score), 0)` 兜底时，什么情况下这个 0 会掩盖真实业务含义（想想「没数据」和「数据就是 0」的区别，结合钱七的 0 分）？
（3）如果需求是「没有数据时前端显示 `--` 而不是 0」，兜底应该放在 SQL 层还是 Java 层，为什么？

我的 SQL / 回答：

```sql

```

### 8. count(*) / count(1) / count(列) / count(主键)：语义与性能
先写一条查询，把 `COUNT(*)`、`COUNT(1)`、`COUNT(id)`、`COUNT(score)`、`COUNT(student_name)` 五个值都查出来，预测并解释每个值。
追问（面试高频）：（1）「count(1) 比 count(*) 快」这个说法在 InnoDB 里成立吗？InnoDB 执行 `COUNT(*)` 时到底扫什么，为什么不扫整张表的数据列？
（2）`COUNT(score)` 和 `COUNT(*)` 的差别是性能差别还是语义差别？什么时候必须用 `COUNT(列)` 而不能用 `COUNT(*)`？
（3）如果表有几千万行、页面上要实时显示精确总数，`COUNT(*)` 慢了怎么办？说出至少两个方向（提示：维护计数表/缓存、近似值；想想各自的代价），并说明为什么 InnoDB 不能像 MyISAM 那样直接存一个总行数（和事务/多版本有关，展开讲）。

我的 SQL / 回答：

```sql

```

### 9. 裸列 + 聚合函数：最高分是谁考的？
需求：查最高分，以及考出最高分的学生姓名。有人这样写，先预测在 MySQL 8 默认配置下运行会发生什么，再运行验证：

```sql
SELECT student_name, MAX(score) AS max_score FROM score;
```

追问：（1）如果报错，报什么错、是哪个 sql_mode 在拦？这个限制想防的是什么错误？
（2）假设关掉这个限制、这条 SQL 能跑了，返回的 `student_name` 一定是赵六吗？为什么？`MAX(score)` 这一列和 `student_name` 这一列之间是什么关系？
（3）不关限制，正确查「最高分学生」应该怎么写？（子查询是 Day10、连接是 Day08，今天可以先写出你能想到的写法，或说明思路；注意最高分可能并列，你的写法能不能查出并列的人？）

我的 SQL / 回答：

```sql

```
