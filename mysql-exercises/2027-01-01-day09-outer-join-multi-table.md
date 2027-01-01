# Day09 外连接、全连接、多表连接

- 日期：2027-01-01
- 来源：《MySQL》第 22.5~22.7 节（外连接、全连接、多表连接）
- 规则：先独立做完 9 道题，再看 `answers/` 里的参考答案；每题把你写的 SQL 贴在本题下方，方便晚间核对。
- 本套场景：电商订单（客户 customer + 订单 orders + 订单明细 order_item + 商品 product），和 Day08 的 emp/dept 轮换。故意埋了几个点：钱七、孙八注册了但从没下过单；106 号订单是游客下单（`customer_id` 为 NULL）；107 号订单的 `customer_id = 99`，但客户表里没有 99 号客户（客户被删了留下的脏数据）；王五只有一单而且已取消；「显示器支架」从来没被买过。昨天内连接会把这些「配不上」的行全部丢掉，今天外连接就是来把它们找回来的。

## 准备：初始化测试数据

```sql
CREATE DATABASE IF NOT EXISTS exercise DEFAULT CHARACTER SET utf8mb4;
USE exercise;

DROP TABLE IF EXISTS order_item;
DROP TABLE IF EXISTS orders;
DROP TABLE IF EXISTS product;
DROP TABLE IF EXISTS customer;

CREATE TABLE customer (
  id    INT PRIMARY KEY,
  cname VARCHAR(20) NOT NULL,  -- 客户姓名
  city  VARCHAR(20) NOT NULL   -- 所在城市
);

INSERT INTO customer VALUES
(1, '张三', '北京'),
(2, '李四', '上海'),
(3, '王五', '北京'),
(4, '赵六', '深圳'),
(5, '钱七', '广州'),   -- 注册了，从没下过单
(6, '孙八', '上海');   -- 注册了，从没下过单

CREATE TABLE product (
  id    INT PRIMARY KEY,
  pname VARCHAR(30) NOT NULL,  -- 商品名称
  price INT NOT NULL           -- 当前售价
);

INSERT INTO product VALUES
(1, '键盘',       299),
(2, '鼠标',       129),
(3, '显示器',     1299),
(4, '耳机',       499),
(5, '显示器支架', 89),    -- 从来没被买过
(6, '摄像头',     399);

CREATE TABLE orders (
  id           INT PRIMARY KEY,
  customer_id  INT,            -- 下单客户，NULL = 游客下单
  order_date   DATE NOT NULL,
  status       VARCHAR(20) NOT NULL,  -- paid 已支付 / cancelled 已取消
  total_amount INT NOT NULL    -- 订单总金额
);

INSERT INTO orders VALUES
(101, 1,    '2026-12-01', 'paid',      557),
(102, 1,    '2026-12-10', 'paid',      1299),
(103, 2,    '2026-12-05', 'paid',      628),
(104, 3,    '2026-12-15', 'cancelled', 299),   -- 王五唯一的一单，已取消
(105, 4,    '2026-12-20', 'paid',      998),
(106, NULL, '2026-12-22', 'paid',      387),   -- 游客下单
(107, 99,   '2026-12-25', 'paid',      399);   -- 99 号客户不存在（脏数据）

CREATE TABLE order_item (
  id         INT PRIMARY KEY,
  order_id   INT NOT NULL,  -- 所属订单
  product_id INT NOT NULL,  -- 商品
  qty        INT NOT NULL,  -- 数量
  unit_price INT NOT NULL   -- 下单时单价
);

INSERT INTO order_item VALUES
(1, 101, 1, 1, 299),
(2, 101, 2, 2, 129),
(3, 102, 3, 1, 1299),
(4, 103, 2, 1, 129),
(5, 103, 4, 1, 499),
(6, 104, 1, 1, 299),
(7, 105, 4, 2, 499),
(8, 106, 2, 3, 129),
(9, 107, 6, 1, 399);
```

## 初级（3 道）

### 1. 左外连接：所有客户和他们的订单
用 `LEFT JOIN`（`LEFT OUTER JOIN` 的简写）查询所有客户的：客户姓名 `cname`、城市 `city`、订单号 `id`（给订单号起别名 `order_id`）、下单日期 `order_date`、订单状态 `status`、订单金额 `total_amount`，按客户 `id` 升序、同一客户内按订单号升序。
先预测：返回几行？钱七、孙八会出现吗，他们的订单列是什么？张三会出现几次？106、107 号订单会出现吗，为什么？再和昨天内连接的思路对比：如果这里用内连接，会返回几行、少了谁？

