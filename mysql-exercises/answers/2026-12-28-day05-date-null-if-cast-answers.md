# Day05 参考答案：日期函数、空处理、if、cast

> 先做完题目再看这里。每题包含完整 SQL、讲解、预期结果和易错点。
> 本套固定「今天」为 2026-12-28（周一），涉及天数的预期结果都按这个日期算。

## 初级

### 1. 日期提取与格式化

```sql
SELECT id,
       customer_name,
       YEAR(created_at)  AS y,
       MONTH(created_at) AS m,
       DAY(created_at)   AS d,
       WEEKDAY(created_at) AS wd,
       DATE_FORMAT(created_at, '%Y-%m-%d %H:%i') AS created_fmt
FROM orders
WHERE id IN (1, 2, 9);
```

预期结果：

| id | customer_name | y | m | d | wd | created_fmt |
|---|---|---|---|---|---|---|
| 1 | 张三 | 2026 | 12 | 20 | 6 | 2026-12-20 10:15 |
| 2 | 李四 | 2026 | 12 | 25 | 4 | 2026-12-25 23:40 |
| 9 | 郑一 | 2026 | 11 | 30 | 0 | 2026-11-30 23:59 |

讲解：

- `YEAR / MONTH / DAY` 分别取年、月、日，都是数字。`DAY()` 和 `DAYOFMONTH()` 等价。
- `WEEKDAY()` 返回 0~6，**0 是周一，6 是周日**。所以 id=9（2026-11-30，周一）是 0，id=2（12-25，周五）是 4，id=1（12-20，周日）是 6。
- 另一个函数 `DAYOFWEEK()` 是 1=周日、7=周六，和 `WEEKDAY` 口径完全不同，混用是经典坑，用之前先确认要哪种。
- `DATE_FORMAT` 的格式符：`%Y` 四位年、`%m` 两位月、`%d` 两位日、`%H` 24 小时制小时、`%i` 分钟、`%s` 秒。最容易写反的是 **`%m` 是月份、`%i` 是分钟**（不是 `%M`，`%M` 是英文月份名）。`%y` 是两位年，别和 `%Y` 混。
- `DATE_FORMAT` 返回的是字符串，只适合展示；拿它做排序/比较要小心（字符串排序规则和日期未必一致），过滤条件里更不要套它（见第 7 题）。

易错点：把 `WEEKDAY` 的 0 当周日；`DATE_FORMAT` 里把分钟写成 `%m`，结果分钟位置显示月份，还不报错，极难发现。

### 2. date_add / date_sub / datediff

（a）

```sql
SELECT id,
       paid_at,
       DATE_ADD(paid_at, INTERVAL 3 DAY) AS ship_deadline
FROM orders
WHERE paid_at IS NOT NULL;
```

预期结果：

| id | paid_at | ship_deadline |
|---|---|---|
| 1 | 2026-12-20 10:20:00 | 2026-12-23 10:20:00 |
| 2 | 2026-12-25 23:45:00 | 2026-12-28 23:45:00 |
| 4 | 2026-12-27 12:00:00 | 2026-12-30 12:00:00 |
| 5 | 2026-12-01 09:05:00 | 2026-12-04 09:05:00 |
| 7 | 2026-12-27 21:10:00 | 2026-12-30 21:10:00 |
| 8 | 2026-12-28 07:35:00 | 2026-12-31 07:35:00 |
| 9 | 2026-12-01 00:10:00 | 2026-12-04 00:10:00 |

（b）

```sql
SELECT id,
       paid_at,
       shipped_at,
       DATEDIFF(shipped_at, paid_at) AS ship_days
FROM orders
WHERE shipped_at IS NOT NULL;
```

预期结果：

| id | paid_at | shipped_at | ship_days |
|---|---|---|---|
| 1 | 2026-12-20 10:20:00 | 2026-12-21 09:00:00 | 1 |
| 5 | 2026-12-01 09:05:00 | 2026-12-03 15:30:00 | 2 |
| 9 | 2026-12-01 00:10:00 | 2026-12-01 18:00:00 | 0 |

