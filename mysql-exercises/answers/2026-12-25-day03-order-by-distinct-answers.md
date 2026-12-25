# Day03 排序、distinct 去重 — 参考答案

- 日期：2026-12-25
- 对应题目：`../2026-12-25-day03-order-by-distinct.md`
- 说明：先做完再看。每题含完整 SQL + 讲解 + 预期结果 + 易错点。预期结果中，凡是题目没有用排序条件定死的并列顺序，都注明「顺序不保证」，不要把某一次运行的偶然顺序当成标准答案。

## 初级

### 1. 单列降序

```sql
SELECT student_name, course, score
FROM student_score
ORDER BY score DESC;
```

讲解：

- `ORDER BY` 写在 `WHERE` 之后（本题没有 `WHERE`），是整个查询的最后一步：先选出要显示的行和列，最后再排序。
- `DESC` 是降序（descending，从大到小），`ASC` 是升序（ascending，从小到大），不写默认 `ASC`。建议显式写出，可读性更好，也避免以后改代码时看错。
- NULL 的位置：MySQL 把 NULL 当作「比任何值都小」。所以升序时 NULL 在最前面，降序时 NULL 在最后面。本题降序，缺考的 3 行排在最后。

预期结果（14 行）：

| student_name | course | score |
|---|---|---|
| 郑一 | 英语 | 95 |
| 张小明 | Java | 92 |
| 王大锤 | Java | 92 |
| 李小红 | Java | 88 |
| 赵六 | MySQL | 88 |
| 周九 | 英语 | 88 |
| 张小明 | MySQL | 85 |
| 李小红 | MySQL | 85 |
| 孙八 | MySQL | 76 |
| 王大锤 | 英语 | 76 |
| 刘备 | Java | 60 |
| 钱七 | MySQL | NULL |
| 吴十 | 英语 | NULL |
| 关羽 | Java | NULL |

注意：同分行之间（如两个 92 分、三个 88 分、三个 NULL）的先后顺序不保证，换个执行计划就可能变。第 6、9 题会专门处理这件事。

易错点：

- 以为 NULL 是 0 分。NULL 表示「没有值/缺考」，排序时按最小值处理，但语义上和 0 完全不同；如果业务上缺考应该排最后，降序正好满足，升序就要额外处理（第 4 题）。
- 把 `ORDER BY` 写在 `WHERE` 前面，语法直接报错。

### 2. distinct 单列去重

```sql
SELECT DISTINCT course
FROM student_score;
```

讲解：

- `DISTINCT` 紧跟在 `SELECT` 后面，作用是把结果集里重复的行合并成一行。14 行数据里课程只有 Java、MySQL、英语三种，所以返回 3 行。
- 不写 `ORDER BY` 时，这 3 行的出现顺序不保证（可能是 Java、MySQL、英语，也可能换个顺序），想要固定顺序就自己加 `ORDER BY course`。

预期结果（3 行，顺序不保证）：Java、MySQL、英语。

易错点：

- `SELECT course DISTINCT ...` 是错的，`DISTINCT` 必须紧跟 `SELECT`。
- 以为 `DISTINCT` 只修饰它后面那一列——多列时它修饰的是整行组合，见第 5 题。

### 3. 多列排序

```sql
SELECT student_name, class_name, course, score
FROM student_score
ORDER BY class_name ASC, score DESC;
```

讲解：

- 多列排序按书写顺序逐级比较：先比 `class_name`，班级不同就已经分出先后，根本不会看分数；只有班级相同（第一级打平）时，才用第二级 `score DESC` 分胜负。所以第二个条件只在「同一班级内部」起作用。
- 每一列的升/降序独立指定：`class_name ASC, score DESC` 表示班级从小到大、班内分数从大到小。写成 `ORDER BY class_name, score DESC` 效果相同（第一列默认升序），但显式写 `ASC` 更清楚。
- 班内降序时 NULL（缺考）排在该班最后，道理同第 1 题。

预期结果（14 行）：

