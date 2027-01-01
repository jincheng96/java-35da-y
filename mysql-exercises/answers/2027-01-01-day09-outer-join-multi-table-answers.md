# Day09 参考答案：外连接、全连接、多表连接

- 日期：2027-01-01
- 题目文件：`../2027-01-01-day09-outer-join-multi-table.md`
- 说明：每题给出完整 SQL、讲解、预期结果和易错点。先自己做完再对照；行数、数值对不上时，先看「易错点」里是不是踩了同一个坑。

## 初级

### 1. 左外连接：所有客户和他们的订单

```sql
SELECT c.cname, c.city, o.id AS order_id, o.order_date, o.status, o.total_amount
FROM customer c
LEFT JOIN orders o ON o.customer_id = c.id
ORDER BY c.id ASC, o.id ASC;
```

讲解：

- 左外连接的规则：**左表（customer）的每一行都必须出现**。能在右表（orders）找到满足 `ON` 条件的行，就配成一行输出（找到几行就输出几行）；找不到，就输出一行，右表所有列补 NULL。
- `LEFT JOIN` 是 `LEFT OUTER JOIN` 的简写，`OUTER` 可以省略，写不写效果一样。
- 判断「用内连接还是外连接」的关键问题永远是：**配不上的行，要不要保留？** 要保留哪一侧，就把哪一侧放左边用 `LEFT JOIN`。

预期结果：7 行。

| cname | city | order_id | order_date | status | total_amount |
|---|---|---|---|---|---|
| 张三 | 北京 | 101 | 2026-12-01 | paid | 557 |
| 张三 | 北京 | 102 | 2026-12-10 | paid | 1299 |
| 李四 | 上海 | 103 | 2026-12-05 | paid | 628 |
| 王五 | 北京 | 104 | 2026-12-15 | cancelled | 299 |
| 赵六 | 深圳 | 105 | 2026-12-20 | paid | 998 |
| 钱七 | 广州 | NULL | NULL | NULL | NULL |
| 孙八 | 上海 | NULL | NULL | NULL | NULL |

逐个对预测：

- 张三出现 2 次：他有两单，左表一行配上右表两行，输出两行。这不是重复数据，是连接的正常展开。
- 钱七、孙八没下过单，右表配不上，订单列全部补 NULL，但人保留下来了——这正是外连接和内连接的区别。
- 106（游客单）、107（99 号客户）不出现：左连接只保证左表（客户）不丢，右表（订单）里配不上客户的行照样被丢弃。想保留它们，要把 orders 放左边（第 2 题 b）。
- 如果用内连接：只剩配对成功的 5 行（张三 2 行 + 李四、王五、赵六各 1 行），钱七、孙八被丢掉。

易错点：

- 以为左连接返回行数 = 左表行数。不对：左表一行配上右表多行时会展开，行数只会大于等于左表行数（这里 6 个客户 → 7 行）。
- 把表顺序写反：`FROM orders o LEFT JOIN customer c` 保留的是所有订单，不是所有客户。写之前先想清楚「谁不能丢」。

### 2. 右外连接与「换边」：所有订单和下单客户

（a）右外连接写法：

```sql
SELECT c.cname, c.city, o.id AS order_id, o.order_date, o.status, o.total_amount
FROM orders o
RIGHT JOIN customer c ON o.customer_id = c.id
ORDER BY c.id ASC, o.id ASC;
```

结果和第 1 题完全一样，7 行。右外连接保留的是**右表**（customer）的全部行，左表（orders）配不上的丢弃、右表配不上的补 NULL——和「把两表换边写左连接」是同一件事。

为什么项目里基本只用 `LEFT JOIN`：人的阅读习惯是从左往右，「主表在左、附带信息在右、主表不能丢」一眼就能看懂；`RIGHT JOIN` 要把保留侧放在右边，读代码时容易看反。多表连接时统一用 `LEFT JOIN`，保留侧的传递关系也更清楚。`RIGHT JOIN` 只要能看懂老代码即可，自己写优先换边成 `LEFT JOIN`。

（b）以订单为左表：

```sql
SELECT o.id AS order_id, o.order_date, o.status, o.total_amount, c.cname
FROM orders o
LEFT JOIN customer c ON c.id = o.customer_id
ORDER BY o.id ASC;
```

