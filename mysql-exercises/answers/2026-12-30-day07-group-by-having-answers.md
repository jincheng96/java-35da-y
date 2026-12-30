# Day07 分组查询 group by / having 参考答案

- 日期：2026-12-30
- 说明：先做完题目再看。所有预期结果都基于题目里的初始化数据（13 行：10 号部门 3 人、20 号部门 4 人、30 号部门 5 人、诸葛亮 deptno 为 NULL；comm 有 NULL 也有 0）。

核心口诀（今天 9 道题全围绕它）：**where 过滤行（分组前），having 过滤组（分组后）**。group by 把行按分组列的值切成组，每组输出一行；NULL 自成一组。聚合函数忽略 NULL 的规则（Day06）继续生效。

## 初级

### 1. 按部门分组统计

```sql
SELECT deptno,
       COUNT(*)            AS emp_count,
       SUM(sal)            AS total_sal,
       ROUND(AVG(sal), 2)  AS avg_sal,
       MAX(sal)            AS max_sal,
       MIN(sal)            AS min_sal
FROM emp
GROUP BY deptno
ORDER BY deptno;
```

讲解：
- `GROUP BY deptno` 把 13 行按 deptno 的值切组：10、20、30 各一组，诸葛亮的 deptno 是 NULL，**所有 NULL 被归为同一组**（分组时 NULL 之间视为「相等」，这和 `NULL = NULL` 为假不矛盾——分组用的是另一套比较规则）。
- 每组输出一行，组内的 COUNT/SUM/AVG/MAX/MIN 只统计本组行。
- `ORDER BY deptno` 升序时 NULL 排最前面（MySQL 里 NULL 是最小值）。

预期结果（4 行）：

| deptno | emp_count | total_sal | avg_sal | max_sal | min_sal |
|---|---|---|---|---|---|
| NULL | 1 | 2000 | 2000.00 | 2000 | 2000 |
| 10 | 3 | 15500 | 5166.67 | 9000 | 3000 |
| 20 | 4 | 23700 | 5925.00 | 8000 | 3200 |
| 30 | 5 | 25800 | 5160.00 | 9500 | 2800 |

易错点：
- 以为 deptno 为 NULL 的行会被 group by 丢掉——不会，它自成一组。要排除它得自己写 `WHERE deptno IS NOT NULL`。
- 不写 ORDER BY 时 MySQL 8 不保证分组结果的顺序（老版本 group by 会顺带排序，8.0 起不再保证），要顺序就显式写 ORDER BY。

### 2. 按职位分组，按平均工资排序

```sql
SELECT job,
       COUNT(*)           AS emp_count,
       ROUND(AVG(sal), 2) AS avg_sal
FROM emp
GROUP BY job
ORDER BY avg_sal DESC;
```

讲解：
- 5 个职位各一组。MANAGER 3 人（9000+8000+9500）平均 8833.33；ANALYST 2 人（6000+6500）平均 6250；SALESMAN 3 人（4000+4500+5000）平均 4500；CLERK 4 人（3000+3500+3200+2800）平均 3125；INTERN 只有诸葛亮 2000。
- `ORDER BY` 里写别名 `avg_sal` 和写 `AVG(sal)` 都可以，MySQL 都支持；用别名更简洁，也避免把表达式抄错。注意排序用的是别名指向的 ROUND 后的值，本例不影响顺序；如果两组平均值很接近、ROUND 后并列，排序稳定性要注意，严谨时用 `ORDER BY AVG(sal) DESC` 排未舍入的值。

预期结果（5 行）：

| job | emp_count | avg_sal |
|---|---|---|
| MANAGER | 3 | 8833.33 |
| ANALYST | 2 | 6250.00 |
| SALESMAN | 3 | 4500.00 |
| CLERK | 4 | 3125.00 |
| INTERN | 1 | 2000.00 |