| student_name | class_name | course | score |
|---|---|---|---|
| 郑一 | 1班 | 英语 | 95 |
| 张小明 | 1班 | Java | 92 |
| 李小红 | 1班 | Java | 88 |
| 赵六 | 1班 | MySQL | 88 |
| 周九 | 1班 | 英语 | 88 |
| 张小明 | 1班 | MySQL | 85 |
| 李小红 | 1班 | MySQL | 85 |
| 王大锤 | 2班 | Java | 92 |
| 孙八 | 2班 | MySQL | 76 |
| 王大锤 | 2班 | 英语 | 76 |
| 钱七 | 2班 | MySQL | NULL |
| 吴十 | 2班 | 英语 | NULL |
| 刘备 | 3班 | Java | 60 |
| 关羽 | 3班 | Java | NULL |

同班同分行之间顺序不保证。

易错点：

- 写成 `ORDER BY score DESC, class_name ASC`：那是先按分数全局排序、分数相同再比班级，结果完全不同。排序键的书写顺序就是优先级顺序。

## 中级

### 4. NULL 排到最后

```sql
SELECT student_name, course, score
FROM student_score
ORDER BY score IS NULL, score ASC;
```

讲解：

- 直接 `ORDER BY score ASC` 时 NULL 被当作最小值，缺考的 3 行会排在最前面，不符合需求。
- `score IS NULL` 是一个布尔表达式：缺考行返回 1，有成绩行返回 0。先按它升序（默认 `ASC`），0 的一组（有成绩）排前面，1 的一组（缺考）排后面；再按 `score ASC`，组内从低到高。两个排序键配合，就实现了「NULL 最后、其余升序」。
- 同理，「降序且 NULL 在最前面」可以写 `ORDER BY score IS NULL DESC, score DESC`。记住这个套路：用 `IS NULL` 表达式单独控制 NULL 的位置，不要指望默认行为符合业务。

预期结果（14 行）：刘备 60 → 孙八 76、王大锤 76 → 张小明 85、李小红 85 → 李小红 88、赵六 88、周九 88 → 张小明 92、王大锤 92 → 郑一 95 → 钱七 NULL、吴十 NULL、关羽 NULL。同分及 NULL 组内顺序不保证。

易错点：

- 写 `ORDER BY score IS NULL DESC, score ASC`：`DESC` 会把缺考组（1）排到前面，适得其反。
- 用 `score = NULL` 判断缺考：和 NULL 比较永远得不到真，必须用 `IS NULL`（Day02 第 6 题的坑）。

### 5. distinct 多列：去的是「组合」

（a）

```sql
SELECT DISTINCT class_name, course
FROM student_score
ORDER BY class_name ASC, course ASC;
```

（b）是「(class_name, course) 这一对组合去重」，不是两列各自去重。

讲解：

- `DISTINCT` 作用于 `SELECT` 后面的整行：只有当一行里的所有列都和另一行完全相同，才算重复、才被合并。
- 用行数验证：班级有 3 种（1班、2班、3班），课程有 3 种（Java、MySQL、英语）。如果两列各自去重，结果说不通（一行里两个值没法各自独立）；实际组合是：1班有 Java/MySQL/英语 3 种，2班有 Java/MySQL/英语 3 种，3班只有 Java 1 种，合计 7 行。`DISTINCT class_name` 单独查是 3 行，`DISTINCT course` 是 3 行，组合查是 7 行，正好证明去重单位是组合。
- 课程升序时 Java、MySQL（拉丁字母）排在英语（汉字）前面，这是字符集排序规则（collation）决定的，第 9 题展开。

预期结果（7 行）：

| class_name | course |
|---|---|
| 1班 | Java |
| 1班 | MySQL |
| 1班 | 英语 |
| 2班 | Java |
| 2班 | MySQL |
| 2班 | 英语 |
| 3班 | Java |

易错点：

- 需求是「每个班级只出现一次」时却写 `DISTINCT class_name, course`，会因为课程不同把同一班级带出多行。先想清楚去重单位到底是单列还是组合。
- `SELECT DISTINCT class_name, DISTINCT course` 语法错误，`DISTINCT` 只能出现一次、紧跟 `SELECT`。

### 6. 按别名排序 + 并列时定序

```sql
SELECT student_name, course, score, score + 5 AS bonus_score
FROM student_score
WHERE score IS NOT NULL
ORDER BY bonus_score DESC, id ASC;
```

讲解：