预期结果：7 行（7 张订单一张不少）。

| order_id | order_date | status | total_amount | cname |
|---|---|---|---|---|
| 101 | 2026-12-01 | paid | 557 | 张三 |
| 102 | 2026-12-10 | paid | 1299 | 张三 |
| 103 | 2026-12-05 | paid | 628 | 李四 |
| 104 | 2026-12-15 | cancelled | 299 | 王五 |
| 105 | 2026-12-20 | paid | 998 | 赵六 |
| 106 | 2026-12-22 | paid | 387 | NULL |
| 107 | 2026-12-25 | paid | 399 | NULL |

- 106 号订单 `customer_id` 为 NULL：`NULL = c.id` 永远不为真，配不上任何客户，`cname` 补 NULL。
- 107 号订单 `customer_id = 99`：客户表没有 99 号，同样配不上，`cname` 补 NULL。注意这两种情况在结果里长得一样（都是 NULL），但原因不同：一个是业务允许的游客单，一个是脏数据。排查时要回原表看 `customer_id` 到底是 NULL 还是指向不存在的值。
- 钱七、孙八这次不出现：他们是右表（customer）里配不上订单的行，左连接不保证右表不丢。

易错点：第 1 题和第 2 题（b）都返回 7 行，纯属巧合（6 客户展开成 7 行 vs 7 订单每单一行），内容完全不同。不要用行数相同判断结果相同。

### 3. 反连接：找出「没有」的那些

（a）从没下过单的客户：

```sql
SELECT c.cname, c.city
FROM customer c
LEFT JOIN orders o ON o.customer_id = c.id
WHERE o.id IS NULL
ORDER BY c.id ASC;
```

预期结果：2 行，钱七（广州）、孙八（上海）。

讲解：左连接后，没下过单的客户订单列全是 NULL；下过单的客户 `o.id` 是真实订单号，不为 NULL。所以 `WHERE o.id IS NULL` 精确筛出「配不上」的客户。这种写法叫反连接（anti join），是找「没有关联记录」的标准套路。

（b）从没被买过的商品：

```sql
SELECT p.pname, p.price
FROM product p
LEFT JOIN order_item oi ON oi.product_id = p.id
WHERE oi.id IS NULL
ORDER BY p.id ASC;
```

预期结果：1 行，显示器支架（89）。摄像头虽然只在脏数据订单 107 里出现过，但明细表里确实有它的一行，所以算「被买过」。连接只看数据配不配得上，不判断业务对错。

（c）常见用途：没分配部门的员工（emp 左连接 dept 后 `deptno IS NULL`，Day08 的诸葛亮）、没有直属下属的领导（自连接反查）、没被选过的课程、没有订单的商品要下架、注册未下单用户做运营召回——凡是「找 A 里没有 B 的」，都是这个套路。后面 Day10 子查询还会学 `NOT EXISTS` 写法，效果相同。

易错点：

- 判断列选错：`WHERE o.customer_id IS NULL` 也能筛出钱七、孙八（补 NULL 的行这列也是 NULL），但语义不严谨——如果将来 orders 允许 `customer_id` 为 NULL 的行参与配对（它配不上任何客户，所以不会出现在这里），判断就会含糊。选右表主键 `o.id` 最稳：主键不为 NULL，它为 NULL 只可能来自外连接补空。
- 写成 `WHERE o.id = NULL`：`NULL` 不能用 `=` 比较，结果永远不是真，一行都查不出来（Day05 的坑）。必须用 `IS NULL`。

## 中级

### 4. 左连接 + 分组：每个客户的订单数与消费总额

```sql
SELECT c.cname,
       COUNT(o.id) AS order_count,
       COALESCE(SUM(o.total_amount), 0) AS total_spent
FROM customer c
LEFT JOIN orders o ON o.customer_id = c.id
GROUP BY c.id, c.cname
ORDER BY c.id ASC;
```

预期结果：6 行。

| cname | order_count | total_spent |
|---|---|---|
| 张三 | 2 | 1856 |
| 李四 | 1 | 628 |
| 王五 | 1 | 299 |
| 赵六 | 1 | 998 |
| 钱七 | 0 | 0 |
| 孙八 | 0 | 0 |

讲解两个坑：

