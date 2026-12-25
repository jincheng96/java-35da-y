# Day03 排序、distinct 去重

- 日期：2026-12-25
- 来源：《MySQL》第 16~17 节（排序查询、distinct 去重）
- 规则：先独立做完 9 道题，再看 `answers/` 里的参考答案；每题把你写的 SQL 贴在本题下方，方便晚间核对。
- 本套场景：学生选课成绩（与 Day01 的 emp、Day02 的电商订单轮换）。

## 准备：初始化测试数据

```sql
CREATE DATABASE IF NOT EXISTS exercise DEFAULT CHARACTER SET utf8mb4;
USE exercise;

DROP TABLE IF EXISTS student_score;
CREATE TABLE student_score (
  id           INT PRIMARY KEY,
  student_name VARCHAR(20) NOT NULL,
  class_name   VARCHAR(20) NOT NULL,
  course       VARCHAR(20) NOT NULL,
  score        INT,
  exam_date    DATE NOT NULL
);

INSERT INTO student_score VALUES
(1, '张小明','1班','Java', 92,  '2026-12-20'),
(2, '李小红','1班','Java', 88,  '2026-12-20'),
(3, '王大锤','2班','Java', 92,  '2026-12-20'),
(4, '赵六',  '1班','MySQL',88,  '2026-12-21'),
(5, '钱七',  '2班','MySQL',NULL,'2026-12-21'),
(6, '孙八',  '2班','MySQL',76,  '2026-12-21'),
(7, '周九',  '1班','英语', 88,  '2026-12-22'),
(8, '吴十',  '2班','英语', NULL,'2026-12-22'),
(9, '郑一',  '1班','英语', 95,  '2026-12-22'),
(10,'张小明','1班','MySQL',85,  '2026-12-21'),
(11,'李小红','1班','MySQL',85,  '2026-12-21'),
(12,'王大锤','2班','英语', 76,  '2026-12-22'),
(13,'刘备',  '3班','Java', 60,  '2026-12-20'),
(14,'关羽',  '3班','Java', NULL,'2026-12-20');
```

说明：`score` 为 NULL 表示缺考（不是 0 分）；同一个学生有多行（每门课一行），分数也有大量重复——今天正好拿来练排序和去重。

## 初级（3 道）

### 1. 单列降序
按分数（score）从高到低排序，显示 student_name、course、score。先预测：缺考的 3 行（score 为 NULL）会排在最前面还是最后面？再运行验证。

我的 SQL / 预测：

```sql

```

### 2. distinct 单列去重
查询一共有哪几门课程（course），每门只出现一次。

我的 SQL：

```sql

```

### 3. 多列排序
先按班级（class_name）升序，同一班级内再按分数降序，显示 student_name、class_name、course、score。
想一想：第二个排序条件在什么时候才起作用？

我的 SQL：

```sql

```

## 中级（3 道）

### 4. NULL 排到最后
需求：按分数升序排列，但缺考（score 为 NULL）的排到最后面，其余从低到高。显示 student_name、course、score。
提示：直接 `ORDER BY score ASC` 达不到（想想为什么）；可以先按一个「是不是 NULL」的布尔表达式排序，再按分数排序。MySQL 里布尔表达式为真返回 1、为假返回 0。

我的 SQL：

```sql

```

### 5. distinct 多列：去的是「组合」
（a）查询「班级 + 课程」的组合有哪些，每种组合只出现一次，并按 class_name、course 升序排好。
（b）回答：`SELECT DISTINCT class_name, course ...` 是「class_name 去重、course 也去重」，还是「(class_name, course) 这一对组合去重」？用结果里的行数说明（提示：分别数一下 (a) 的行数、班级种数、课程种数）。

我的 SQL / 回答：

```sql

```

### 6. 按别名排序 + 并列时定序
查询有成绩（score 不为 NULL）的记录，显示 student_name、course、score，以及「加分后」列（score + 5，别名 `bonus_score`），按 `bonus_score` 降序；分数相同的，再按 id 升序。
想一想：为什么这里能直接 `ORDER BY bonus_score`（别名），而 `WHERE bonus_score > 90` 却不行？

我的 SQL / 回答：

```sql

```

## 高级（3 道）

### 7. DISTINCT + ORDER BY 报错排查
有人想「列出所有班级，并按分数从高到低排」，写了：

```sql
SELECT DISTINCT class_name
FROM student_score
ORDER BY score DESC;
```

先预测：这条在 MySQL 里能跑吗？如果报错，原因是什么（提示：去重后一个班级只剩一行，那它该用哪一行的 score 来排序？）？再给出两种改法：一种是「只列班级、按班级名排序」，另一种是「想看每个班级的最高分排序」——这需要先把每个班级聚合成一行（分组函数/分组查询是后面 Day06~07 的内容），今天先说明为什么必须聚合、思路是什么，不要求写出完整 SQL。

我的 SQL / 预测：

```sql

```

### 8. distinct 对 NULL 的处理
（a）`SELECT DISTINCT score FROM student_score ORDER BY score DESC;` 会返回几行？NULL 出现几次？为什么？
（b）`SELECT DISTINCT class_name, score FROM student_score;` 会返回几行？先数再运行验证，并解释：为什么 (b) 的行数比 (a) 多？

我的 SQL / 预测：

```sql

```

### 9. 没有 ORDER BY 就没有顺序 + 中文排序
（a）面试追问：「不写 ORDER BY，查出来的顺序就是插入顺序 / 主键顺序吗？」结合本表回答：平时看起来像按 id 排好，是什么原因造成的假象？什么情况下这个顺序会变？要保证顺序唯一确定该怎么做（分数相同的人之间也要定序）？
（b）`ORDER BY student_name` 时，中文姓名是按拼音排的吗？排序结果由什么决定？如果产品要求按拼音排序，思路是什么（不用写出完整配置，说清方向即可）？

我的回答：

```sql

```