- SQL 的逻辑执行顺序大致是：`FROM` → `WHERE` → `SELECT`（计算表达式、定别名）→ `ORDER BY`。`ORDER BY` 在 `SELECT` 之后执行，此时别名 `bonus_score` 已经存在，所以能按别名排序；`WHERE` 在 `SELECT` 之前执行，别名还不存在，`WHERE bonus_score > 90` 会报「Unknown column 'bonus_score'」。这也是 MySQL 允许 `ORDER BY` 用别名、而标准 SQL 里 `WHERE` 不能用别名的原因。
- 第二个排序键 `id ASC` 是给并列行定序：加分后同分的人按 id 从小到大，顺序唯一确定。id 虽然没出现在 `SELECT` 列表里，但普通查询（无 `DISTINCT`）的 `ORDER BY` 可以引用表里任意列。
- 也可以写 `ORDER BY score + 5 DESC, id ASC`（按表达式排）或 `ORDER BY 4 DESC, id ASC`（按列位置排，4 指第 4 列）。按位置排最脆弱：以后往 `SELECT` 里加一列，排序就悄悄错位，实际项目里优先用别名或列名。

预期结果（11 行，缺考 3 行被 `WHERE` 过滤）：

| student_name | course | score | bonus_score |
|---|---|---|---|
| 郑一 | 英语 | 95 | 100 |
| 张小明 | Java | 92 | 97 |
| 王大锤 | Java | 92 | 97 |
| 李小红 | Java | 88 | 93 |
| 赵六 | MySQL | 88 | 93 |
| 周九 | 英语 | 88 | 93 |
| 张小明 | MySQL | 85 | 90 |
| 李小红 | MySQL | 85 | 90 |
| 孙八 | MySQL | 76 | 81 |
| 王大锤 | 英语 | 76 | 81 |
| 刘备 | Java | 60 | 65 |

因为加了 `id ASC` 定序，这次每一行的位置都是确定的。

易错点：

- 在 `WHERE` 里用别名过滤，报错后以为是别名写错了——其实是执行顺序问题，过滤条件要写原表达式 `WHERE score + 5 > 90`。
- 忘记过滤 NULL：`NULL + 5` 还是 NULL（Day01 第 4 题），不过滤的话缺考行会以 NULL 的 bonus_score 出现在结果末尾。

## 高级

### 7. DISTINCT + ORDER BY 报错排查

预测：跑不了，MySQL 直接报错：

```text
ERROR 3065 (HY000): Expression #1 of ORDER BY clause is not in SELECT list,
references column 'exercise.student_score.score' which is not in SELECT list;
this is incompatible with DISTINCT
```

讲解：

- `DISTINCT` 把结果压成每个班级一行：1班只剩一行。可是 1班在原表里有 95、92、88、88、88、85、85 共 7 个不同的 score，去重后的那一行到底该用哪个 score 参与排序？语义上无法确定，所以 MySQL 干脆禁止：带 `DISTINCT` 时，`ORDER BY` 引用的列必须出现在 `SELECT` 列表里。
- 对比第 6 题：没有 `DISTINCT` 时 `ORDER BY id`（id 不在 `SELECT` 里）完全合法。限制只在 `DISTINCT` 出现时生效，因为只有这时一行结果对应多行原始数据、排序键会变得含糊。

改法一，只列班级、按班级名排序：

```sql
SELECT DISTINCT class_name
FROM student_score
ORDER BY class_name ASC;
```

预期结果 3 行：1班、2班、3班。

改法二，「每个班级按最高分排序」的思路：必须先把每个班级的多行聚合成一行，算出一个确定的代表值（最高分），再对聚合结果排序。也就是 `GROUP BY class_name` 分组 + `MAX(score)` 取最高分 + `ORDER BY` 最高分降序。分组函数和分组查询是 Day06~07 的内容，到那时这题就是一道标准题；今天先记住「一行结果对应多行数据时，排序键必须先聚合出确定值」这个原则。

易错点：

- 把 `score` 加进 `SELECT` 列表「修」报错：`SELECT DISTINCT class_name, score ... ORDER BY score DESC` 确实能跑，但语义变了——去重单位变成 (班级, 分数) 组合，1班会出现 4 行（95/92/88/85，见第 8 题），不再是「列出所有班级」。能跑不等于对。

### 8. distinct 对 NULL 的处理

（a）返回 7 行：95、92、88、85、76、60、NULL。NULL 只出现 1 次。

（b）返回 9 行，比 (a) 多 2 行。

讲解：

