# Day05 数据处理函数：日期、空处理、if、cast

- 日期：2026-12-28
- 来源：《MySQL》第 18.3~18.7 节（日期函数、空处理函数、if 函数、cast 类型转换等）
- 规则：先独立做完 9 道题，再看 `answers/` 里的参考答案；每题把你写的 SQL 贴在本题下方，方便晚间核对。
- 本套场景：电商订单（与 Day03 学生选课、Day04 emp 轮换）。金额故意用字符串列 `amount_str` 存（模拟外部导入数据），还有几行脏数据，正好练 cast；`paid_at` / `shipped_at` 为 NULL 表示未支付 / 未发货，正好练空处理。

## 准备：初始化测试数据

```sql
CREATE DATABASE IF NOT EXISTS exercise DEFAULT CHARACTER SET utf8mb4;
USE exercise;

DROP TABLE IF EXISTS orders;
CREATE TABLE orders (
  id            INT PRIMARY KEY,
  customer_name VARCHAR(20) NOT NULL,
  amount_str    VARCHAR(20) NOT NULL,   -- 导入的金额，先以字符串存
  discount      DECIMAL(10,2),          -- 优惠金额，NULL 表示没有优惠记录
  created_at    DATETIME NOT NULL,      -- 下单时间
  paid_at       DATETIME,               -- 支付时间，NULL 表示未支付
  shipped_at    DATETIME                -- 发货时间，NULL 表示未发货
);

INSERT INTO orders VALUES
(1,  '张三', '1299.00', 100.00, '2026-12-20 10:15:00', '2026-12-20 10:20:00', '2026-12-21 09:00:00'),
(2,  '李四', '89.90',   NULL,   '2026-12-25 23:40:00', '2026-12-25 23:45:00', NULL),
(3,  '王五', '9.90',    0.00,   '2026-12-25 08:00:00', NULL,                  NULL),
(4,  '赵六', '1000',    NULL,   '2026-12-26 12:00:00', '2026-12-27 12:00:00', NULL),
(5,  '钱七', '0012.30', 2.30,   '2026-12-01 09:00:00', '2026-12-01 09:05:00', '2026-12-03 15:30:00'),
(6,  '孙八', '12abc',   NULL,   '2026-12-27 20:00:00', NULL,                  NULL),
(7,  '周九', 'abc',     0.00,   '2026-12-27 21:00:00', '2026-12-27 21:10:00', NULL),
(8,  '吴十', '256.50',  56.50,  '2026-12-28 07:30:00', '2026-12-28 07:35:00', NULL),
(9,  '郑一', '500.00',  NULL,   '2026-11-30 23:59:59', '2026-12-01 00:10:00', '2026-12-01 18:00:00'),
(10, '刘备', '',        NULL,   '2026-12-28 08:00:00', NULL,                  NULL);
```

说明：id=6、7、10 的 `amount_str` 是脏数据（`'12abc'`、`'abc'`、空字符串）；`discount` 为 NULL 和为 0.00 是两回事（id=3、7 是 0.00）。涉及「今天」的题统一用固定日期 `'2026-12-28'` 代替 `CURDATE()`，保证结果可复现。

## 初级（3 道）

### 1. 日期提取与格式化
只看 id 为 1、2、9 的订单，显示 id、customer_name，以及下单时间的：年（`YEAR`，别名 `y`）、月（`MONTH`，别名 `m`）、日（`DAY`，别名 `d`）、星期（`WEEKDAY`，别名 `wd`），和格式化后的下单时间（`DATE_FORMAT`，格式 `'%Y-%m-%d %H:%i'`，别名 `created_fmt`）。
先预测：`WEEKDAY` 返回的 0 代表星期几？id=1（2026-12-20）、id=2（2026-12-25）、id=9（2026-11-30）的 `wd` 分别是多少？`%i` 和 `%m` 分别是分钟还是月份，别写反。

我的 SQL / 预测：

```sql

```

### 2. date_add / date_sub / datediff
（a）查询已支付（`paid_at` 不为 NULL）的订单，显示 id、paid_at，以及「承诺最晚发货时间」= 支付时间加 3 天（别名 `ship_deadline`，用 `DATE_ADD` 写）。
（b）查询已发货的订单，显示 id、paid_at、shipped_at，以及从支付到发货隔了几天（别名 `ship_days`，用 `DATEDIFF` 写）。
先预测 id=9 的 `ship_days`：支付是 12-01 00:10、发货是 12-01 18:00，实际隔了约 18 小时，`DATEDIFF` 给 0 还是 1？为什么？再想想 id=1（12-20 支付、12-21 发货）给几。

我的 SQL / 预测：

```sql

```

### 3. ifnull 处理优惠金额
只看金额干净的订单（id 为 1、2、3、4、5、8、9），显示 id、customer_name、amount_str、discount，以及：
（a）优惠金额（NULL 按 0 算，别名 `discount0`，用 `IFNULL` 写）；
（b）实付金额 = 金额转成数字 − 优惠（NULL 按 0），别名 `pay_amount`。金额转换用 `CAST(amount_str AS DECIMAL(10,2))`。
先预测 id=2、id=4、id=9（discount 为 NULL）如果不用 `IFNULL`、直接 `CAST(amount_str AS DECIMAL(10,2)) - discount`，结果会是什么？为什么？

我的 SQL / 预测：

```sql

```

## 中级（3 道）