易错点：
- `ORDER BY AVG(sal) DESC` 里聚合函数在 order by 中是合法的（分组后每组算出一个值再排序），不要和 where 里不能写聚合函数混淆。
- 别名可以在 ORDER BY 里用，但不能在 WHERE 里用（第 8 题展开）。

### 3. where 先过滤，再分组

```sql
SELECT deptno,
       COUNT(*)           AS emp_count,
       ROUND(AVG(sal), 2) AS avg_sal
FROM emp
WHERE sal >= 4000
GROUP BY deptno
ORDER BY deptno;
```

讲解：
- 执行顺序是先 where 后 group by：先把 sal < 4000 的行全部剔除（李四 3000、王五 3500、周九 3200、张飞 2800、诸葛亮 2000，共 5 行），剩 8 行再分组。
- 10 号部门只剩张三 1 人，平均工资就是 9000；20 号部门剩赵六、钱七、孙八 3 人，平均 (8000+6000+6500)/3 = 6833.33；30 号部门剩吴十、郑一、刘备、关羽 4 人，平均 (9500+4000+4500+5000)/4 = 5750。
- 诸葛亮那组整个消失：他唯一的一行被 where 过滤掉了，组里没有行，组就不存在。**where 过滤后为空的组不会出现在结果里**，这和第 1 题 NULL 组出现是两回事。

预期结果（3 行）：

| deptno | emp_count | avg_sal |
|---|---|---|
| 10 | 1 | 9000.00 |
| 20 | 3 | 6833.33 |
| 30 | 4 | 5750.00 |

易错点：
- 把「只统计 sal >= 4000 的人」误写成 having 条件——having 是对整组判断，没法剔除组内的个别行。行级条件永远放 where。
- 误以为 10 号部门平均工资还是 5166.67——分母已经变成过滤后的 1 人。

## 中级

### 4. having 过滤分组

```sql
SELECT deptno,
       COUNT(*)  AS emp_count,
       SUM(sal)  AS total_sal
FROM emp
GROUP BY deptno
HAVING COUNT(*) >= 4
ORDER BY emp_count DESC;
```

讲解：
- 先分组得到 4 组（NULL 组 1 人、10 号 3 人、20 号 4 人、30 号 5 人），having 再按组条件筛掉 NULL 组和 10 号部门。
- `WHERE COUNT(*) >= 4` 会直接报错（Invalid use of group function）：where 在分组之前逐行执行，那时还没有「组」，COUNT(*) 无从计算。聚合函数只能出现在 select、having、order by 里，不能出现在 where 里。

预期结果（2 行）：

| deptno | emp_count | total_sal |
|---|---|---|
| 30 | 5 | 25800 |
| 20 | 4 | 23700 |

易错点：
- having 条件里写别名 `HAVING emp_count >= 4` 在 MySQL 里也可以（扩展语法），标准 SQL 不允许；自己写代码时两种都行，知道这是 MySQL 特性即可。
- 人数条件这种「组级条件」只能放 having；反过来 deptno = 10 这种行级条件放 having 虽然能跑但不该放（第 8 题）。

### 5. count(*) 与 count(comm) 在分组里的差别

```sql
-- 基础版
SELECT deptno,
       COUNT(*)     AS emp_count,
       COUNT(comm)  AS comm_count,
       SUM(comm)    AS total_comm
FROM emp
GROUP BY deptno
ORDER BY deptno;

-- 加 having 版
SELECT deptno,
       COUNT(*)     AS emp_count,
       COUNT(comm)  AS comm_count,
       SUM(comm)    AS total_comm
FROM emp
GROUP BY deptno
HAVING COUNT(comm) >= 2
ORDER BY deptno;
```

