# Day06 分组函数（聚合函数）参考答案

- 日期：2026-12-29
- 说明：先做完题目再看。所有预期结果都基于题目里的初始化数据（16 行，其中 3 行 score 为 NULL、1 行 score 为 0、两个 90 分）。

核心口诀（今天 9 道题全围绕它）：**聚合函数忽略 NULL**（count(*) 除外，它数的是行）。count(列) 只数非 NULL，sum/avg/max/min 都跳过 NULL；avg 的分母是非 NULL 的个数。0 不是 NULL，会正常参与一切统计。

## 初级

### 1. count 一家子

```sql
SELECT COUNT(*)                      AS total_rows,
       COUNT(score)                  AS scored_rows,
       COUNT(*) - COUNT(score)       AS absent_rows,
       COUNT(DISTINCT student_name)  AS student_count,
       COUNT(DISTINCT course_name)   AS course_count
FROM score;
```

讲解：
- `COUNT(*)` 数行数，不管列里有没有 NULL，共 16 行。
- `COUNT(score)` 只数 score 非 NULL 的行：16 − 3 行 NULL（id=5、9、15）= 13。
- 缺考数 = 总行数 − 有成绩行数 = 3。也可以写 `SUM(IF(score IS NULL, 1, 0))`（第 4 题套路），结果一样。
- `COUNT(DISTINCT 列)` 先去重再数：学生有张三、李四、王五、赵六、钱七、孙八、周九共 7 人；课程 Java/MySQL/前端共 3 门。

预期结果（1 行）：

| total_rows | scored_rows | absent_rows | student_count | course_count |
|---|---|---|---|---|
| 16 | 13 | 3 | 7 | 3 |

易错点：
- 以为 `COUNT(score)` 等于总行数——只要列里有 NULL 就不等。数行数永远用 `COUNT(*)`。
- `COUNT(DISTINCT student_name)` 里 distinct 是写在括号里面、列名前面，不是 `DISTINCT COUNT(...)`。
- 聚合查询没有 group by 时，整张表就是一组，永远只返回 1 行（第 7 题展开）。

### 2. sum / avg / max / min 全表统计

```sql
SELECT SUM(score)            AS total_score,
       AVG(score)            AS avg_score,
       ROUND(AVG(score), 2)  AS avg_score_2,
       MAX(score)            AS max_score,
       MIN(score)            AS min_score
FROM score;
```

讲解：
- SUM 跳过 3 个 NULL，只加 13 个成绩：92+88+95+76+82+59+61+100+94+90+0+45+90 = 972。
- AVG = 972 / 13 ≈ 74.7692，分母是**非 NULL 个数 13**，不是总行数 16。
- MIN 是 0（钱七的真实 0 分），不是 NULL：NULL 被忽略，0 是正常数值参与比较，所以最小值是 0。MAX 是 100（赵六 Java）。
- `AVG` 原始结果保留 4 位小数（74.7692），展示给人看时用 `ROUND(..., 2)`。

预期结果（1 行）：

| total_score | avg_score | avg_score_2 | max_score | min_score |
|---|---|---|---|---|
| 972 | 74.7692 | 74.77 | 100 | 0 |

易错点：
- 把平均分分母算成 16（972/16 = 60.75）——那是「缺考按 0 分」的口径，是第 5 题的 avg2/avg4，不是 AVG 的默认行为。
- 以为 MIN 会返回 NULL——聚合忽略 NULL，只有**全部**是 NULL（或空集合）时才返回 NULL（第 7 题）。
- 钱七的 0 分拉低了平均分但没有被忽略：0 和 NULL 的区别在统计里就是这么大。

### 3. 带条件的聚合：只统计 Java 课程

```sql
SELECT COUNT(*)                  AS java_rows,
       COUNT(score)              AS java_scored,
       SUM(score)                AS java_total,
       ROUND(AVG(score), 2)      AS java_avg,
       MAX(score)                AS java_max,
       MIN(score)                AS java_min
FROM score
WHERE course_name = 'Java';
```

讲解：
- WHERE 先筛行，聚合再在筛剩的行上算。Java 共 6 行（张三 92、李四 76、王五 59、赵六 100、钱七 0、孙八 NULL）。
- `COUNT(*)` = 6，`COUNT(score)` = 5（孙八 NULL 不数）。
- SUM = 92+76+59+100+0 = 327；AVG = 327 / 5 = 65.40（分母 5，NULL 不进分母，0 进分母）。
- MAX = 100，MIN = 0。

预期结果（1 行）：

| java_rows | java_scored | java_total | java_avg | java_max | java_min |
|---|---|---|---|---|---|
| 6 | 5 | 327 | 65.40 | 100 | 0 |

