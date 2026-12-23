# Day01 参考答案：数据库概述、MySQL 基本命令与简单查询

> 先做完题目再看。答案按「SQL + 讲解 + 预期结果 + 易错点」写。

## 初级

### 1. 基本命令四连

```sql
SHOW DATABASES;
USE exercise;
SHOW TABLES;
DESC emp;          -- 等价于 DESCRIBE emp; 或 SHOW COLUMNS FROM emp;
```

讲解：`SHOW`/`USE`/`DESC` 是 MySQL 客户端命令，不是标准 SQL，换到别的数据库不一定能用。`USE` 只切换当前会话的默认库，不影响其他连接。
易错点：`SHOW TABLE`（少 s）报错；没先 `USE` 就 `SHOW TABLES`，会报 `ERROR 1046: No database selected`。

### 2. 查指定字段

```sql
SELECT ename, job, sal FROM emp;
```

预期结果：6 行，列顺序为 ename、job、sal。`SELECT` 后面写什么字段、什么顺序，结果就按这个顺序显示。
易错点：字段之间用逗号分隔，最后一个字段后面不能加逗号；不要习惯性 `SELECT *`，正式代码里要明确列名（字段增删时 `*` 会让结果列数悄悄变化）。

### 3. 字段运算 + 别名

```sql
SELECT ename, sal * 12 AS 年薪 FROM emp;
-- 中文别名更稳妥的写法：sal * 12 AS `年薪`
```

预期结果：SMITH 9600.00、ALLEN 19200.00、WARD 15000.00、JONES 35700.00、SCOTT 36000.00、KING 60000.00。
讲解：查询时字段可以直接参与数学运算，运算在数据库端完成，返回的是计算结果，不改变表里的数据。
易错点：别名含中文/空格/特殊字符时要用反引号包起来最保险。

## 中级

### 4. NULL 参与运算

预测：SMITH 的年收入显示 `NULL`。

```sql
-- 原版：comm 为 NULL 的员工，年收入全是 NULL
SELECT ename, sal * 12 + comm AS 年收入 FROM emp;

-- 修正版：IFNULL 把 NULL 当 0
SELECT ename, sal * 12 + IFNULL(comm, 0) AS 年收入 FROM emp;
```

讲解：NULL 表示「未知」，任何值和 NULL 做算术运算结果都是 NULL（未知 + 数字还是未知）。这是 MySQL 里最高频的坑之一。`IFNULL(comm, 0)` 表示 comm 为 NULL 时取 0；标准 SQL 写法是 `COALESCE(comm, 0)`，两者都行，`COALESCE` 可移植性更好。
预期结果（修正版）：SMITH 9600、ALLEN 19500、WARD 15500、JONES 35700、SCOTT 36000、KING 60000。

### 5. 别名带空格 + as 省略

```sql
SELECT ename AS `员工 姓名`, sal `monthly salary` FROM emp;
```

讲解：`AS` 可以省略（`sal monthly_salary`），但别名里有空格时必须用反引号包住，否则 MySQL 会把空格后的词当成语法错误。实际项目里别名一般用英文下划线命名，中文/空格别名多见于报表导出。

### 6. 查看建表语句并解读

```sql
SHOW CREATE TABLE emp;
```

回答：
- `sal` 是 `DECIMAL(10,2)`：10 位有效数字，其中 2 位小数。
- 薪资不用 FLOAT/DOUBLE：浮点数是近似存储，`0.1 + 0.2 != 0.3` 这类误差在金额上不可接受；DECIMAL 是定点数，精确存储。
- 字符集看建表语句末尾的 `DEFAULT CHARSET=...`，本练习建库时指定了 `utf8mb4`，表继承库的字符集。
易错点：`SHOW CREATE TABLE` 返回的第二列是完整建表 SQL，排查字段类型、索引、字符集时比 `DESC` 信息更全。

## 高级

### 7. 当前会话信息

```sql
SELECT DATABASE(), VERSION(), USER();
```

讲解：`SELECT` 不跟 `FROM` 时，就是在计算表达式/调用函数，返回一行结果。`DATABASE()` 返回当前库（没选库时为 NULL），`USER()` 返回 `用户名@主机`，注意和 `CURRENT_USER()` 的区别：后者是实际生效的权限账号，前者是你登录时声称的账号。
应用场景：连上生产库先跑这一条，确认自己没连错库、没用错账号，再动手。

### 8. information_schema 元数据查询

```sql
-- exercise 库所有表
SELECT table_name
FROM information_schema.tables
WHERE table_schema = 'exercise';

-- emp 表字段名和类型
SELECT column_name, column_type
FROM information_schema.columns
WHERE table_schema = 'exercise' AND table_name = 'emp'
ORDER BY ordinal_position;
```

讲解：`information_schema` 是 MySQL 的元数据库，`SHOW` 命令本质上就是在查它。用查询方式的好处是能加条件、能 JOIN、能在程序里动态生成 SQL（比如代码生成器、数据字典导出都靠它）。
易错点：忘了加 `table_schema` 条件，会把所有库的表都查出来。

### 9. 字符集排查

```sql
SHOW VARIABLES LIKE 'character_set%';
```

回答：
- 中文变 `????`：通常是客户端字符集、连接字符集、表/字段字符集三者有一环不是 utf8mb4，数据在某一环被转码丢弃。注意：如果插入时已经存成了 `?`，数据本身已损坏，改字符集也救不回来，只能重新导入。
- `SET NAMES utf8mb4` 一条命令同时设置三个会话变量：`character_set_client`（客户端发来的编码）、`character_set_connection`（连接层转换编码）、`character_set_results`（结果返回编码）。
- 补充：MySQL 的 `utf8` 实际是阉割版（最多 3 字节，存不了 emoji 和部分生僻字），一律用 `utf8mb4`（4 字节完整版）。