讲解：
- Day06 的规则在每组内继续生效：`COUNT(*)` 数行，`COUNT(comm)` 只数 comm 非 NULL 的行，`SUM(comm)` 跳过 NULL。
- 10 号部门：张三 comm 为 NULL、李四 comm = 0、王五 comm 为 NULL，所以 emp_count = 3、comm_count = 1（只有李四，0 是非 NULL，算数）、total_comm = 0（只加李四的 0）。
- 20 号部门：钱七 500、周九 200 有记录，comm_count = 2，total_comm = 700。
- 30 号部门：郑一 1200、刘备 0、关羽 800，comm_count = 3，total_comm = 2000。
- 诸葛亮那组：comm 是 NULL，comm_count = 0，`SUM(comm)` 对全 NULL 的组返回 **NULL 不是 0**（和 Day06 第 7 题空集合一个道理：没有可加的数）。
- having 版只保留 comm_count >= 2 的 20、30 号部门。

预期结果（基础版 4 行）：

| deptno | emp_count | comm_count | total_comm |
|---|---|---|---|
| NULL | 1 | 0 | NULL |
| 10 | 3 | 1 | 0 |
| 20 | 4 | 2 | 700 |
| 30 | 5 | 3 | 2000 |

having 版剩 20、30 两行。

易错点：
- 把 10 号部门 comm_count 答成 0——comm = 0 是真实记录，COUNT(comm) 数的是非 NULL，0 要算。
- 把诸葛亮组 total_comm 答成 0——全 NULL 组 SUM 返回 NULL。前端展示要 0 的话用 `COALESCE(SUM(comm), 0)`，但要想清「没数据」和「数据为 0」的区别（10 号部门的 0 是真有记录合计为 0）。

### 6. 多列分组

```sql
SELECT deptno,
       job,
       COUNT(*)           AS emp_count,
       ROUND(AVG(sal), 2) AS avg_sal
FROM emp
GROUP BY deptno, job
HAVING COUNT(*) >= 2
ORDER BY deptno;
```

讲解：
- 多列分组的分组键是组合值：deptno 和 job 都相同才算同一组。全部组合有：(10,MANAGER)1 人、(10,CLERK)2 人、(20,MANAGER)1 人、(20,ANALYST)2 人、(20,CLERK)1 人、(30,MANAGER)1 人、(30,SALESMAN)3 人、(30,CLERK)1 人、(NULL,INTERN)1 人，共 9 组。
- having 筛掉人数为 1 的组，剩 3 组：10 号 CLERK（李四 3000、王五 3500，平均 3250）、20 号 ANALYST（钱七 6000、孙八 6500，平均 6250）、30 号 SALESMAN（4000+4500+5000，平均 4500）。
- `GROUP BY job, deptno` 分出的组完全一样，分组键的列顺序不影响分组结果；区别只在不写 ORDER BY 时的默认输出顺序（MySQL 8 本来也不保证）。要确定顺序永远写 ORDER BY。
- 诸葛亮组 (NULL, INTERN) 只有 1 人，被 having 筛掉，和 NULL 本身无关。

预期结果（3 行）：

| deptno | job | emp_count | avg_sal |
|---|---|---|---|
| 10 | CLERK | 2 | 3250.00 |
| 20 | ANALYST | 2 | 6250.00 |
| 30 | SALESMAN | 3 | 4500.00 |

易错点：
- 以为多列分组是「先按 deptno 分、再在组内按 job 分」的两层结果——输出仍然是每组合一行，没有小计行（小计是 WITH ROLLUP 的事，以后再说）。
- select 里出现 deptno、job 两列是合法的，因为它们都在 group by 里（第 7 题判断标准）。

## 高级

### 7. 分组后查裸列：每个部门工资最高的人是谁

参考 SQL / 结论：原 SQL 在 MySQL 8 默认配置下报错，不能直接用；正确写法要等 Day08/Day10，今天先理解原理。