讲解：

- `DATE_ADD(日期, INTERVAL n 单位)`，单位可以是 `DAY / MONTH / YEAR / HOUR / MINUTE / SECOND` 等，`INTERVAL` 关键字不能省。`DATE_SUB` 是减法；`DATE_ADD(x, INTERVAL -3 DAY)` 也能减，但可读性差。还有简写 `paid_at + INTERVAL 3 DAY`，效果相同。
- 加月要小心月末：`DATE_ADD('2026-01-31', INTERVAL 1 MONTH)` 得到 2026-02-28（自动收敛到月末），不是 03-03。
- `DATEDIFF(a, b)` = a 的日期部分 − b 的日期部分，**只看日期、完全忽略时分秒**。id=9 同一天内隔 18 小时，结果 0；id=1 实际隔约 22 小时 40 分，但跨了日期，结果 1。所以 `DATEDIFF` 回答的是「隔了几个日历日」，不是「隔了多少个 24 小时」。
- 要算精确时长用 `TIMESTAMPDIFF(HOUR, paid_at, shipped_at)`（单位在前），它按实际时长截断：id=9 是 17 小时（17 小时 50 分截断为 17），id=1 是 22 小时。
- `DATEDIFF` 任一参数为 NULL，结果为 NULL——所以 (b) 先过滤 `shipped_at IS NOT NULL`，否则未发货行会显示 NULL（这本身也可能是你想要的，取决于需求）。

易错点：`INTERVAL 3 DAYS`（复数）报错，单位必须单数；把 `DATEDIFF` 当精确时长用，做「48 小时内发货率」这类统计时会系统性偏差。

### 3. ifnull 处理优惠金额

```sql
SELECT id,
       customer_name,
       amount_str,
       discount,
       IFNULL(discount, 0) AS discount0,
       CAST(amount_str AS DECIMAL(10,2)) - IFNULL(discount, 0) AS pay_amount
FROM orders
WHERE id IN (1, 2, 3, 4, 5, 8, 9);
```

预期结果：

| id | customer_name | amount_str | discount | discount0 | pay_amount |
|---|---|---|---|---|---|
| 1 | 张三 | 1299.00 | 100.00 | 100.00 | 1199.00 |
| 2 | 李四 | 89.90 | NULL | 0.00 | 89.90 |
| 3 | 王五 | 9.90 | 0.00 | 0.00 | 9.90 |
| 4 | 赵六 | 1000 | NULL | 0.00 | 1000.00 |
| 5 | 钱七 | 0012.30 | 2.30 | 2.30 | 10.00 |
| 8 | 吴十 | 256.50 | 56.50 | 56.50 | 200.00 |
| 9 | 郑一 | 500.00 | NULL | 0.00 | 500.00 |

讲解：

- **NULL 参与任何算术运算，结果都是 NULL**：`89.90 - NULL = NULL`，不是 89.90。这就是不用 `IFNULL` 时 id=2、4、9 的 `pay_amount` 全变 NULL 的原因——不报错、悄悄变空，做金额统计时最危险。
- `IFNULL(a, b)`：a 不为 NULL 返回 a，否则返回 b。注意它只判断 NULL，discount=0.00 时原样返回 0.00（id=3），不会被当成「没有」。
- `CAST('1000' AS DECIMAL(10,2))` 得到 1000.00，`CAST('0012.30' ...)` 得到 12.30，前导零自然消失。
- 兜底值要写对类型：这里写 `IFNULL(discount, 0)` 没问题，结果按 DECIMAL 显示；如果兜底写成字符串 `'无优惠'`，整列就会变成字符串，后续再做运算又要转换——展示列和计算列要分开。

易错点：以为 NULL 会被当 0 参与运算；或者反过来，以为 0 会被 `IFNULL` 替换掉。这两个误解在 Day04 佣金题里已经出现过，今天再巩固一次：**NULL ≠ 0，IFNULL 只认 NULL**。

