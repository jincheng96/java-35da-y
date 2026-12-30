# Day07 分组查询 group by / having

- 日期：2026-12-30
- 来源：《MySQL》第 20~21 节（分组查询、having）
- 规则：先独立做完 9 道题，再看 `answers/` 里的参考答案；每题把你写的 SQL 贴在本题下方，方便晚间核对。
- 本套场景：员工表 emp（与 Day05 电商订单、Day06 学生选课轮换）。故意埋了几个点：诸葛亮 `deptno` 为 NULL（还没分配部门）、多名员工 `comm` 为 NULL（无提成记录）、李四和刘备 `comm = 0`（有记录但提成 0），用来练 NULL 在分组和聚合里的表现。

## 准备：初始化测试数据

```sql
CREATE DATABASE IF NOT EXISTS exercise DEFAULT CHARACTER SET utf8mb4;
USE exercise;

DROP TABLE IF EXISTS emp;
CREATE TABLE emp (
  id     INT PRIMARY KEY,
  ename  VARCHAR(20) NOT NULL,
  job    VARCHAR(20) NOT NULL,
  sal    INT NOT NULL,          -- 月薪
  comm   INT,                   -- 提成，NULL = 无提成记录，0 = 有记录但为 0
  deptno INT                    -- 部门编号，NULL = 还没分配部门
);

INSERT INTO emp VALUES
(1,  '张三',   'MANAGER',  9000, NULL, 10),
(2,  '李四',   'CLERK',    3000, 0,    10),
(3,  '王五',   'CLERK',    3500, NULL, 10),
(4,  '赵六',   'MANAGER',  8000, NULL, 20),
(5,  '钱七',   'ANALYST',  6000, 500,  20),
(6,  '孙八',   'ANALYST',  6500, NULL, 20),
(7,  '周九',   'CLERK',    3200, 200,  20),
(8,  '吴十',   'MANAGER',  9500, NULL, 30),
(9,  '郑一',   'SALESMAN', 4000, 1200, 30),
(10, '刘备',   'SALESMAN', 4500, 0,    30),
(11, '关羽',   'SALESMAN', 5000, 800,  30),
(12, '张飞',   'CLERK',    2800, NULL, 30),
(13, '诸葛亮', 'INTERN',   2000, NULL, NULL);
```

## 初级（3 道）

### 1. 按部门分组统计
按 `deptno` 分组，显示每个部门的：部门编号、人数（`COUNT(*)`，别名 `emp_count`）、工资总和（别名 `total_sal`）、平均工资保留 2 位（别名 `avg_sal`）、最高工资（别名 `max_sal`）、最低工资（别名 `min_sal`），结果按 `deptno` 升序。
先预测：返回几行？诸葛亮那一行（deptno 为 NULL）会出现吗、排在第几行？10 号部门的平均工资是多少？

我的 SQL / 预测：

```sql
SELECT deptno, count(*) AS emp_count, sum(sal) AS total_sal, ROUND(avg(sal),2) AS avg_sal, max(sal) AS max_sal, min(sal) AS min_sal from emp GROUP BY deptno ORDER BY DEPTNO ASC
```

### 2. 按职位分组，按平均工资排序
按 `job` 分组，显示职位、人数（别名 `emp_count`）、平均工资保留 2 位（别名 `avg_sal`），按平均工资从高到低排序。
先预测 5 个职位的先后顺序和各自平均工资。想一想：`ORDER BY` 里能不能直接写 `avg_sal` 这个别名？能不能写 `AVG(sal)`？

我的 SQL / 预测：

```sql
SELECT job, count(*) AS emp_count, ROUND(avg(sal),2) AS avg_sal  FROM emp GROUP BY job ORDER BY avg_sal DESC
```

### 3. where 先过滤，再分组
只统计月薪 `sal >= 4000` 的员工，按 `deptno` 分组，显示部门编号、人数（别名 `emp_count`）、平均工资保留 2 位（别名 `avg_sal`），按 `deptno` 升序。
先预测：返回几行？哪个部门会整个消失，为什么？10 号部门还剩几人、平均工资是多少（注意：过滤后 10 号部门只剩张三）？

我的 SQL / 预测：

```sql
SELECT deptno, count(*) AS emp_count,ROUND(avg(sal),2) AS avg_sal  FROM emp WHERE sal>=4000 GROUP BY DEPTNO ORDER BY DEPTNO
```

## 中级（3 道）

### 4. having 过滤分组
找出人数不少于 4 人的部门，显示部门编号、人数（别名 `emp_count`）、工资总和（别名 `total_sal`），按人数降序。
再预测一个坑写法：把条件写成 `WHERE COUNT(*) >= 4` 会发生什么？为什么？`where` 和 `having` 分别在什么阶段执行？

我的 SQL / 预测：

```sql
SELECT deptno, count(*) AS emp_count,sum(sal) AS total_sal FROM emp GROUP BY DEPTNO HAVING emp_count>=4 ORDER BY emp_count desc 
```