- 订单数必须用 `COUNT(o.id)`：`COUNT(列)` 不数 NULL。钱七左连接后有一行补 NULL 的记录，`COUNT(o.id)` 数到 0 个非 NULL，得到 0，正确；`COUNT(*)` 数的是行数，那行补空记录也算一行，得到 1，错误。记住：**左连接后统计右表数量，用 `COUNT(右表主键)`，不要用 `COUNT(*)`。**
- 消费总额：钱七那组只有一行 NULL，`SUM` 忽略 NULL 后没有任何值可加，结果是 NULL 不是 0（Day06 讲过）。用 `COALESCE(..., 0)`（或 `IFNULL`）把 NULL 换成 0 显示。
- 分组列写 `c.id, c.cname`：按主键 id 分组保证同名客户不被合并（两个张三是两个人），`cname` 因为和主键一一对应可以一起 select（Day07 第 7 题的函数依赖）。

关于王五：他那单已取消，当前口径「所有订单」把 299 算进去了。如果口径改成「只算已支付」，条件要加在 `ON` 里：`LEFT JOIN orders o ON o.customer_id = c.id AND o.status = 'paid'`，这样王五、钱七、孙八都保留、金额为 0。加在 `WHERE` 里会把他们弄丢，原因第 7 题细说。

易错点：

- `COUNT(*)` 导致没下单客户订单数显示 1，是左连接分组最常见的 bug，面试也常问。
- 忘了 `COALESCE`，报表里出现 NULL，前端展示成空白或 `null`，运营会以为数据丢了。

### 5. 多表连接：订单明细清单

```sql
SELECT o.id AS order_id, o.order_date, c.cname,
       p.pname, oi.qty, oi.unit_price,
       oi.qty * oi.unit_price AS subtotal
FROM orders o
JOIN order_item oi ON oi.order_id = o.id
JOIN product p ON p.id = oi.product_id
LEFT JOIN customer c ON c.id = o.customer_id
ORDER BY o.id ASC, oi.id ASC;
```

连接类型怎么选，逐对想：

- orders → order_item：清单以明细为粒度，每张订单至少有一条明细（业务上成立），用内连接。反过来想：如果存在没有明细的订单且要求显示，才需要左连接。
- order_item → product：每条明细必然对应一件商品，用内连接。
- orders → customer：游客单和脏数据单配不上客户，但明细清单要求它们出现，所以用左连接，`cname` 补 NULL。
- 多表连接就是把两两连接串起来：先 orders 连明细、再连商品、再左连客户，`ON` 条件各自写清。表多了别名必须起好，每列带表别名。

预期结果：9 行（9 条明细一条一行）。

| order_id | order_date | cname | pname | qty | unit_price | subtotal |
|---|---|---|---|---|---|---|
| 101 | 2026-12-01 | 张三 | 键盘 | 1 | 299 | 299 |
| 101 | 2026-12-01 | 张三 | 鼠标 | 2 | 129 | 258 |
| 102 | 2026-12-10 | 张三 | 显示器 | 1 | 1299 | 1299 |
| 103 | 2026-12-05 | 李四 | 鼠标 | 1 | 129 | 129 |
| 103 | 2026-12-05 | 李四 | 耳机 | 1 | 499 | 499 |
| 104 | 2026-12-15 | 王五 | 键盘 | 1 | 299 | 299 |
| 105 | 2026-12-20 | 赵六 | 耳机 | 2 | 499 | 998 |
| 106 | 2026-12-22 | NULL | 鼠标 | 3 | 129 | 387 |
| 107 | 2026-12-25 | NULL | 摄像头 | 1 | 399 | 399 |

- 101 号订单出现 2 次，因为它有两条明细。清单粒度是明细行，订单信息重复出现是正常的；前端要按订单分组展示时再在代码里组装。
- 106、107 两行 `cname` 为 NULL，靠左连接保住了。

易错点：

- 四张表全用内连接：106、107 两行会消失（配不上客户），清单少 2 行。
- 连接顺序和类型混搭时要小心：内连接和左连接混写，执行顺序是从左到右逐个连接；如果把左连接写在前面、后面再内连接一张可能配不上的表，前面补的 NULL 行可能又被后面的内连接丢掉。原则：先想清每一步「谁不能丢」，不确定的就把左连接放后面、并逐段验证行数。

