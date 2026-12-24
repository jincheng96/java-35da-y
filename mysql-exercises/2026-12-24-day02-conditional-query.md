# Day02 条件查询

- 日期：2026-12-24
- 来源：《MySQL》第 15 节（条件查询）
- 规则：先独立做完 9 道题，再看 `answers/` 里的参考答案；每题把你写的 SQL 贴在本题下方，方便晚间核对。
- 本套场景：电商订单（与 Day01 的 emp 表轮换）。

## 准备：初始化测试数据

```sql
CREATE DATABASE IF NOT EXISTS exercise DEFAULT CHARACTER SET utf8mb4;
USE exercise;

DROP TABLE IF EXISTS orders;
CREATE TABLE orders (
  id         INT PRIMARY KEY,
  order_no   VARCHAR(20) NOT NULL,
  buyer      VARCHAR(20) NOT NULL,
  product    VARCHAR(50) NOT NULL,
  category   VARCHAR(20),
  amount     DECIMAL(10,2) NOT NULL,
  quantity   INT NOT NULL,
  status     VARCHAR(20) NOT NULL,
  coupon     DECIMAL(10,2),
  created_at DATETIME NOT NULL,
  remark     VARCHAR(50)
);

INSERT INTO orders VALUES
(1, 'ORD20261201','张小明','无线机械键盘','数码',300.00,1,'已支付',20.00,'2026-12-01 10:15:00',NULL),
(2, 'ORD20261202','李小红','100%纯棉T恤','服饰',99.00,2,'已支付',NULL,'2026-12-02 09:00:00','送礼'),
(3, 'ORD20261203','王大锤','USB_C数据线','数码',39.90,3,'已支付',5.00,'2026-12-03 14:30:00',NULL),
(4, 'ORD20261204','张小明','iPhone手机壳','数码',59.00,1,'待支付',NULL,'2026-12-04 20:00:00',NULL),
(5, 'ORD20261205','赵六','Java核心技术','图书',128.00,1,'已支付',10.00,'2026-12-05 11:11:00','送礼'),
(6, 'ORD20261206','钱七','空气炸锅','家电',899.00,1,'已支付',100.00,'2026-12-06 16:45:00',NULL),
(7, 'ORD20261207','孙八','扫地机器人','家电',1999.00,1,'已取消',NULL,'2026-12-07 08:30:00','用户取消'),
(8, 'ORD20261208','周九','MySQL必知必会','图书',45.00,2,'已支付',NULL,'2026-12-07 23:59:00',NULL),
(9, 'ORD20261209','吴十','机械键盘键帽','数码',79.00,1,'已退款',0.00,'2026-12-08 12:00:00','质量问题'),
(10,'ORD20261210','郑一','纯棉卫衣','服饰',199.00,1,'已支付',30.00,'2026-12-09 13:20:00',NULL),
(11,'ORD20261211','王小二','降噪耳机','数码',1299.00,1,'已支付',200.00,'2026-12-10 19:40:00','送礼'),
(12,'ORD20261212','李小红','电饭煲','家电',399.00,1,'待支付',NULL,'2026-12-11 07:50:00',NULL),
(13,'ORD20261213','张三丰','太极服','服饰',159.00,1,'已支付',NULL,'2026-12-12 18:18:00',NULL),
(14,'ORD20261214','刘备','三国演义','图书',88.00,1,'已取消',8.00,'2026-12-13 21:00:00',NULL);
```

说明：`coupon` 为 NULL 表示没用优惠券（注意 id=9 的 coupon 是 0.00，不是 NULL）；`remark` 为 NULL 表示没写备注。

## 初级（3 道）

### 1. 比较 + AND
查询金额（amount）大于 200、且状态（status）为「已支付」的订单，显示 id、buyer、product、amount、status。

我的 SQL：

```sql

```

### 2. IN + 不等于
查询分类（category）是「数码」或「图书」、且状态不是「已取消」的订单，显示 id、product、category、status。要求用 `IN` 写分类条件，并想一想：状态的「不等于」有哪两种写法？

我的 SQL：

```sql

```

### 3. LIKE 与下划线
查询买家（buyer）姓名为「张」开头、且总共 3 个字的订单，显示 id、buyer、product。提示：`LIKE` 里 `_` 代表一个字符，`%` 代表任意多个字符——这题该用哪个？

我的 SQL：

```sql

```

## 中级（3 道）

### 4. BETWEEN 边界
查询金额在 100 到 300 之间（含 100 和 300 本身）的订单，显示 id、product、amount。要求用 `BETWEEN ... AND ...` 写，并回答：它等价于哪两个比较条件？`NOT BETWEEN` 又是什么意思？

我的 SQL / 回答：

```sql

```

### 5. AND / OR 优先级与括号
查询「分类是数码或家电、金额小于 500、状态为已支付」的订单，显示 id、product、category、amount、status。
先预测：如果把括号去掉，写成 `category = '数码' OR category = '家电' AND amount < 500 AND status = '已支付'`，会多查出哪几行？为什么？再写出正确版验证。

我的 SQL / 预测：

```sql

```

### 6. IS NULL 与「不等于」的坑
（a）查询没用优惠券（coupon 为 NULL）的订单，显示 id、product、coupon。
（b）有人这样查「优惠券不是 20 元的订单」：`WHERE coupon <> 20`。先预测它会漏掉哪些订单、为什么，再写出正确版（没用券的也要算进来）。

我的 SQL / 预测：

```sql

```

## 高级（3 道）

### 7. NOT IN 里混入 NULL
（a）查询分类不是「服饰」也不是「图书」的订单（用 `NOT IN`），显示 id、product、category。
（b）先预测：`WHERE category NOT IN ('服饰', '图书', NULL)` 会查出几行？为什么？提示：把 `NOT IN` 展开成一串 `<>` 用 `AND` 连接，再想想和 NULL 比较的结果是什么、`WHERE` 只保留条件为哪种值的行。

我的 SQL / 预测：

```sql

```

### 8. LIKE 匹配字面量 % 和 _
表里有商品名带 `%`（id=2）和带 `_`（id=3）。
（a）查询商品名中真正包含 `%` 这个字符的订单；
（b）查询商品名中真正包含 `_` 这个字符的订单；
（c）查询商品名以 `iphone`（全小写）开头的订单，预测能不能查到 id=4，为什么？
提示：直接 `LIKE '%%%'` 或 `LIKE '%_%'` 是查不准的，需要转义；可以用 `ESCAPE` 指定转义符。

我的 SQL / 预测：

```sql

```

### 9. 日期范围与隐式转换排查
（a）查「2026-12-07 当天已支付」的订单。有人写 `WHERE status = '已支付' AND created_at BETWEEN '2026-12-07' AND '2026-12-07'`，先预测他能不能查到 id=8（2026-12-07 23:59 下单）、为什么，再写出正确版。
（b）预测下面三条各查出什么，并说明原因：
`SELECT id FROM orders WHERE amount = '300';`
`SELECT id FROM orders WHERE amount = '300元';`
`SELECT id FROM orders WHERE id = '1abc';`

我的 SQL / 预测：

```sql

```
