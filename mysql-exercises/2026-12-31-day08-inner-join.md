# Day08 连接查询：内连接

- 日期：2026-12-31
- 来源：《MySQL》第 22.1~22.4 节（连接查询、内连接：等值连接、非等值连接、自连接）
- 规则：先独立做完 9 道题，再看 `answers/` 里的参考答案；每题把你写的 SQL 贴在本题下方，方便晚间核对。
- 本套场景：员工 emp + 部门 dept + 工资等级 salgrade。故意埋了几个点：诸葛亮 `deptno` 为 NULL（还没分配部门）、曹操 `deptno = 50`（部门表里根本没有 50 号部门）、行政部（40）一个员工都没有、王总 `mgr_id` 为 NULL（没有直属领导）。今天只用内连接，外连接是明天 Day09 的内容——先把「内连接会把谁丢掉」练透。

## 准备：初始化测试数据

```sql
CREATE DATABASE IF NOT EXISTS exercise DEFAULT CHARACTER SET utf8mb4;
USE exercise;

DROP TABLE IF EXISTS emp;
DROP TABLE IF EXISTS dept;
DROP TABLE IF EXISTS salgrade;

CREATE TABLE dept (
  deptno INT PRIMARY KEY,       -- 部门编号
  dname  VARCHAR(20) NOT NULL,  -- 部门名称
  loc    VARCHAR(20) NOT NULL   -- 办公城市
);

INSERT INTO dept VALUES
(10, '研发部', '北京'),
(20, '市场部', '上海'),
(30, '财务部', '深圳'),
(40, '行政部', '广州');   -- 行政部暂时一个员工都没有

CREATE TABLE emp (
  id     INT PRIMARY KEY,
  ename  VARCHAR(20) NOT NULL,
  job    VARCHAR(20) NOT NULL,
  mgr_id INT,                   -- 直属领导的 id，NULL = 没有领导（王总）
  sal    INT NOT NULL,          -- 月薪
  deptno INT                    -- 部门编号，NULL = 还没分配部门
);

INSERT INTO emp VALUES
(1,  '王总',   'PRESIDENT',  NULL, 20000, 10),
(2,  '张三',   'MANAGER',    1,    9000,  10),
(3,  '李四',   'CLERK',      2,    3000,  10),
(4,  '王五',   'CLERK',      2,    3500,  10),
(5,  '赵六',   'MANAGER',    1,    8000,  20),
(6,  '钱七',   'SALESMAN',   5,    6000,  20),
(7,  '孙八',   'SALESMAN',   5,    6500,  20),
(8,  '吴十',   'MANAGER',    1,    9500,  30),
(9,  '郑一',   'CLERK',      8,    4000,  30),
(10, '刘备',   'SALESMAN',   8,    4500,  30),
(11, '关羽',   'SALESMAN',   5,    5000,  20),
(12, '张飞',   'CLERK',      2,    2800,  10),
(13, '诸葛亮', 'INTERN',     2,    2000,  NULL),  -- 还没分配部门
(14, '曹操',   'CONSULTANT', 1,    12000, 50);    -- 50 号部门不存在（脏数据）

CREATE TABLE salgrade (
  grade INT PRIMARY KEY,  -- 工资等级
  losal INT NOT NULL,     -- 该等级最低工资（含）
  hisal INT NOT NULL      -- 该等级最高工资（含）
);

INSERT INTO salgrade VALUES
(1, 1000,  2999),
(2, 3000,  4999),
(3, 5000,  6999),
(4, 7000,  9999),
(5, 10000, 30000);
```

## 初级（3 道）

### 1. 等值内连接：员工带上部门名
用 `INNER JOIN ... ON ...`（`INNER` 可以省略）查询每个员工的：员工姓名 `ename`、职位 `job`、月薪 `sal`、部门名称 `dname`、办公城市 `loc`，按 `deptno` 升序、同一部门内按月薪降序。
先预测：返回几行？14 名员工里谁不会出现，为什么？4 个部门里哪个部门不会出现，为什么？

我的 SQL / 预测：

```sql
SELECT ename,sal, dname, loc FROM emp e JOIN dept d ON e.deptno = d.deptno ORDER BY e.deptno, e.sal desc

```

### 2. SQL92 写法、列名歧义与笛卡尔积
（a）把第 1 题改写成老式 SQL92 写法（`FROM emp, dept WHERE ...`），结果应该和第 1 题完全一样。两种写法你更愿意在项目里用哪种，为什么？
（b）先预测下面这条 SQL 会不会报错、报什么错，再运行验证，并改对它：

```sql
SELECT ename, deptno, dname
FROM emp e
JOIN dept d ON e.deptno = d.deptno;
```

（c）如果连接时忘了写 `ON` 条件（`FROM emp JOIN dept`，或 SQL92 里忘了 where 里的连接条件），返回多少行？这种结果叫什么？为什么在真实大表上它很危险？

我的 SQL / 预测：

```sql
SELECT ename, d.deptno, dname
FROM emp e
JOIN dept d ON e.deptno = d.deptno;
```

### 3. 连接后再过滤：市场部员工名单
查询市场部（`dname = '市场部'`）所有员工的姓名、职位、月薪，按月薪降序。
先预测返回几行、分别是谁。再想一想：过滤条件 `d.dname = '市场部'` 写在 `WHERE` 里，和写进 `ON` 里（`ON e.deptno = d.deptno AND d.dname = '市场部'`），内连接下结果一样吗？

我的 SQL / 预测：

```sql


```

## 中级（3 道）