### 6. 左连接 + 条件聚合：每个商品的已支付销量

```sql
SELECT p.pname,
       SUM(CASE WHEN o.status = 'paid' THEN oi.qty ELSE 0 END) AS paid_qty,
       SUM(CASE WHEN o.status = 'paid' THEN oi.qty * oi.unit_price ELSE 0 END) AS paid_amount
FROM product p
LEFT JOIN order_item oi ON oi.product_id = p.id
LEFT JOIN orders o ON o.id = oi.order_id
GROUP BY p.id, p.pname
ORDER BY paid_qty DESC, p.id ASC;
```

讲解：

- 商品不能丢（没卖过的也要显示 0），所以 product 左连接明细；明细连订单是为了拿订单状态，明细的 `order_id` 是 NULL 时（支架那行）订单也配不上，同样左连接。
- 「只算已支付」用条件聚合实现：每一行先判断状态，已支付才把数量/金额计入，否则计 0，再 `SUM`。这样已取消的行不贡献数值，但商品行本身不会被过滤掉。
- 支架那行：`oi.qty` 和 `o.status` 都是 NULL，`CASE WHEN NULL = 'paid'` 不为真，走 `ELSE 0`，`SUM` 得到 0，不需要再套 `COALESCE`——这是 `ELSE 0` 的功劳。如果写成 `SUM(CASE WHEN ... THEN oi.qty END)`（没有 ELSE），支架会得到 NULL。

预期结果：6 行。

| pname | paid_qty | paid_amount |
|---|---|---|
| 鼠标 | 6 | 774 |
| 耳机 | 3 | 1497 |
| 键盘 | 1 | 299 |
| 显示器 | 1 | 1299 |
| 摄像头 | 1 | 399 |
| 显示器支架 | 0 | 0 |

验算：鼠标在 101（2 个）、103（1 个）、106（3 个）三单已支付里出现，共 6 个，金额 258 + 129 + 387 = 774。键盘在 101 已支付 1 个、104 已取消 1 个，只算已支付是 1 个、299 元。耳机 103 单 1 个 + 105 单 2 个 = 3 个，金额 499 + 998 = 1497。摄像头在脏数据单 107 里是已支付状态，照常计入——再次提醒，SQL 只按数据算，脏数据要靠业务治理。

易错点：

- 在 `WHERE` 里写 `o.status = 'paid'`：支架（状态 NULL）和只有取消记录的商品会被过滤掉，左连接退化成内连接（第 7 题）。
- 条件聚合忘了 `ELSE 0`，没卖过的商品显示 NULL。
- 排序并列时没加第二排序键：键盘、显示器、摄像头销量都是 1，不加 `p.id` 顺序不确定，分页时可能重复或漏行。

## 高级

### 7. ON 与 WHERE 在外连接下不等价

三条 SQL 的实际结果：

- A 返回 4 行：张三 101、张三 102、李四 103、赵六 105。王五、钱七、孙八全部消失。
- B 返回 7 行：张三 101、张三 102、李四 103、王五（订单列 NULL）、赵六 105、钱七（NULL）、孙八（NULL）。6 个客户全在，王五因为没有已支付订单，订单列补 NULL。
- C 返回 6 行：张三 101、张三 102、李四 103、赵六 105、钱七（NULL）、孙八（NULL）。钱七、孙八救回来了，王五还是不见了。

（1）为什么内连接等价、外连接不等价：执行顺序上，`ON` 在连接配对阶段执行，决定「右表的哪行能和左表配对」；左连接配对失败时补一行 NULL。`WHERE` 在连接全部完成之后执行，对结果集逐行过滤，NULL 行也照样被过滤。

- 内连接没有补 NULL 这一步，配对成功的行再过滤，和配对时就过滤，结果自然一样。
- 外连接里，A 的 `WHERE o.status = 'paid'` 把补 NULL 的行（钱七、孙八，状态为 NULL）和王五的取消单行一起过滤掉了。B 把条件放进 `ON`，只是让「已取消订单不能参与配对」，配不上就补 NULL，客户本人保留。