### 5. count(*) 与 count(comm) 在分组里的差别
按 `deptno` 分组，显示部门编号、部门总人数（别名 `emp_count`）、有提成记录的人数（`COUNT(comm)`，别名 `comm_count`）、提成总和（`SUM(comm)`，别名 `total_comm`），按 `deptno` 升序。
先预测每一行的 4 个值，特别注意：10 号部门李四 `comm = 0`、王五 `comm` 为 NULL，`comm_count` 和 `total_comm` 分别是多少？诸葛亮那组 `total_comm` 是 0 还是 NULL？
然后在上面基础上加 `HAVING`，只保留「有提成记录的人数不少于 2 人」的部门，预测剩下哪几个部门。

我的 SQL / 预测：

```sql
SELECT DEPTNO , count(*) AS emp_count, count(comm) as comm_count, sum(comm) as total_comm FROM emp GROUP BY DEPTNO

SELECT DEPTNO , count(*) AS emp_count, count(comm) as comm_count, sum(comm) as total_comm FROM emp GROUP BY DEPTNO HAVING count(comm)>=2
```

### 6. 多列分组
按 `deptno` 和 `job` 两列一起分组，只保留人数不少于 2 人的组合，显示部门编号、职位、人数（别名 `emp_count`）、平均工资保留 2 位（别名 `avg_sal`），按 `deptno` 升序。
先预测返回哪几行。想一想：`GROUP BY deptno, job` 和 `GROUP BY job, deptno` 分出来的组一样吗？结果顺序有什么不同？为什么诸葛亮（deptno 为 NULL、INTERN）那组不在结果里？

我的 SQL / 预测：

```sql
SELECT deptno, job, count(*) AS emp_count, ROUND(avg(sal),2) FROM emp GROUP BY deptno, job HAVING count(*)>=2 ORDER BY deptno asc

SELECT deptno, job, count(*) AS emp_count, ROUND(avg(sal),2) FROM emp GROUP BY job, deptno HAVING count(*)>=2 ORDER BY deptno asc
```

## 高级（3 道）

### 7. 分组后查裸列：每个部门工资最高的人是谁
有人想查「每个部门的最高工资，以及拿最高工资的人」，这样写。先预测在 MySQL 8 默认配置下运行会发生什么，再运行验证：

```sql
SELECT deptno, ename, MAX(sal) AS max_sal
FROM emp
GROUP BY deptno;
```

追问：（1）报错的话，报什么错、是哪个 sql_mode 在拦？结合 Day06 第 9 题，这个限制在分组场景下想防的是什么？（2）为什么 `SELECT deptno, COUNT(*) FROM emp GROUP BY deptno` 不报错，`ename` 就不行？判断标准是什么？（3）把分组列换成主键 `GROUP BY id`，再查 `ename` 会报错吗？为什么？这样查出来的结果有业务意义吗？（4）「每个部门工资最高的人」正确写法需要用到 Day08 连接或 Day10 子查询，今天先说思路：为什么光靠 group by + max 解决不了？并列最高时要注意什么？

我的 SQL / 回答：

```sql

```

### 8. where / having / 别名：执行顺序与写法优化
先预测下面三条 SQL 各自能不能运行、结果是什么，再运行验证：

```sql
-- A
SELECT deptno, AVG(sal) AS avg_sal
FROM emp
WHERE avg_sal > 5000
GROUP BY deptno;

-- B
SELECT deptno, AVG(sal) AS avg_sal
FROM emp
GROUP BY deptno
HAVING avg_sal > 5000;

-- C
SELECT deptno, COUNT(*) AS c
FROM emp
GROUP BY deptno
HAVING deptno IS NOT NULL AND c >= 3;
```

追问：（1）写出一条 SELECT 的逻辑执行顺序（from / where / group by / having / select / order by / limit），用它解释 A 为什么不行、B 为什么可以。（2）C 里 `deptno IS NOT NULL` 这个条件放在 having 里对不对？挪到 where 里结果一样吗？哪种写法更好，为什么（想想参与分组的行数）？（3）面试追问：having 里能写聚合函数、where 里不能，根本原因是什么？什么条件必须放 having、什么条件应该放 where？

我的 SQL / 回答：

```sql

```

### 9. 按表达式分组：工资档位统计 + NULL 组的去向
（a）按工资档位分组统计：`sal >= 8000` 为「高薪」，`4000 <= sal < 8000` 为「中薪」，`sal < 4000` 为「低薪」。显示档位（别名 `sal_level`）、人数（别名 `emp_count`）、平均工资保留 2 位（别名 `avg_sal`）、工资总和（别名 `total_sal`），按档位从高到低排（高薪在前）。提示：档位用 `IF` 嵌套（Day05 学过）或 `CASE WHEN` 写在 select 里，再对这个表达式分组；排序可以想想用 `MIN(sal)` 降序。先预测三档各几人、平均工资多少。
（b）再回答：`SELECT COUNT(DISTINCT deptno) FROM emp;` 得到几？而第 1 题按 deptno 分组得到几组？两个数为什么不一样？诸葛亮在两种统计里分别被怎么处理？业务上汇报「公司有几个部门」时，哪个口径是对的，还要注意什么？
（c）想一想：`GROUP BY deptno` 和 `SELECT DISTINCT deptno` 在「列出所有部门编号」这件事上结果一样吗？什么时候必须用 group by、什么时候 distinct 就够了？

我的 SQL / 回答：

```sql

```