## 中级

### 4. 嵌套 if 判断订单状态 + 超时未支付

```sql
SELECT id,
       customer_name,
       IF(shipped_at IS NOT NULL, '已发货',
          IF(paid_at IS NOT NULL, '已支付待发货', '未支付')) AS status_label,
       DATEDIFF('2026-12-28', created_at) AS days_since_created,
       IF(paid_at IS NULL AND DATEDIFF('2026-12-28', created_at) >= 2,
          '超时未支付', '正常') AS overdue_label
FROM orders;
```

预期结果：

| id | customer_name | status_label | days_since_created | overdue_label |
|---|---|---|---|---|
| 1 | 张三 | 已发货 | 8 | 正常 |
| 2 | 李四 | 已支付待发货 | 3 | 正常 |
| 3 | 王五 | 未支付 | 3 | 超时未支付 |
| 4 | 赵六 | 已支付待发货 | 2 | 正常 |
| 5 | 钱七 | 已发货 | 27 | 正常 |
| 6 | 孙八 | 未支付 | 1 | 正常 |
| 7 | 周九 | 已支付待发货 | 1 | 正常 |
| 8 | 吴十 | 已支付待发货 | 0 | 正常 |
| 9 | 郑一 | 已发货 | 28 | 正常 |
| 10 | 刘备 | 未支付 | 0 | 正常 |

讲解：

- `IF(条件, 值1, 值2)`：条件为真返回 值1，否则 值2。嵌套时先判最「靠后」的状态（已发货），再判已支付，最后兜底未支付，顺序不能反——已发货的订单 `paid_at` 也不为 NULL，先判 paid 会把已发货误标成待发货。
- 判断 NULL 必须用 `IS NULL / IS NOT NULL`，不能写 `paid_at = NULL`（结果永远不是真，见 Day02）。`IF(paid_at, ...)` 也不行：DATETIME 转布尔不是你想要的语义。
- id=2 和 id=3 都是 12-25 下单、`days_since_created` 都是 3，但 id=2 已支付所以「正常」，id=3 未支付所以「超时未支付」——超时判断必须同时看支付状态，只看天数会误伤已支付订单。
- (c) 里 `DATEDIFF(...)` 又写了一遍，因为同一层 SELECT 里不能引用刚起的别名 `days_since_created` 来计算（别名只能在 ORDER BY 里用，Day03 第 6 题讲过）。表达式重复是正常写法；太长时可以用子查询包一层再算（子查询是 Day10 的内容）。
- 状态标签这类多分支判断，分支再多（比如 5 种状态）就该用 `CASE WHEN ... THEN ... END`，可读性远好于多层嵌套 IF；`IF` 是 MySQL 特有函数，`CASE` 是标准 SQL，换数据库也能用。

易错点：嵌套顺序反了；`IF(paid_at = NULL, ...)` 永远走 else 分支；超时只判天数不判支付状态。

### 5. cast：字符串金额排序的坑

（a）

```sql
SELECT id,
       amount_str,
       CAST(amount_str AS DECIMAL(10,2)) AS amount_num
FROM orders;
```

（b）

```sql
SELECT id, amount_str FROM orders ORDER BY amount_str DESC;
SELECT id, amount_str, CAST(amount_str AS DECIMAL(10,2)) AS amount_num
FROM orders ORDER BY amount_num DESC;
```

预期结果：(a) 的 amount_num 依次为 id1=1299.00、id2=89.90、id3=9.90、id4=1000.00、id5=12.30、id6=12.00、id7=0.00、id8=256.50、id9=500.00、id10=0.00。

(b) 按字符串降序的 id 顺序：**7, 3, 2, 9, 8, 1, 6, 4, 5, 10**（`'abc'` 第一，然后 `'9.90'`、`'89.90'`、`'500.00'`、`'256.50'`、`'1299.00'`、`'12abc'`、`'1000'`、`'0012.30'`、空字符串最后）。
按数字降序的 id 顺序：**1, 4, 9, 8, 2, 5, 6, 3, 7, 10**（最后两行都是 0.00，并列顺序不保证）。