易错点：
- 执行顺序：WHERE 在聚合**之前**执行，所以聚合只看到 Java 的 6 行。明天学 group by / having 时，这个顺序还会再考。
- 如果想一次查出三门课各自的统计，不要写三条带 WHERE 的 SQL——那正是明天 group by 解决的问题。

## 中级

### 4. 一条 SQL 数出及格 / 不及格 / 缺考 / 优秀

```sql
SELECT SUM(IF(score >= 60, 1, 0))   AS pass_count,
       SUM(IF(score < 60, 1, 0))    AS fail_count,
       SUM(IF(score IS NULL, 1, 0)) AS absent_count,
       SUM(IF(score >= 90, 1, 0))   AS excellent_count,
       COUNT(IF(score >= 60, 1, 0)) AS trap_e,
       COUNT(score >= 60)           AS trap_f
FROM score;
```

讲解：
- 套路：条件成立记 1、不成立记 0，再 SUM，就是满足条件的行数。
- 及格（≥60）：92、88、95、76、82、61、100、94、90、90 共 10 人；不及格（<60 且非 NULL）：59、0、45 共 3 人；缺考 3 人；优秀（≥90）：92、95、100、94、90、90 共 6 人。10+3+3 = 16，正好对上总行数，可以用这个自检。
- NULL 行在 pass/fail 里：`NULL >= 60` 结果是 NULL，`IF(NULL, 1, 0)` 走 else 分支记 0（Day05 第 9 题的结论），所以缺考不会被误记成及格或不及格，这正是这个套路成立的原因。
- 坑 (e)：`IF(score >= 60, 1, 0)` 对每一行都返回 1 或 0，**永远不是 NULL**，所以 COUNT 数的是全部 16 行。COUNT 只认「是不是 NULL」，不认「是不是 0」。
- 坑 (f)：`score >= 60` 对有成绩的行返回 1 或 0（都非 NULL），对 NULL 行返回 NULL，所以 COUNT 数到的是 13——等于有成绩人数，跟及格人数毫无关系。

预期结果（1 行）：

| pass_count | fail_count | absent_count | excellent_count | trap_e | trap_f |
|---|---|---|---|---|---|
| 10 | 3 | 3 | 6 | 16 | 13 |

易错点：
- 条件计数用 `SUM(IF(条件, 1, 0))`，或等价的 `COUNT(IF(条件, 1, NULL))`（不成立时给 NULL 让 COUNT 跳过）。写成 `COUNT(IF(条件, 1, 0))` 是最常见的错法。
- 另一种写法 `SUM(score >= 60)` 也能得到 10（布尔值 1/0 求和，NULL 被 SUM 忽略），但可读性不如 IF 套路，团队代码里慎用。
- 自检习惯：互斥分类的计数加起来应该等于总行数，对不上说明口径漏了 NULL 或重复计了。

### 5. avg 的 NULL 坑：缺考到底算不算 0 分

```sql
SELECT ROUND(AVG(score), 2)                  AS avg1,
       ROUND(AVG(IFNULL(score, 0)), 2)       AS avg2,
       ROUND(SUM(score) / COUNT(score), 2)   AS avg3,
       ROUND(SUM(score) / COUNT(*), 2)       AS avg4
FROM score;
```

讲解：
- avg1 = 972 / 13 = 74.77（AVG 跳过 NULL，分母是非 NULL 个数）。
- avg2：先把 NULL 换成 0 再平均，16 个数求平均 = 972 / 16 = 60.75。
- avg3 = SUM / COUNT(score) = 972 / 13 = 74.77，和 avg1 相等——这就是 AVG 的内部定义：**AVG(x) ≡ SUM(x) / COUNT(x)**，不是 SUM(x) / COUNT(*)。
- avg4 = 972 / 16 = 60.75，和 avg2 相等。

预期结果（1 行）：

| avg1 | avg2 | avg3 | avg4 |
|---|---|---|---|
| 74.77 | 60.75 | 74.77 | 60.75 |

业务回答：
- 「课程平均分」公布时缺考进不进分母，是**业务口径**问题，不是 SQL 问题：只统计实际参加考试的人，用 avg1；规定缺考按 0 分计入，用 avg2/avg4。两种都可能是对的，但必须和需求方确认口径，差了 14 分不是小事。
- AVG 自己永远跳过 NULL，它不知道你的业务口径。要让 NULL 进分母，必须显式写 `AVG(IFNULL(score, 0))` 或 `SUM(score) / COUNT(*)`，把口径写在 SQL 里，读代码的人才看得懂。

易错点：
- 以为 `AVG(score)` 和 `SUM(score) / COUNT(*)` 是一回事——列里没 NULL 时确实相等，一旦有 NULL 就分叉，而且不报错、悄悄算错，是统计类 bug 的重灾区。
- 反过来，`SUM(score) / COUNT(score)` 在全部为 NULL 时是 `NULL / 0`，结果 NULL（不报错）；MySQL 里除以 0 返回 NULL 并给 warning，这点和 Java 里整数除以 0 抛异常不同。