（2）A 退化成了内连接：`WHERE` 里对右表列写了 `= 'paid'` 这类排除 NULL 的条件，左连接补的 NULL 行全被滤掉，效果和内连接一模一样。这是外连接最经典的坑，代码里写着 `LEFT JOIN`，实际跑的是内连接。

（3）C 少了王五。C 的逻辑是「已支付的行保留，补 NULL 的行也保留」，钱七、孙八是补 NULL 行，救回来了；但王五在左连接阶段配上了他的取消单 104，那一行 `status = 'cancelled'`、`o.id` 不为 NULL，两个条件都不满足，被过滤。也就是说 C 只能救「完全没订单的人」，救不了「有订单但不符合条件的人」。B 才是正确写法：条件放 `ON`，王五的取消单不参与配对，他变成补 NULL 行保留下来。

（4）规则总结：

- 对右表（被补 NULL 的一侧）的过滤条件，放 `ON` 里（想保留左表全部行时）；放 `WHERE` 就会退化成内连接，除非你确实想退化。
- 对左表本身的过滤条件，放 `WHERE`（比如只看北京客户 `WHERE c.city = '北京'`），不影响外连接语义；放 `ON` 里左表行还是会保留、只是配不上订单，通常不是想要的。
- 一句话：`ON` 管配对，`WHERE` 管结果集过滤。写外连接时先问自己「这个条件是限制配对，还是限制最终显示」。

### 8. 全连接：MySQL 没有 FULL JOIN 怎么办

（a）MySQL 不支持 `FULL JOIN` / `FULL OUTER JOIN` 语法，直接写会报语法错误（ERROR 1064）。这是 MySQL 和 Oracle、PostgreSQL 的一个区别，面试常问。

（b）左连接 UNION 右连接模拟：

```sql
SELECT c.cname, o.id AS order_id, o.status, o.total_amount
FROM customer c
LEFT JOIN orders o ON o.customer_id = c.id
UNION
SELECT c.cname, o.id AS order_id, o.status, o.total_amount
FROM customer c
RIGHT JOIN orders o ON o.customer_id = c.id
ORDER BY order_id ASC;
```

预期结果：9 行。左连接 7 行（5 行配对成功 + 钱七、孙八补 NULL），右连接 7 行（5 行配对成功 + 106、107 补 NULL），其中配对成功的 5 行在两边完全相同，`UNION` 去重后只留一份，所以 7 + 7 − 5 = 9 行：张三 101、张三 102、李四 103、王五 104、赵六 105、钱七（订单 NULL）、孙八（订单 NULL）、106（客户 NULL）、107（客户 NULL）。

`UNION` 在这里的作用就是去重合并：它要求两边列数相同、类型兼容，并去掉完全重复的行。排序写在最后，对合并后的结果排序；注意 `UNION` 后的 `ORDER BY` 只能用第一条 select 的列名/别名。

（c）`UNION ALL` 版本：

```sql
SELECT c.cname, o.id AS order_id, o.status, o.total_amount
FROM customer c
LEFT JOIN orders o ON o.customer_id = c.id
UNION ALL
SELECT c.cname, o.id AS order_id, o.status, o.total_amount
FROM orders o
LEFT JOIN customer c ON c.id = o.customer_id
WHERE c.id IS NULL;
```

第二段只取「订单配不上客户」的孤儿行（106、107），和第一段没有重复，所以用 `UNION ALL` 不去重。好处：`UNION` 去重需要对全部行排序/哈希比较，数据量大时慢；`UNION ALL` 直接拼接，快。更重要的是正确性：（b）的 `UNION` 会误删真实重复行——比如某个客户有两张金额、状态、日期都相同的订单，如果 select 的列里没有订单号这种唯一列，两行长得一模一样，`UNION` 会把它们合并成一行，数据就少了。`UNION ALL` 写法不去重，不会误删。所以生产里模拟全连接，优先用这个版本。

（d）只要孤儿数据：左反连接 UNION ALL 右反连接。

```sql
SELECT c.cname, NULL AS order_id
FROM customer c
LEFT JOIN orders o ON o.customer_id = c.id
WHERE o.id IS NULL
UNION ALL
SELECT NULL AS cname, o.id AS order_id
FROM orders o
LEFT JOIN customer c ON c.id = o.customer_id
WHERE c.id IS NULL;
```