讲解：

- 字符串排序是**逐字符比较**：先比第一个字符，`'a' > '9' > '8' > '5' > '2' > '1' > '0' > ''`。所以 `'9.90'` 比 `'1299.00'` 「大」，`'abc'` 排第一。这就是金额、版本号、学号等用字符串存时排序全乱的原因。
- `CAST` 转换规则：从字符串开头解析合法数字部分，遇到非法字符就停——`'12abc'` → 12.00，`'abc'` 开头就非法 → 0.00，`''` → 0.00，`'0012.30'` → 12.30。转换失败**不报错**，最多给 warning（`SHOW WARNINGS` 能看到），这是脏数据悄悄变 0 的源头（第 8 题展开）。
- `CAST(x AS DECIMAL(10,2))` 的 (10,2) 是总位数 10、小数位 2；金额转换务必带小数位，写 `CAST(amount_str AS DECIMAL)` 默认小数位 0，89.90 会变 90（四舍五入），金额就错了。
- 排序时 `ORDER BY amount_num` 用的是 SELECT 里的别名（允许）；也可以直接 `ORDER BY CAST(amount_str AS DECIMAL(10,2)) DESC`，效果一样。

易错点：`CAST(... AS DECIMAL)` 忘写 (10,2) 把小数四舍五入掉；以为 cast 失败会报错拦截脏数据——它不会，只会给 0 和 warning。

### 6. coalesce 多级兜底 + nullif

```sql
SELECT id,
       customer_name,
       COALESCE(shipped_at, paid_at, created_at) AS last_activity_at,
       DATEDIFF('2026-12-28', COALESCE(shipped_at, paid_at, created_at)) AS idle_days,
       NULLIF(discount, 0) AS discount_show
FROM orders;
```

预期结果：

| id | customer_name | last_activity_at | idle_days | discount_show |
|---|---|---|---|---|
| 1 | 张三 | 2026-12-21 09:00:00 | 7 | 100.00 |
| 2 | 李四 | 2026-12-25 23:45:00 | 3 | NULL |
| 3 | 王五 | 2026-12-25 08:00:00 | 3 | NULL |
| 4 | 赵六 | 2026-12-27 12:00:00 | 1 | NULL |
| 5 | 钱七 | 2026-12-03 15:30:00 | 25 | 2.30 |
| 6 | 孙八 | 2026-12-27 20:00:00 | 1 | NULL |
| 7 | 周九 | 2026-12-27 21:10:00 | 1 | NULL |
| 8 | 吴十 | 2026-12-28 07:35:00 | 0 | 56.50 |
| 9 | 郑一 | 2026-12-01 18:00:00 | 27 | NULL |
| 10 | 刘备 | 2026-12-28 08:00:00 | 0 | NULL |

讲解：

- `COALESCE(a, b, c, ...)` 返回参数中**第一个不为 NULL** 的值，参数个数不限；全为 NULL 才返回 NULL。(a) 的三级兜底正是它的典型用法。
- `IFNULL` 只能接两个参数，要做三级兜底得嵌套 `IFNULL(shipped_at, IFNULL(paid_at, created_at))`，能写但不如 `COALESCE` 直观。区别一句话：**IFNULL 是 MySQL 特有的两参数版，COALESCE 是标准 SQL 的多参数版**；另外 `COALESCE` 的返回类型由参数推导，`IFNULL` 在某些情况下类型推导更「激进」（比如兜底值是字符串时会把整列变字符串），日常优先用 `COALESCE`。
- `NULLIF(a, b)`：a = b 时返回 NULL，否则返回 a。所以 `NULLIF(discount, 0)` 把 0.00 变 NULL（id=3、7），100.00、2.30、56.50 原样返回；discount 本身是 NULL 时，`NULL = 0` 不是真（是 NULL），于是返回 a 本身，也就是 NULL——结果仍然是 NULL，符合预期。
- (b) 把 `COALESCE(...)` 表达式完整重复了一遍，原因同第 4 题：同层 SELECT 不能用别名做计算。`idle_days` 回答「这单多久没动静了」，id=5、9 这种已发货很久的是 25、27 天，属于正常沉底；真正要盯的是未支付/待发货且 idle_days 大的（结合第 4 题的状态标签一起看）。