### 6. 聚合里的 distinct：两个 90 分去哪了

```sql
SELECT COUNT(score)                 AS c1,
       COUNT(DISTINCT score)        AS c2,
       SUM(score)                   AS s1,
       SUM(DISTINCT score)          AS s2,
       ROUND(AVG(DISTINCT score), 2) AS a1
FROM score;
```

讲解：
- c1 = 13（非 NULL 成绩数）；c2 = 12，因为 90 分出现两次（赵六前端、周九前端），去重后少一个。
- s1 = 972；s2 = 972 − 90 = 882，重复的那个 90 只加一次。
- a1 = 882 / 12 = 73.50。

预期结果（1 行）：

| c1 | c2 | s1 | s2 | a1 |
|---|---|---|---|---|
| 13 | 12 | 972 | 882 | 73.50 |

业务回答：
- `COUNT(DISTINCT 列)` 是正经需求：数不同学生、不同课程、不同下单用户（UV），去重正是目的。
- `SUM(DISTINCT 列)` / `AVG(DISTINCT 列)` 在业务里几乎永远是**写错了**的信号：两个学生都考 90 分是两个人的成绩，总分/平均分凭什么只算一个？它只在极少数「先去重再统计不同取值本身」的场景才成立（比如统计不同价格档位的平均价）。看到 sum/avg 里有 distinct，先怀疑写的人把 count 的习惯顺手带过来了。

易错点：
- distinct 放在聚合括号内是对**参与聚合的值**去重，和 Day03 的 `SELECT DISTINCT`（对结果行去重）不是一回事，别混。
- `COUNT(DISTINCT score)` 同样忽略 NULL，NULL 不算一个「不同的值」被数进去。

## 高级

### 7. 空集合聚合：查一门不存在的课程

预期结果：**返回 1 行**：

| c | s | a | mx | mn |
|---|---|---|---|---|
| 0 | NULL | NULL | NULL | NULL |

讲解：
- 没有 group by 时，聚合查询把「所有满足 WHERE 的行」当成一组。哪怕这一组是空的，聚合函数也要对这一组给出一个结果，所以永远返回恰好 1 行。
- COUNT 数空集合 = 0，这是个确定的数；SUM/AVG/MAX/MIN 对空集合没有可算的值，只能返回 NULL 表示「无数据」。注意 SUM 不是 0——这点最容易记错。
- 同理，WHERE 匹配到行但 score 全是 NULL 时（比如只查孙八），SUM/AVG/MAX/MIN 也全是 NULL，COUNT(score) = 0 而 COUNT(*) = 1。

追问回答：
1. 见上：无 group by 的聚合永远 1 行；count 有定义（0），其余四个无定义（NULL）。
2. Java 侧：MyBatis 把 NULL 映射成 `null` 的 `BigDecimal`/`Integer`，直接拆箱（`int x = dto.getTotal()`）或参与运算（`dto.getAvg().add(...)`）会抛 NullPointerException，这是统计接口上线后最常见的崩法——测试数据里永远有数据，生产上某个筛选条件下没数据就炸。`COALESCE(SUM(score), 0)` 能防崩，但 0 会把「这门课根本没人选/没数据」和「有人选但总分真的是 0（比如全班交白卷）」混成一件事，下游如果拿这个 0 去算平均、画图表、触发告警，就会得出错误结论。兜底前先想清楚：这个 0 是业务上真实的 0，还是只是为了不报错编的 0。
3. 「没数据时显示 `--`」是展示规则，放在 Java/前端层：SQL 层如实返回 NULL（保留「无数据」这个信息），Java 层决定转成 0、null 透传给前端、还是格式化成 `--`。SQL 层一旦 COALESCE 成 0，信息就丢了，下游再也分不清。原则：**数据层保留事实，展示层决定长相**。

易错点：
- 以为查不到就返回 0 行、Java 侧判空集合就行——聚合查询偏偏返回 1 行且字段为 NULL，判空判错了地方。
- 以为 SUM 空集合是 0。记住：只有 COUNT 给 0，其余给 NULL。

### 8. count(*) / count(1) / count(列) / count(主键)：语义与性能

```sql
SELECT COUNT(*)            AS c_star,
       COUNT(1)            AS c_one,
       COUNT(id)           AS c_id,
       COUNT(score)        AS c_score,
       COUNT(student_name) AS c_name
FROM score;
```

预期结果（1 行）：c_star = 16，c_one = 16，c_id = 16，c_score = 13，c_name = 16。