我的 SQL / 预测：

```sql

```

### 2. 右外连接与「换边」：所有订单和下单客户
（a）把第 1 题改写成右外连接：`orders` 在左、`customer` 在右，用 `RIGHT JOIN`，要求结果和第 1 题完全一样（同样 7 行、同样排序）。想一想：右外连接保留的是哪一侧的全部行？为什么项目里大多数人只用 `LEFT JOIN`、把表顺序调换，而不是用 `RIGHT JOIN`？
（b）再写一条：以 `orders` 为左表 `LEFT JOIN customer`，查所有订单的订单号、日期、状态、金额和下单客户姓名 `cname`，按订单号升序。先预测返回几行，106、107 号订单的 `cname` 是什么，钱七、孙八这次会出现吗？

我的 SQL / 预测：

```sql

```

### 3. 反连接：找出「没有」的那些
（a）找出从没下过单的客户：姓名、城市。提示：`LEFT JOIN` 之后，配不上订单的客户，订单那侧的列全是 NULL，用 `WHERE ... IS NULL` 把他们筛出来；判断列要选订单的主键 `o.id`，不要选可能本身就为 NULL 的列。
（b）用同样的思路找出从来没被买过的商品：商品名称 `pname`、售价 `price`。先预测返回哪几件商品（注意摄像头在 107 号订单里被买过，哪怕那单是脏数据）。
（c）想一想：第 3 题这种「左连接 + IS NULL」的写法，业务上还有哪些常见用途？（比如没分配部门的员工、没有下属的领导、没被选过的课程。）

我的 SQL / 预测：

```sql

```

## 中级（3 道）

### 4. 左连接 + 分组：每个客户的订单数与消费总额
按客户分组，显示客户姓名 `cname`、订单数（别名 `order_count`）、消费总额（别名 `total_spent`），按客户 `id` 升序。要求没下过单的客户也要出现，订单数显示 0、消费总额显示 0（不是 NULL）。
先预测每一行的三个值。特别注意两个坑：
- 订单数用 `COUNT(*)` 还是 `COUNT(o.id)`？钱七那行分别会得到几，为什么？
- 消费总额用 `SUM(o.total_amount)`，钱七那行是几？怎么把它变成 0（想想 Day05 的 `IFNULL` / `COALESCE`）？
再想一想：王五那单已取消，现在的统计把他算进去了。如果业务口径是「只算已支付」，条件应该加在哪里才不会把钱七、孙八弄丢？（第 7 题细说，先留个印象。）

我的 SQL / 预测：

```sql

```

### 5. 多表连接：订单明细清单
一张订单明细清单要同时用到四张表：订单 `orders`、明细 `order_item`、商品 `product`、客户 `customer`。查询：订单号（别名 `order_id`）、下单日期、客户姓名 `cname`、商品名称 `pname`、数量 `qty`、下单单价 `unit_price`、小计（`qty * unit_price`，别名 `subtotal`），按订单号升序、同一订单内按明细 `id` 升序。
要求：106、107 号订单的明细也要出现在清单里（客户姓名可以是 NULL）。想一想四张表之间分别该用内连接还是左连接，为什么。
先预测：返回几行？哪几行的 `cname` 是 NULL？101 号订单会出现几次？

我的 SQL / 预测：

```sql

```

### 6. 左连接 + 条件聚合：每个商品的已支付销量
按商品分组，显示商品名称 `pname`、已支付总销量（别名 `paid_qty`）、已支付销售总额（别名 `paid_amount`），按已支付总销量降序、销量相同按商品 `id` 升序。要求：从没被买过的商品也要出现，销量和金额显示 0；已取消订单里的商品不算销量。
提示：商品要左连接明细，明细还要连到订单才能知道订单状态；统计时用条件聚合 `SUM(CASE WHEN ... THEN ... ELSE 0 END)`（Day05 学过 `CASE`/`IF` 的思路），而不是在 `WHERE` 里过滤状态。
先预测每个商品的两个数：键盘被买过两次（101 已支付、104 已取消），已支付销量是几？鼠标在三单里出现过，总销量是几？

我的 SQL / 预测：

```sql

```

## 高级（3 道）