### 4. 连接 + 分组：各部门人数与平均工资
按部门分组，显示部门名称 `dname`、人数（别名 `emp_count`）、工资总和（别名 `total_sal`）、平均工资保留 2 位（别名 `avg_sal`），按平均工资降序。
先预测：返回几行？行政部会不会出现？每个部门的人数和平均工资分别是多少（注意研发部有王总 20000）？
然后在上面基础上加 `HAVING`，只保留人数不少于 4 人的部门，预测剩下哪几个部门。

我的 SQL / 预测：

```sql

```

### 5. 自连接：员工和他的直属领导
`emp` 表自己连接自己，查询每名员工的姓名（别名 `emp_name`）和他直属领导的姓名（别名 `mgr_name`），按员工 `id` 升序。提示：同一张表出现两次，必须起两个别名，比如员工是 `e`、领导是 `m`，连接条件是 `e.mgr_id = m.id`。
先预测：返回几行？谁不会出现，为什么？
然后改一版：统计每个领导名下有多少名直属下属，显示领导姓名（别名 `mgr_name`）、下属人数（别名 `sub_count`），按人数降序、人数相同按领导 `id` 升序。先预测返回几行、每行是多少。

我的 SQL / 预测：

```sql

```

### 6. 非等值连接：工资等级
连接 `emp` 和 `salgrade`，查询每名员工的姓名、月薪、工资等级 `grade`，按等级升序、同一等级内按月薪升序。提示：连接条件不是等号，而是 `e.sal BETWEEN s.losal AND s.hisal`。
先预测：返回几行？李四（3000）和关羽（5000）正好卡在等级边界上，分别是几级？诸葛亮和曹操这次会出现吗（和第 1 题对比）？
再统计每个等级有多少人，显示等级、人数（别名 `emp_count`），按等级升序，先预测 5 个数。

我的 SQL / 预测：

```sql

```

## 高级（3 道）

### 7. 连接放大（join fan-out）：部门表出现重复行会怎样
假设 `dept` 表没有主键约束，某天误插入了一行重复的研发部 `(10, '研发部', '北京')`。先不要真的改表，预测下面三个结果会变成多少，再说明原因：
（a）第 1 题的返回行数（原来 12 行）；
（b）第 4 题里研发部的 `emp_count`、`total_sal`、`avg_sal`（原来 5 人、38300、7660.00）；
（c）有人提议「统计时加 `DISTINCT` 就能修好」，比如 `COUNT(DISTINCT e.id)`、`SUM(DISTINCT e.sal)`。这两个分别能修好吗？`SUM(DISTINCT e.sal)` 在什么情况下会算错（想想两个员工月薪相同）？
追问：面试问「join 之后数据量翻倍/统计翻倍，怎么排查」，说出你的排查顺序：先确认两表是什么关系（1 对 1 / 1 对多 / 多对多）、连接键在被连接表里是否唯一、连接前先数行数、连接后对比行数；以及修复手段（连接前先聚合/去重、给连接键加唯一约束、改用子查询或 exists——子查询是 Day10，今天先说思路）。

我的 SQL / 回答：

```sql

```

### 8. ON 与 WHERE、USING 与 NATURAL JOIN：写法背后的语义
先预测下面三条 SQL 的结果是否相同，再运行验证：

```sql
-- A
SELECT e.ename, d.dname
FROM emp e JOIN dept d ON e.deptno = d.deptno
WHERE e.sal >= 8000;

-- B
SELECT e.ename, d.dname
FROM emp e JOIN dept d ON e.deptno = d.deptno AND e.sal >= 8000;

-- C
SELECT e.ename, d.dname
FROM emp e, dept d
WHERE e.deptno = d.deptno AND e.sal >= 8000;
```

追问：（1）内连接下 A、B、C 为什么等价？`ON` 和 `WHERE` 的分工本来是什么？（明天学外连接时，这个等价关系会失效，先想想为什么。）
（2）`JOIN ... USING (deptno)` 和 `NATURAL JOIN` 分别是什么意思？为什么项目里一般不推荐 `NATURAL JOIN`（想想两表以后新增同名列会发生什么）？`USING` 之后 `SELECT deptno` 还会歧义吗？
（3）为什么说「连接条件写在 ON 里、过滤条件写在 WHERE 里」是好习惯，即使内连接下结果一样？

我的 SQL / 回答：

```sql

```

### 9. 后端实战：员工列表接口的总数对不上
你要写一个员工列表接口：列表 SQL 用内连接查员工 + 部门名（第 1 题那种），分页的 `total` 用 `SELECT COUNT(*) FROM emp;` 单独查。
（a）用今天的数据算：列表实际能查出多少条？`total` 是多少？前端按这个 `total` 分页会看到什么现象？
（b）这个 bug 的根源是什么？给出两种修法：一种是让 count 和列表口径一致；另一种是先确认业务需求——「还没分配部门的员工，列表里到底该不该显示？」如果该显示，今天的内连接本身就选错了，明天 Day09 的哪种连接才是对的？
（c）另一种写法是不用 join：先查员工列表，再在 Java 里循环、按 `deptno` 逐个查部门名。14 名员工要发多少条 SQL？这种问题叫什么？除了 join，还有什么批量查法（提示：把 deptno 收集起来用 `IN` 一次查回，再在内存里组装）？join 一次查回和分两次查，各自适合什么场景（想想 MyBatis 的 `resultMap` 关联映射、字段很多时 join 的重复数据）？

我的 SQL / 回答：

```sql

```