结果 4 行：钱七、孙八（没下单客户）+ 106、107（找不到客户的订单）。这种「两边对账找差异」的写法在数据核对、迁移校验里很常用。

易错点：

- `UNION` 两边列数不一致或顺序对错，报错或数据错位。
- 以为 `UNION` 和 `UNION ALL` 随便用：一个去重一个不去重，行数和性能都不同（Day11 细讲）。

### 9. 后端实战：客户消费报表两个 bug 一起排查

（a）同事的 SQL 实际返回 3 行：

| cname | total_spent |
|---|---|
| 张三 | 2413 |
| 李四 | 1256 |
| 赵六 | 998 |

- 没下单的钱七、孙八不见了，王五也不见了：`WHERE o.status = 'paid'` 把左连接补的 NULL 行和王五的取消单行全过滤了（第 7 题的 A），只剩有已支付订单的 3 个客户。
- 张三实际已支付总额 557 + 1299 = 1856，SQL 算出 2413，多了 557。原因是连接放大（Day08 第 7 题）：101 号订单有 2 条明细，连接 `order_item` 后 101 号订单变成 2 行，每行都带着 `total_amount = 557`，`SUM` 把 557 加了两次；102 号订单只有 1 条明细，加一次 1299。557 × 2 + 1299 = 2413。
- 李四 103 号订单有 2 条明细，628 被加两次 = 1256，正好翻倍。赵六 105 号订单只有 1 条明细，没有放大，998 正确。所以「金额偏高」的程度取决于每单的明细条数，不固定倍数，更难一眼看出来。

（b）两个 bug 的定位与修复：

- bug ① 对应第 7 题：右表过滤条件放 `WHERE` 使外连接退化。修法：`o.status = 'paid'` 移到 `ON` 里。
- bug ② 对应 Day08 第 7 题连接放大：连了一对多的明细表，又对订单金额求和。修法：这张报表只需要订单金额，根本不需要连 `order_item`，删掉那行连接。

改对的 SQL：

```sql
SELECT c.cname, COALESCE(SUM(o.total_amount), 0) AS total_spent
FROM customer c
LEFT JOIN orders o ON o.customer_id = c.id AND o.status = 'paid'
GROUP BY c.id, c.cname
ORDER BY c.id ASC;
```

预期结果 6 行：张三 1856、李四 628、王五 0、赵六 998、钱七 0、孙八 0。王五只有取消单，`ON` 里过滤后配不上，补 NULL，金额经 `COALESCE` 显示 0。

如果报表还要加「购买商品件数」：件数在明细表、金额在订单表，一起连就会放大金额。可选思路（子查询明天 Day10 学，今天先理解）：先把明细按订单聚合好（每单一件数汇总成一行），再拿聚合结果和订单连接，连接键在聚合后唯一，就不会放大；或者金额改用明细小计 `SUM(oi.qty * oi.unit_price)` 求和，粒度统一到明细行，但口径变成「明细金额合计」，如果订单有优惠券、运费，明细合计和订单实付会对不上，要先和业务确认口径。切忌用 `SUM(DISTINCT o.total_amount)` 糊弄：同一客户两张金额相同的订单会被去重少算（Day08 第 7 题讲过）。

另外注意口径问题：游客单 106 和脏数据单 107 不属于任何客户，这张按客户汇总的报表里它们不出现，报表总额会比订单表已支付总额少 387 + 399 = 786。对账时要先说清这个口径，不然财务会对不上。

（c）排查顺序（面试可直接套用）：

1. 先确认口径：算不算取消单、游客单归谁、金额用订单实付还是明细合计。口径不一致，数字永远对不上。
2. 数行数：连接前各表多少行、连接后多少行，行数异常膨胀就是连接放大或漏写连接条件。
3. 查连接键唯一性：被连接表里连接键是否唯一，一对多连接后对「一」那侧的金额求和必然放大。
4. 查过滤条件位置：外连接的右表条件有没有误放 `WHERE` 导致退化成内连接、该保留的行被丢。
5. 抽一个具体对象手算：挑一个客户把他的订单逐条列出来手算，和报表数字对比，定位差异来自哪一行。

易错点：只修一个 bug 就上线。两个 bug 叠加时，行数少了、金额还高，修完过滤条件后金额问题还在；改完要重新用手算数据验证全部 6 行。