讲解：
- （1）报错 `Expression #2 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'emp.ename' ... incompatible with sql_mode=only_full_group_by`。拦截的是 `ONLY_FULL_GROUP_BY`（MySQL 5.7+ 默认开启）。它防的正是 Day06 第 9 题那个错误：组内有多行，ename 有多个候选值，数据库不知道该显示哪一个，硬选一个就是随机/不可预测的结果，极易误导业务。
- （2）判断标准：select 里的每一列，要么出现在 group by 里，要么被聚合函数包住，要么函数依赖于 group by 的列。deptno 在 group by 里，每组只有一个 deptno 值，所以合法；ename 既不在 group by 里、也没被聚合，组内多行多个值，不合法。COUNT(*) 是聚合，合法。
- （3）`GROUP BY id` 再查 ename 不报错：id 是主键，每组只有一行，ename 函数依赖于 id（一个 id 唯一确定一行），MySQL 能识别这种依赖。但结果是每人一行、MAX(sal) 就是本人工资，分组毫无意义——语法合法不等于业务有用。
- （4）思路：group by + MAX(sal) 只能算出「每个部门的最高工资数值」，拿不到「是谁」这一行的其他列。正确做法是先算出每组最高值，再回表匹配工资等于最高值的行（Day10 子查询），或用连接（Day08）。并列最高时（如某部门两人同为最高工资）应该查出两行，写 SQL 时要预想并列，不能用 limit 1 硬截断——这是这类题最常见的业务坑。

易错点：
- 关掉 ONLY_FULL_GROUP_BY 让它「能跑」——返回的 ename 是组内任意一行（通常是扫描到的第一行），和 MAX(sal) 毫无关系，10 号部门可能显示李四配 9000。千万不要用关 sql_mode 解决这类报错。
- 以为 `MAX(ename)` 能拿到最高工资的人——那取的是姓名字典序最大，和工资无关。

### 8. where / having / 别名：执行顺序与写法优化

参考结论：A 报错，B、C 正常运行。

讲解：
- 逻辑执行顺序：`FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT`。记住这条链，where/having/别名的问题全能推出来。
- A 报错（Unknown column 'avg_sal' in 'where clause'）：where 执行时 select 还没执行，别名 avg_sal 还不存在；而且 AVG(sal) 是聚合值，分组前也不存在。两个原因叠加，where 里既不能用 select 别名，也不能用聚合函数。
- B 正常：having 在 group by 之后、select 之前执行，MySQL 允许 having 引用 select 别名（扩展语法），avg_sal 已经能算出来。结果：平均工资 > 5000 的部门是 10（5166.67）、20（5925）、30（5160），NULL 组 2000 被筛掉，共 3 行。
- C 正常：deptno 在 group by 里、c 是别名，having 都能用，结果是 10、20、30 三个部门（人数都 >= 3 且 deptno 非 NULL）。
- （2）C 的 `deptno IS NOT NULL` 放 having 结果正确，但挪到 where 更好：where 先剔除诸葛亮那一行，参与分组的行更少；having 是分完组再把整组扔掉，白分组一次。原则：**能在 where 过滤的就别留到 having**，having 只留必须看组结果的条件（聚合条件）。注意 deptno 这类分组列条件放 where 和 having 结果相同，但 sal >= 4000 这类行级条件放 having 就完全变了意思（第 3 题）。
- （3）根本原因：where 是分组前的逐行过滤，执行时组还不存在，聚合函数没有输入；having 是分组后的逐组过滤，组已形成。必须放 having 的：对聚合结果的条件（COUNT(*) >= 4、AVG(sal) > 5000）。应该放 where 的：对原始行列值的条件（deptno = 10、sal >= 4000、deptno IS NOT NULL）。

预期结果：A 报错；B 返回 10/20/30 三行（avg_sal 分别 5166.67、5925.00、5160.00，未 ROUND 时是 5166.6667 等）；C 返回 10/20/30 三行，c 分别 3、4、5。

易错点：
- 在 where 里用别名是前端转后端最常见的 SQL 报错之一，记住别名最早能在 having（MySQL 扩展）和 order by 里用。
- 把所有条件一股脑塞 having「反正能跑」——结果可能对，但性能差；行级条件塞 having 还可能改变语义。

### 9. 按表达式分组：工资档位统计 + NULL 组的去向