### 4. 嵌套 if 判断订单状态 + 超时未支付
显示所有订单的 id、customer_name，以及：
（a）状态标签（别名 `status_label`）：已发货 → `'已发货'`；已支付未发货 → `'已支付待发货'`；未支付 → `'未支付'`。用嵌套 `IF` 写（判断 `shipped_at` / `paid_at` 是否为 NULL）。
（b）下单距今天数（别名 `days_since_created`）：`DATEDIFF('2026-12-28', created_at)`。
（c）是否超时未支付（别名 `overdue_label`）：未支付且下单已满 2 天（`days_since_created >= 2` 的口径）→ `'超时未支付'`，否则 `'正常'`。用 `IF` 写。
先预测：哪几单是「已支付待发货」？哪几单会标「超时未支付」？注意 id=2、3 都是 12-25 下单，结论为什么不同？

我的 SQL / 预测：

```sql

```

### 5. cast：字符串金额排序的坑
（a）显示所有订单的 id、amount_str，以及转成数字后的金额（别名 `amount_num`，`CAST(amount_str AS DECIMAL(10,2))`）。
（b）分别按 `amount_str` 降序、按 `amount_num` 降序各查一次 id 顺序，对比两组顺序。
先预测：按字符串排，第一名是谁？`'9.90'`、`'89.90'`、`'1299.00'` 三者在字符串排序里谁大谁小，为什么？脏数据 `'12abc'`、`'abc'`、`''` 转成数字后分别是多少？

我的 SQL / 预测：

```sql

```

### 6. coalesce 多级兜底 + nullif
显示所有订单的 id、customer_name，以及：
（a）最近动态时间（别名 `last_activity_at`）：优先发货时间，没有就用支付时间，再没有就用下单时间。用 `COALESCE` 写。
（b）距最近动态天数（别名 `idle_days`）：`DATEDIFF('2026-12-28', 最近动态时间)`，把 (a) 的表达式再写一遍（别名不能直接拿来算，想想为什么；这也是 Day03 第 6 题的延伸）。
（c）优惠展示值（别名 `discount_show`）：discount 为 0.00 时显示 NULL（表示「无优惠」），其余原样显示。用 `NULLIF` 写。
想一想：`IFNULL` 能不能完成 (a)？`COALESCE` 和 `IFNULL` 的区别是什么？`NULLIF(discount, 0)` 在 discount 本身是 NULL 时返回什么？

我的 SQL / 回答：

```sql

```

## 高级（3 道）

### 7. 按日期查订单：DATE() 套列与 BETWEEN 的坑
需求：查 2026-12-25 当天下单的订单（应查出 id=2、3）。
下面三种写法，先预测各自查出哪几行、哪种有问题，再运行验证并逐个解释：

```sql
-- 写法 A
SELECT id FROM orders WHERE DATE(created_at) = '2026-12-25';
-- 写法 B
SELECT id FROM orders WHERE created_at BETWEEN '2026-12-25' AND '2026-12-25';
-- 写法 C
SELECT id FROM orders WHERE created_at >= '2026-12-25' AND created_at < '2026-12-26';
```

追问：（1）写法 A 结果对，但表大了为什么慢（和 Day04 第 9 题「函数套在列上」是同一个道理）？（2）写法 B 为什么漏数据？把右端改成 `'2026-12-25 23:59:59'` 算不算彻底解决（想想带毫秒的时间）？（3）以后写「某天 / 某月」的范围查询，统一用什么套路？

我的 SQL / 预测：

```sql

```

### 8. cast 脏数据与隐式转换排查
先预测下面这条查询的每个结果，再运行验证，并逐个解释（注意看有没有 warning，可用 `SHOW WARNINGS;`）：

```sql
SELECT CAST('12abc' AS DECIMAL(10,2)) AS a,
       CAST('abc'   AS DECIMAL(10,2)) AS b,
       CAST(''      AS SIGNED)        AS c,
       CAST('0012.30' AS DECIMAL(10,2)) AS d,
       CAST('2026-12-28 08:00:00' AS DATE) AS e,
       '12abc' + 0                    AS f,
       'abc' = 0                      AS g;
```

追问：（1）为什么导入金额不能「先存字符串、查的时候再 cast」就完事？脏数据会以什么方式悄悄污染统计（结合 id=6、7、10）？正确做法是什么（入库校验 / 用 DECIMAL 列 / 脏数据隔离）？（2）`'abc' = 0` 为真会带来什么排查风险？（3）`CAST(x AS CHAR)` 和 `CONVERT(x, CHAR)` 有什么关系，什么时候必须用 CONVERT（想想字符集）？

我的 SQL / 预测：

```sql

```

### 9. if / ifnull / coalesce 的边界与面试追问
先预测下面这条查询的每个结果，再运行验证，并逐个解释：

```sql
SELECT IF(NULL, 'yes', 'no')        AS a,
       IF(0, 'yes', 'no')           AS b,
       IF('abc', 'yes', 'no')       AS c,
       IFNULL(NULL, NULL)           AS d,
       COALESCE(NULL, NULL, '兜底') AS e,
       NULLIF(5, 5)                 AS f,
       NULLIF(5, NULL)              AS g;
```

追问：（1）`IF(条件, ...)` 里条件为 NULL 时走哪个分支，为什么不能理解成「未知就报错」？这对写 `IF(discount > 0, '有优惠', '无优惠')`（discount 可能为 NULL）有什么影响——结果对不对、语义上要不要先 `IFNULL`？（2）`IFNULL`、`COALESCE`、`NULLIF` 三者分别解决什么问题，面试时怎么一句话区分？（3）`NOW()`、`CURDATE()`、`SYSDATE()` 有什么区别？为什么本套题用固定日期代替 `CURDATE()`，真实业务里查「今天的订单」又该怎么写才不踩第 7 题的坑？

我的 SQL / 预测：

```sql

```