易错点：把 `NULLIF` 和 `IFNULL` 记反——名字像、作用正好相反：`IFNULL` 是「NULL 变某值」，`NULLIF` 是「某值变 NULL」；用 `COALESCE` 时参数顺序写反，兜底优先级就错了。

## 高级

### 7. 按日期查订单：DATE() 套列与 BETWEEN 的坑

预期结果：写法 A 查出 id=2、3；写法 B 查出 **0 行**；写法 C 查出 id=2、3。

讲解：

- 写法 B 漏数据的原因：`'2026-12-25'` 作为 DATETIME 是 `2026-12-25 00:00:00`，所以 B 等价于 `created_at BETWEEN '2026-12-25 00:00:00' AND '2026-12-25 00:00:00'`，只查零点整那一瞬间，id=2（23:40）、id=3（08:00）全漏。`BETWEEN` 本身是闭区间没错，错在右端点没覆盖全天。
- 把右端改成 `'2026-12-25 23:59:59'` 能查出本例两行，但不彻底：如果 `created_at` 带毫秒/微秒（`DATETIME(3)`），`23:59:59.500` 仍会漏；而且每个月最后一天、闰年都要人工算对。半开区间 `>= 起点 AND < 下一周期起点` 没有这些问题。
- 写法 A 结果对但慢：`DATE(created_at)` 把函数套在列上，MySQL 无法用 `created_at` 上的索引做范围定位（索引里存的是原始值，不是 `DATE()` 算完的值），只能逐行计算再过滤——和 Day04 第 9 题 `LOWER(TRIM(ename)) = 'smith'` 是同一个道理。写法 C 列上不套函数，索引可直接定位范围（索引细节 Day18、Day27 再深入）。
- 统一套路：**左闭右开**。某天：`>= '2026-12-25' AND < '2026-12-26'`；某月：`>= '2026-12-01' AND < '2027-01-01'`。起点、终点都写成周期零点，不用操心月末是 28/30/31 号，也不用管时分秒精度。
- 补充：`created_at` 是 DATE 类型（只有日期没有时间）时，写法 B 没问题；坑只出现在 DATETIME/TIMESTAMP 列上。先确认列类型，再决定写法。

易错点：对 DATETIME 列用 `BETWEEN '某天' AND '某天'`；用 `DATE(列) = '某天'` 图省事，数据量小看不出慢，上线后全表扫描。

### 8. cast 脏数据与隐式转换排查

预期结果：a=12.00，b=0.00，c=0，d=12.30，e=2026-12-28，f=12，g=1（真）。其中 a、b、c、f 会产生 warning（截断/非法数字），用 `SHOW WARNINGS;` 可见，但查询本身成功返回。

讲解：