- `DISTINCT` 判断重复时，多个 NULL 被视为「相同」而合并成一行。这和 `WHERE score = NULL` 查不到任何行并不矛盾：比较运算符里 NULL 参与比较结果是 UNKNOWN（不知道），而去重/分组时 MySQL 规定所有 NULL 归为同一组。记住这组对照：`=` 认为 NULL 和谁都不相等（包括它自己），`DISTINCT`/`GROUP BY` 认为所有 NULL 是同一类。
- (a) 分数种数：95、92、88、85、76、60 共 6 种非空分数 + 1 个 NULL = 7 行。
- (b) 去重单位是 (班级, 分数) 组合：1班有 95、92、88、85 共 4 种；2班有 92、76、NULL 共 3 种；3班有 60、NULL 共 2 种；合计 9 行。比 (a) 多，是因为同一个分数出现在不同班级时算不同组合（92 分在 1班、2班各一行），NULL 也在 2班、3班各出现一行。

预期结果 (b)（不写 `ORDER BY` 时顺序不保证，这里按班级、分数降序列出便于核对）：

| class_name | score |
|---|---|
| 1班 | 95 |
| 1班 | 92 |
| 1班 | 88 |
| 1班 | 85 |
| 2班 | 92 |
| 2班 | 76 |
| 2班 | NULL |
| 3班 | 60 |
| 3班 | NULL |

易错点：

- 以为 (a) 会返回 9 行（6 种分数 + 3 个 NULL 各一行）。NULL 在去重时只算一行，这是高频面试点。
- 数 (b) 时漏掉 3班的 NULL，或把 1班的 88（出现 3 次）数成多行。

### 9. 没有 ORDER BY 就没有顺序 + 中文排序

（a）不保证。不写 `ORDER BY` 时，MySQL 对返回顺序不做任何承诺。

讲解：

- 平时看起来按 id 排好，是假象：InnoDB 的表数据按主键组织（聚簇索引），全表扫描时顺着主键顺序读，查出来自然像按 id 排的。但这只是某一次执行计划的副产品，不是语义保证。
- 顺序会变的情形举例：优化器改走某个二级索引扫描（按那个索引的顺序返回）；加了 `WHERE` 条件后走索引范围扫描；数据量变大后出现并行/排序优化；表结构或索引变更后执行计划改变。任何一种都可能让「一直好好的顺序」突然变掉，而且不报错、最难排查。
- 要保证顺序唯一确定：写 `ORDER BY`，且排序键要能把每一行都区分开。只写 `ORDER BY score DESC` 还不够——同分的行之间顺序仍不保证；要再补一个唯一键定序，如 `ORDER BY score DESC, id ASC`（第 6 题的做法）。这在分页场景尤其致命：顺序不确定，翻页就会重复或漏行（分页是 Day11 的 limit，到时还会回来）。

（b）不是按拼音。字符串排序由排序规则（collation）决定。

讲解：

- 每个字符串列都有自己的 collation（由列/表/库的字符集设置决定，本表是 utf8mb4，MySQL 8 默认 collation 是 `utf8mb4_0900_ai_ci`）。它规定了字符之间谁大谁小：拉丁字母按字母序（且 `_ci` 表示不区分大小写），汉字在默认规则下大致按 Unicode 编码顺序排，不是拼音、也不是笔画，所以 `ORDER BY student_name` 的结果看起来会「没规律」。
- 产品要求按拼音排序时的思路，三选一：① 给列改用中文拼音排序规则，如 gb18030 字符集的 `gb18030_chinese_ci`（改字符集要评估存量数据和连接配置）；② 经典技巧 `ORDER BY CONVERT(student_name USING gbk)`，借 GBK 编码的排列近似拼音序（老项目常见，新项目慎用，要先验证结果）；③ 业务层维护一个拼音字段（如 `name_pinyin`），写入时生成、排序时用它——最可控，大型系统常用。选哪种取决于数据规模和改造成本，但共同点是：不能指望默认 collation 恰好是拼音序。

易错点：

- 在代码里依赖无 `ORDER BY` 的返回顺序（比如默认第一行是最新数据），上线后执行计划一变就出 bug。
- 以为中文排序不对是「数据库 bug」或字符集坏了——先查 collation：`SHOW CREATE TABLE student_score;` 看列的字符集与排序规则，再谈改法。