```sql
-- (a) 档位分组（IF 嵌套版）
SELECT IF(sal >= 8000, '高薪', IF(sal >= 4000, '中薪', '低薪')) AS sal_level,
       COUNT(*)           AS emp_count,
       ROUND(AVG(sal), 2) AS avg_sal,
       SUM(sal)           AS total_sal
FROM emp
GROUP BY sal_level
ORDER BY MIN(sal) DESC;

-- (a) 等价的 CASE WHEN 版（把表达式在 group by 里重复一遍，标准 SQL 写法）
SELECT CASE WHEN sal >= 8000 THEN '高薪'
            WHEN sal >= 4000 THEN '中薪'
            ELSE '低薪' END AS sal_level,
       COUNT(*)           AS emp_count,
       ROUND(AVG(sal), 2) AS avg_sal,
       SUM(sal)           AS total_sal
FROM emp
GROUP BY CASE WHEN sal >= 8000 THEN '高薪'
              WHEN sal >= 4000 THEN '中薪'
              ELSE '低薪' END
ORDER BY MIN(sal) DESC;

-- (b)
SELECT COUNT(DISTINCT deptno) FROM emp;
```

讲解：
- （a）group by 的对象可以是表达式，不只是列。MySQL 允许 `GROUP BY sal_level` 直接用 select 别名分组（扩展语法）；标准 SQL 要把表达式重复写一遍。两种写法结果相同。
- 高薪档：张三 9000、赵六 8000、吴十 9500，共 3 人，总和 26500，平均 8833.33。中薪档：钱七 6000、孙八 6500、郑一 4000、刘备 4500、关羽 5000，共 5 人，总和 26000，平均 5200。低薪档：李四 3000、王五 3500、周九 3200、张飞 2800、诸葛亮 2000，共 5 人，总和 14500，平均 2900。
- 排序用 `ORDER BY MIN(sal) DESC`：高薪组最小工资 8000、中薪组 4000、低薪组 2000，降序正好高→中→低。如果按 sal_level 字符串排序，中文按字符集排序结果不可靠，不要指望它排对档位顺序。
- 边界注意：sal = 8000 的赵六进高薪（>= 8000），sal = 4000 的郑一进中薪（>= 4000）。档位边界写错一位，人就串档，这是报表类需求最常见的对账差异来源。
- （b）`COUNT(DISTINCT deptno)` = 3：COUNT 忽略 NULL，只数 10、20、30 三个不同值。而第 1 题 group by 得到 4 组，因为 NULL 自成一组。汇报「公司有几个部门」应该用 3（未分配部门的诸葛亮不算一个部门），但要意识到还有 1 人未分配——只报 3 会掩盖数据完整性问题，严谨的报表会同时报未分配人数。
- （c）`SELECT DISTINCT deptno FROM emp` 和 `SELECT deptno FROM emp GROUP BY deptno` 结果一样，都是 4 行（含 NULL）。只要去重列值，distinct 就够了，写法更直白；需要同时算每组的聚合（人数、平均工资）或用 having 筛组时，必须 group by。面试里被问「distinct 和 group by 区别」，核心就是：distinct 只去重，group by 是分组后还能聚合和过滤组。

预期结果（a，3 行）：

| sal_level | emp_count | avg_sal | total_sal |
|---|---|---|---|
| 高薪 | 3 | 8833.33 | 26500 |
| 中薪 | 5 | 5200.00 | 26000 |
| 低薪 | 5 | 2900.00 | 14500 |

（b）结果为 3。

易错点：
- `GROUP BY sal_level` 是 MySQL 扩展，搬到其他数据库可能报错；写通用 SQL 时重复表达式。
- 档位顺序靠字符串排——中文档位名排序结果取决于字符集 collation，必须用 MIN(sal) 这类数值键或自定义排序。
- 忘了 NULL 组存在：COUNT(DISTINCT deptno) 和分组组数对不上时，先想 NULL。