讲解与追问回答：
- 语义：`COUNT(*)`、`COUNT(1)` 数行数；`COUNT(列)` 数该列非 NULL 的行数。id 是主键、student_name 是 NOT NULL，所以都等于 16；score 有 3 个 NULL，所以是 13。五个值里只有 c_score 不同，差别纯粹来自 NULL。
1. 「count(1) 比 count(*) 快」是老黄历（源自某些老版本/其他数据库的经验），InnoDB 里不成立：两者都会被优化成同样的执行方式，性能没有区别。InnoDB 执行 COUNT(*) 时会挑**最小的那棵二级索引**来扫（索引里只存索引列+主键，比聚簇索引的整行数据小得多），逐行计数，并不把所有列读出来。`*` 在这里不是「查所有列」的意思，只是「数行」的语法记号。没有二级索引时才扫聚簇索引。所以写 COUNT(*) 就行，可读性最好。
2. `COUNT(score)` 与 `COUNT(*)` 首先是**语义差别**：前者数「有成绩的行」，后者数「所有行」。只要需求是数某个可空列的非空个数（有成绩人数、已支付订单数里 paid_at 非空的那种），就必须用 COUNT(列)，用 COUNT(*) 会把 NULL 行也数进去，悄悄多算。性能上 COUNT(列) 如果该列有索引也可能走那个索引，但那是附带的，不是选它的理由。
3. 大表精确总数慢的解法，至少两个方向：
   - **维护计数**：单独一张计数表（或 Redis 计数器），写入/删除时同步增减，查总数 O(1)。代价是要保证计数和真实数据一致（事务里一起改、或对账任务定期校准），并发下计数行会成为热点。
   - **接受近似/缓存**：用 `SHOW TABLE STATUS` / `information_schema` 的估算行数（InnoDB 是采样估算，误差可达百分之几），或把 COUNT(*) 结果缓存几分钟。适合「大约多少条」的展示，不适合对账、分页总页数这种要精确的场景。
   - InnoDB 不能像 MyISAM 那样存一个总行数直接读，是因为 InnoDB 支持事务和 MVCC：同一时刻，不同事务看到的行数可以不同（你还没提交的插入，别人看不见），不存在一个对所有人都成立的「总行数」可以预存，只能按当前事务的可见性现数。MyISAM 不支持事务，所以它能存。

易错点：
- 为了「性能」把 COUNT(*) 改成 COUNT(1) 或 COUNT(主键)，在 InnoDB 里白改，还可能误导读代码的人。
- 把 COUNT(可空列) 当成数行数的写法——这是语义错误，不是风格问题。

### 9. 裸列 + 聚合函数：最高分是谁考的？

预期现象：MySQL 8 默认配置下**直接报错**，不返回结果：

```text
ERROR 1140 (42000): In aggregated query without GROUP BY, expression #1 of SELECT list
contains nonaggregated column 'exercise.score.student_name'; this is incompatible
with sql_mode=only_full_group_by
```

追问回答：
1. 拦它的是 `sql_mode` 里的 `ONLY_FULL_GROUP_BY`（MySQL 5.7.5 起默认开启）。它防的错误是：聚合查询里混入没有被聚合、也没有出现在 group by 里的「裸列」——整张表被压成 1 行时，student_name 到底该取哪一行的值，根本没有定义，数据库拒绝替你猜。
2. 关掉限制能跑，但返回的 student_name **不一定是赵六**：MAX(score) 是对全表算出的 100，而 student_name 取的是扫描过程中碰到的某一行（通常是第一行，比如张三），两者没有任何绑定关系。结果会变成「张三，100」这种张冠李戴，而且换个执行计划、加个索引，名字还可能变。聚合函数只对自己括号里的列负责，不会把「取得最大值的那一行」整行带出来。
3. 正确写法要先算出最高分、再回到表里找考这个分的人。子查询版（Day10 正式学，先看个眼熟）：

```sql
SELECT student_name, course_name, score
FROM score
WHERE score = (SELECT MAX(score) FROM score);
```

预期结果（1 行）：赵六 / Java / 100。这个写法天然能查出并列最高分的所有人（如果有两个人 100 分，返回 2 行），这正是「裸列+MAX」和 `ORDER BY score DESC LIMIT 1` 都做不到的——LIMIT 1 只取一个，并列时丢人，业务上要不要并列必须先确认。连接版（Day08）思路相同：把表和「最高分」这个单行结果 join 起来。

易错点：
- 看到网上老教程写 `SELECT ename, MAX(sal) FROM emp;` 还能跑——那是老版本 MySQL 或关了 ONLY_FULL_GROUP_BY 的环境，返回的名字不可靠，别学。
- 解决报错的正确方向是改 SQL（子查询/连接），不是关 sql_mode。关掉它等于把一类错误从「报错」降级成「悄悄给错答案」。
- 明天 group by 时同一条规则会以另一种形式出现：select 里出现的非聚合列，必须出现在 group by 里（或能被 group by 的列唯一确定）。今天先把「裸列没定义」这个直觉建立起来。
