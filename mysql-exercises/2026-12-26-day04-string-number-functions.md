# Day04 数据处理函数：字符串、数字

- 日期：2026-12-26
- 来源：《MySQL》第 18.1~18.2 节（字符串函数、数字函数）
- 规则：先独立做完 9 道题，再看 `answers/` 里的参考答案；每题把你写的 SQL 贴在本题下方，方便晚间核对。
- 本套场景：emp 员工表，但数据故意有点「脏」——姓名带首尾空格、大小写不统一、邮箱大小写混杂、电话带分隔符，正好练函数清洗。

## 准备：初始化测试数据

```sql
CREATE DATABASE IF NOT EXISTS exercise DEFAULT CHARACTER SET utf8mb4;
USE exercise;

DROP TABLE IF EXISTS emp;
CREATE TABLE emp (
  id     INT PRIMARY KEY,
  ename  VARCHAR(20) NOT NULL,
  job    VARCHAR(20) NOT NULL,
  email  VARCHAR(50),
  phone  VARCHAR(20) NOT NULL,
  sal    DECIMAL(10,2) NOT NULL,
  comm   DECIMAL(10,2),
  deptno INT NOT NULL
);

INSERT INTO emp VALUES
(1,  '  smith  ','clerk',     'Smith@Example.COM',      '138-0000-1111',  800.50, NULL,   20),
(2,  'ALLEN',    'salesman',  'allen@test.cn',          '139 0000 2222', 1600.49, 300.00, 30),
(3,  'ward',     'SALESMAN',  'ward@test.cn',           '137-0000-3333', 1250.50, 500.25, 30),
(4,  'Jones',    'manager',   'jones@example.com',      '13600004444',   2975.00, NULL,   20),
(5,  '张三丰',    '开发工程师', 'zhangsanfeng@example.com','135-0000-5555',12345.67,1000.00, 10),
(6,  '李四',      '前端开发',   NULL,                     '134-0000-6666', 9876.54, NULL,   10),
(7,  '  MILLER', 'clerk',     'miller@test.cn',         '13300007777',   1300.00, NULL,   10),
(8,  'blake',    'manager',   'blake@example.com',      '132-0000-8888', 2850.75, NULL,   30),
(9,  'CLARK',    'MANAGER',   'clark@example.com',      '13100009999',   2450.25, NULL,   10),
(10, 'king',     'president', 'king@example.com',       '130-0000-0000', 5000.00, NULL,   10),
(11, 'Turner',   'salesman',  'turner@test.cn',         '199-0000-1111', 1500.00, 0.00,   30),
(12, 'aDaMs',    'clerk',     'adams@example.com',      '19800002222',   1100.50, NULL,   20);
```

说明：`email`、`comm` 为 NULL 表示没有邮箱 / 没有佣金（注意 id=11 的 comm 是 0.00，不是 NULL）；`ename` 里 id=1、7 带首尾空格，是故意埋的脏数据。

## 初级（3 道）

### 1. 大小写转换 + 长度
显示所有员工的 id、清洗后姓名（去掉首尾空格并转大写，别名 `clean_name`）、小写职位（别名 `job_lower`），以及清洗后姓名的 `LENGTH`（别名 `len_bytes`）和 `CHAR_LENGTH`（别名 `len_chars`）。
先预测：张三丰、李四这两行，`len_bytes` 和 `len_chars` 分别是多少？为什么不一样？英文名为什么两个值相同？

我的 SQL / 预测：

```sql

```

### 2. substr / left / right 截取
显示 id、清洗后姓名（去空格，别名 `clean_name`）、姓名前 3 个字符（别名 `name_head`）、姓名最后 2 个字符（别名 `name_tail`）。
要求：前 3 个字符用 `SUBSTR` 写，最后 2 个字符用 `RIGHT` 写；想一想 `SUBSTR(str, 1, 3)` 和 `LEFT(str, 3)` 是什么关系，`SUBSTR` 的下标是从 0 还是 1 开始？

我的 SQL / 回答：

```sql

```

### 3. round / truncate / ceil / floor
只看 id 为 1、2、3、5 的员工，显示 id、sal，以及：`ROUND(sal)`、`ROUND(sal, 1)`、`TRUNCATE(sal, 1)`、`CEIL(sal)`、`FLOOR(sal)`，分别起别名。
先预测 id=1（800.50）和 id=2（1600.49）这 5 个值，再运行验证；特别注意 `ROUND(sal, 1)` 和 `TRUNCATE(sal, 1)` 在 id=2 时差在哪。

