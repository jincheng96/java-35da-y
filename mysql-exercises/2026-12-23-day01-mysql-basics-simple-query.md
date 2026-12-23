# Day01 数据库概述、MySQL 基本命令与简单查询

- 日期：2026-12-23
- 来源：《MySQL》第 1~14 节（什么是数据库 ~ 简单查询）
- 规则：先独立做完 9 道题，再看 `answers/` 里的参考答案；每题把你写的 SQL 贴在本题下方，方便晚间核对。

## 准备：初始化测试数据

```sql
CREATE DATABASE IF NOT EXISTS exercise DEFAULT CHARACTER SET utf8mb4;
USE exercise;

DROP TABLE IF EXISTS emp;
CREATE TABLE emp (
  empno  INT PRIMARY KEY,
  ename  VARCHAR(20) NOT NULL,
  job    VARCHAR(20),
  mgr    INT,
  hiredate DATE,
  sal    DECIMAL(10,2),
  comm   DECIMAL(10,2),
  deptno INT
);

INSERT INTO emp VALUES
(7369,'SMITH','CLERK',7902,'1980-12-17',800.00,NULL,20),
(7499,'ALLEN','SALESMAN',7698,'1981-02-20',1600.00,300.00,30),
(7521,'WARD','SALESMAN',7698,'1981-02-22',1250.00,500.00,30),
(7566,'JONES','MANAGER',7839,'1981-04-02',2975.00,NULL,20),
(7788,'SCOTT','ANALYST',7566,'1987-04-19',3000.00,NULL,20),
(7839,'KING','PRESIDENT',NULL,'1981-11-17',5000.00,NULL,10);
```

## 初级（3 道）

### 1. 基本命令四连
依次写出：查看所有数据库、切换到 `exercise` 库、查看当前库所有表、查看 `emp` 表结构。

我的 SQL：

```sql

```

### 2. 查指定字段
查询所有员工的姓名（ename）、岗位（job）、月薪（sal）。

我的 SQL：

```sql

```

### 3. 字段运算 + 别名
查询每个员工的姓名和年薪（月薪 × 12），年薪列的别名用中文 `年薪`。

我的 SQL：

```sql

```

## 中级（3 道）

### 4. NULL 参与运算
查询每个员工的姓名和「年收入」，年收入 = 月薪 × 12 + 奖金（comm）。
先预测：SMITH 的年收入会显示什么？为什么？再写 SQL 验证，并写出修正版（奖金为 NULL 时按 0 算）。

我的 SQL：

```sql

```

### 5. 别名带空格 + as 省略
查询员工姓名和月薪，要求姓名列标题显示为 `员工 姓名`（中间有空格），月薪列标题显示为 `monthly salary`。两种别名写法（写 as / 省略 as）各用一次。

我的 SQL：

```sql

```

### 6. 查看建表语句并解读
写出查看 `emp` 建表语句的命令，并回答：`sal` 用的是什么类型？为什么薪资不用 `FLOAT`/`DOUBLE`？表默认字符集是什么（从建表语句里找）？

我的 SQL / 回答：

```sql

```

## 高级（3 道）

### 7. 当前会话信息
一条 SQL 同时查出：当前数据库、MySQL 版本、当前登录用户。并说明 `SELECT` 后面不跟 `FROM` 时查的是什么。

我的 SQL：

```sql

```

### 8. information_schema 元数据查询
不用 `SHOW` 命令，用查询 `information_schema` 的方式：列出 `exercise` 库中所有表名；再列出 `emp` 表每个字段名和字段类型。

我的 SQL：

```sql

```

### 9. 字符集排查
写出查看当前会话字符集相关变量的命令，并回答：中文插入后变成 `????`，通常是哪几个环节的字符集不一致？`SET NAMES utf8mb4` 一条命令同时改了哪三个变量？

我的 SQL / 回答：

```sql

```