- `CAST` 解析字符串数字的规则是「能读多少读多少」：`'12abc'` 读到 12 后遇到字母停下 → 12.00；`'abc'` 一个数字都读不到 → 0；`''` → 0。都不报错。这意味着 id=6 的订单金额被悄悄记成 12 元、id=7 和 id=10 记成 0 元，汇总金额、客单价全被污染，而且没有任何报错提醒——这是比报错更危险的失败方式。
- `'12abc' + 0`（f）是隐式转换：字符串参与算术时 MySQL 自动按同样规则转数字，结果 12。`'abc' = 0`（g）为真也是隐式转换：字符串和数字比较时，字符串先转数字，`'abc'` → 0，所以 `0 = 0` 为真。排查风险：拿字符串列和数字比（比如 `WHERE amount_str = 0`），会把 `'abc'`、`''`、`'0xyz'` 全查出来，排查时容易误判「这些订单金额是 0」。
- 正确做法分三层：① 列类型就用 `DECIMAL(10,2)` 存金额，入库时非法值在严格模式（`STRICT_TRANS_TABLES`，MySQL 5.7+ 默认开）下直接报错拦截；② 外部导入先落临时表做校验，脏数据单独隔离/告警，不要混进正式表；③ 查询期 cast 只能当临时补救，且要配合校验（如正则判断格式）把脏行挑出来人工处理，不能 cast 完当没事。
- `CAST(x AS CHAR)` 和 `CONVERT(x, CHAR)` 基本等价，`CONVERT` 多一个用法是转字符集：`CONVERT(x USING utf8mb4)`，处理乱码/字符集转换时必须用它，`CAST` 做不到。面试问到就答这个区别。

易错点：以为 cast 失败会抛异常（在 Java 里 `Double.parseDouble("abc")` 会抛，MySQL 不会）——前端转全栈特别容易把这个直觉带过来；用 `= 0` 排查字符串金额列。

### 9. if / ifnull / coalesce 的边界与面试追问

预期结果：a='no'，b='no'，c='no'，d=NULL，e='兜底'，f=NULL，g=5。

讲解：

- `IF` 的条件判断：条件为真（非零数字）走第一分支；条件为 0、为 NULL、或转成数字是 0，走第二分支。`IF(NULL, ...)` 给 'no'，因为 NULL 在布尔语境里不算真——SQL 的三值逻辑（真/假/未知）里，`IF` 把「未知」归到 else。它不报错，这既是方便也是坑：条件写错导致 NULL 时会静默走 else。
- `IF('abc', 'yes', 'no')` 给 'no'：字符串转数字是 0（第 8 题的隐式转换），0 为假。
- `IF(discount > 0, '有优惠', '无优惠')` 在 discount 为 NULL 时：`NULL > 0` 是 NULL → 走 else → '无优惠'。结果恰好符合业务语义，但这是「碰巧对」：如果业务上「没有优惠记录（NULL）」和「优惠为 0」要区分展示，这个写法就把两者混了。写之前先想清 NULL 应该归哪一类，必要时先 `IFNULL(discount, 0)` 显式处理，或用 `CASE WHEN discount IS NULL THEN ... WHEN discount > 0 THEN ... END` 把三种情况写明。
- 三者一句话区分：`IFNULL(a, b)`——a 为 NULL 时用 b 顶上（两参数）；`COALESCE(a, b, c...)`——从左到右第一个不为 NULL 的（多参数，标准 SQL）；`NULLIF(a, b)`——a 等于 b 时变 NULL，否则原样（常用于把 0/空字符串这种「假值」统一成 NULL，或防除零：`x / NULLIF(y, 0)`，y=0 时结果 NULL 而不是报错/无穷）。
- `NOW()` 返回语句开始执行时的当前日期时间（同一条语句里多次调用结果一致）；`CURDATE()` 只返回当前日期；`SYSDATE()` 返回函数实际执行那一刻的时间（同一条语句里每次调用都可能不同，且不能用索引优化）。日常用 `NOW()` / `CURDATE()`，`SYSDATE()` 除非有特殊需求别用。
- 本套题用固定日期 `'2026-12-28'` 是为了结果可复现——用 `CURDATE()` 的话，你哪天做题答案就变哪天，没法对照。真实业务查「今天的订单」按第 7 题的左闭右开套路写：`created_at >= CURDATE() AND created_at < CURDATE() + INTERVAL 1 DAY`，列上不套函数、范围精确覆盖全天。

易错点：以为 `IF(NULL, ...)` 会报错或走第一分支；`NULLIF` 和 `IFNULL` 记反；查今天数据写 `DATE(created_at) = CURDATE()`（结果对、走不了索引）。