### 7. ON 与 WHERE 在外连接下不等价（昨天的悬念）
先预测下面三条 SQL 各返回几行、分别少了谁，再运行验证：

```sql
-- A
SELECT c.cname, o.id AS order_id, o.status, o.total_amount
FROM customer c
LEFT JOIN orders o ON o.customer_id = c.id
WHERE o.status = 'paid'
ORDER BY c.id, o.id;

-- B
SELECT c.cname, o.id AS order_id, o.status, o.total_amount
FROM customer c
LEFT JOIN orders o ON o.customer_id = c.id AND o.status = 'paid'
ORDER BY c.id, o.id;

-- C
SELECT c.cname, o.id AS order_id, o.status, o.total_amount
FROM customer c
LEFT JOIN orders o ON o.customer_id = c.id
WHERE o.status = 'paid' OR o.id IS NULL
ORDER BY c.id, o.id;
```

追问：（1）昨天内连接下「条件放 ON 还是 WHERE」结果一样，今天为什么不一样？用执行顺序解释：`ON` 在连接配对阶段起什么作用，`WHERE` 在连接完成之后对补了 NULL 的行做了什么？（2）A 实际上退化成了什么连接？（3）B 和 C 都保留了钱七、孙八，但 C 还是少了一个人——少了谁？为什么 C 救不回王五？（4）总结一条规则：外连接里，对「被保留侧对面那张表」（右表）的过滤条件应该放哪里？对左表本身的过滤条件放哪里？

我的 SQL / 回答：

```sql

```

### 8. 全连接：MySQL 没有 FULL JOIN 怎么办
业务需求：「客户和订单全都要看」——所有客户（包括没下单的）+ 所有订单（包括找不到客户的），配得上的配成一行，配不上的另一侧补 NULL。这叫全外连接（FULL OUTER JOIN）。
（a）先确认：MySQL 支持 `FULL JOIN` 语法吗？直接写会发生什么？
（b）用「左连接 `UNION` 右连接」模拟全连接，查客户姓名、订单号、状态、金额（列的顺序和类型两边要对齐），先预测返回几行（左连接 7 行、右连接 7 行，合并后为什么不是 14 行？）。`UNION` 的去重在这里起什么作用？（`UNION` 本身是 Day11 的内容，今天先会用这个套路。）
（c）另一种写法是「左连接 `UNION ALL` 右连接中左表为空的部分」，它和（b）比有什么好处？什么情况下（b）的 `UNION` 去重反而会把真实数据误删（想想两行所有列都相同、但确实是两条记录的情况）？
（d）如果需求只要「两边对不上的孤儿数据」：没下单的客户 + 找不到客户的订单，用今天学过的反连接思路怎么拼？

我的 SQL / 回答：

```sql

```

### 9. 后端实战：客户消费报表两个 bug 一起排查
运营要一张「每个客户消费总额」报表（没下过单的客户显示 0，只算已支付订单）。同事写了下面这条 SQL，上线后运营反馈：① 没下过单的客户不见了；② 张三、李四的消费总额比实际高。

```sql
SELECT c.cname, SUM(o.total_amount) AS total_spent
FROM customer c
LEFT JOIN orders o ON o.customer_id = c.id
LEFT JOIN order_item oi ON oi.order_id = o.id
WHERE o.status = 'paid'
GROUP BY c.id, c.cname
ORDER BY c.id;
```

（a）用今天的数据手算：这条 SQL 实际返回几行、每个人的 `total_spent` 是多少？张三实际已支付总额是 1856，这条 SQL 算出多少，多出来的部分是怎么来的（和 Day08 第 7 题的连接放大对比）？李四为什么也翻倍、赵六为什么没事？
（b）两个 bug 分别对应今天哪道题的知识点？逐个指出并改对：改完的 SQL 要同时满足「没下单客户显示 0」「只算已支付」「金额不放大」。想一想：这张报表到底需不需要连 `order_item`？如果以后报表还要加「购买商品件数」，又该怎么连才不放大金额（提示：先按订单聚合再连接的思路，子查询是明天 Day10，今天先说思路；或者金额改用明细小计求和，口径有什么区别）？
（c）面试追问：报表数字对不上，你的排查顺序是什么？（先确认口径：算不算取消单、游客单算谁的；再数连接前后的行数；再查连接键是否唯一、有没有一对多放大；最后查过滤条件放的位置有没有把外连接退化成内连接。）

我的 SQL / 回答：

```sql

```