我的 SQL / 预测：

```sql

```

## 中级（3 道）

### 4. concat 与 concat_ws 的 NULL 坑
只看 id 为 1、5、6 的员工，显示 id，以及两列：
（a）`label1`：清洗后姓名 + `-` + 小写邮箱，用 `CONCAT` 拼；
（b）`label2`：清洗后姓名、小写邮箱、职位三段用 `-` 连接，用 `CONCAT_WS` 拼。
先预测：id=6（邮箱为 NULL）的 label1、label2 分别是什么？为什么一个全变 NULL、一个只是少一段？

我的 SQL / 预测：

```sql

```

### 5. 清洗电话 + 补零工号
显示所有员工的：工号（id 左补零到 4 位，如 `0001`，别名 `emp_no`）、清洗后姓名、清洗后电话（去掉所有 `-` 和空格，别名 `clean_phone`）、清洗后电话的长度（别名 `phone_len`）。
提示：补零用 `LPAD`；去分隔符要套两层 `REPLACE`。想一想：如果电话里还可能有括号、斜杠，这种「一层层 REPLACE」的写法会有什么问题？

我的 SQL / 回答：

```sql

```

### 6. 佣金率 + mod / sign
只看 30 号部门（deptno = 30）的员工，显示 id、清洗后姓名、sal、comm，以及：
（a）佣金率百分比：comm 占 sal 的百分比，保留 2 位小数（别名 `comm_rate`，如结果 12.34 表示 12.34%）；
（b）`MOD(id, 2)`（别名 `id_mod`）和 `SIGN(comm)`（别名 `comm_sign`）。
先预测：id=8（comm 为 NULL）和 id=11（comm 为 0）的 comm_rate、comm_sign 分别是什么？`SIGN` 返回的 -1 / 0 / 1 / NULL 各代表什么？

我的 SQL / 预测：

```sql

```

## 高级（3 道）

### 7. length 与 char_length、substr 按字符还是字节
先预测下面这条查询的 6 个结果，再运行验证，并逐个解释：

```sql
SELECT LENGTH('张三丰')          AS a,
       CHAR_LENGTH('张三丰')     AS b,
       LENGTH('a张b')            AS c,
       CHAR_LENGTH('a张b')       AS d,
       SUBSTR('前端开发工程师', 3, 2) AS e,
       SUBSTR('😀abc', 2, 2)     AS f;
```

追问：`VARCHAR(20)` 里的 20 是字符数还是字节数？如果一个字段要存 emoji，字符集该选 utf8 还是 utf8mb4，为什么？

我的 SQL / 预测：

```sql

```

### 8. round 的「.5」与 format 陷阱
先预测下面这条查询的每个结果，再运行验证，并解释原因：

```sql
SELECT ROUND(2.5)        AS a,
       ROUND(-2.5)       AS b,
       ROUND(123.455, 2) AS c,
       TRUNCATE(-1.99, 0) AS d,
       CEIL(-1.1)        AS e,
       FLOOR(-1.1)       AS f,
       FORMAT(12345.67, 2) AS g;
```

追问：（1）金额为什么要用 `DECIMAL` 存、不要用 `FLOAT/DOUBLE`？和 c 的结果有什么关系？
（2）`FORMAT` 返回的是数字还是字符串？如果拿 `FORMAT(sal, 2)` 的结果去排序，会出什么问题？

我的 SQL / 预测：

```sql

```

### 9. 脏数据排查 + 函数套在列上为什么慢
（a）写一条查询，找出「姓名带首尾空格」或「邮箱含大写字母」的脏数据行，显示 id、ename、email。
提示两个坑：直接 `ename <> TRIM(ename)` 可能查不全（尾部空格在比较时会被忽略，想想改用什么判断）；直接 `email <> LOWER(email)` 在默认不区分大小写的排序规则下也查不出来（想想怎么强制按大小写敏感比较）。
（b）有人查员工这样写：`WHERE LOWER(TRIM(ename)) = 'smith'`。结果对，但表大了会慢。为什么？正确方向是什么（入库时规范化 / 额外存一列规范化值等，说明思路即可，索引细节是 Day18 的内容）？

我的 SQL / 回答：

```sql

```
