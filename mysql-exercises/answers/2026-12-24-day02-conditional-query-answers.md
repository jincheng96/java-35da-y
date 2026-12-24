# Day02 参考答案：条件查询

> 先做完题目再看。答案按「SQL + 讲解 + 预期结果 + 易错点」写。
> 本套数据是电商订单表 `orders`，共 14 行（id 1~14）。下面预期结果用 id 列表核对最方便。

## 初级

### 1. 比较 + AND

```sql
SELECT id, buyer, product, amount, status
FROM orders
WHERE amount > 200 AND status = '已支付';
```

预期结果：3 行，id 为 1（无线机械键盘 300.00）、6（空气炸锅 899.00）、11（降噪耳机 1299.00）。
讲解：`WHERE` 后面跟条件表达式，只保留条件为 TRUE 的行。`AND` 表示两个条件必须同时成立。注意 id=7 金额 1999 但状态是「已取消」，id=12 金额 399 但状态是「待支付」，都被第二个条件挡掉——这正是 `AND` 的作用。
易错点：字符串条件要用单引号 `'已支付'`，写成双引号在默认模式下也可能被当字符串，但标准写法是单引号；数值条件不要加引号（加了会触发隐式转换，见第 9 题）。`>` 是严格大于，金额正好等于 200 的不会进来；要包含边界用 `>=`。

### 2. IN + 不等于

```sql
SELECT id, product, category, status
FROM orders
WHERE category IN ('数码', '图书') AND status <> '已取消';
-- 不等于的另一种写法：status != '已取消'，两者完全等价
```

预期结果：7 行，id 为 1、3、4、5、8、9、11。
讲解：`category IN ('数码', '图书')` 等价于 `category = '数码' OR category = '图书'`，值越多 `IN` 越简洁，也是实际开发里最常用的写法（比如 Java 里拼一串 id 查 `WHERE id IN (...)`）。数码/图书共 8 行，其中 id=14（三国演义）状态是「已取消」，被 `<>` 条件排除。
易错点：`IN` 后面是括号包住的值列表，字符串每个都要加单引号；`IN` 里只有一个值也合法。`<>` 是标准 SQL 写法，`!=` 是 MySQL 也支持的写法，项目里统一一种即可。另外注意：如果 `category` 本身是 NULL，`IN` 判断结果是 UNKNOWN，这行不会被查出来（本表 category 没有 NULL，先记住这个结论，第 7 题展开）。

### 3. LIKE 与下划线

```sql
SELECT id, buyer, product
FROM orders
WHERE buyer LIKE '张__';
```

预期结果：3 行，id 为 1（张小明）、4（张小明）、13（张三丰）。
讲解：`LIKE` 做模糊匹配，两个通配符：`%` 匹配任意多个字符（包括 0 个），`_` 匹配恰好一个字符。「张 + 两个任意字」就是 `'张__'`（张后面两个下划线）。如果写成 `'张%'`，则所有姓张的都会进来，包括两字名和四字名——这题数据里恰好都是三字名，结果看起来一样，但语义不对，换一批数据就露馅。
易错点：在 utf8mb4 下，一个汉字是一个字符，`_` 匹配一个汉字没问题；不要按字节数去数下划线。还有一个常见误会：`LIKE` 不带通配符时近似等于 `=`，但它会受排序规则（collation）影响、且末尾空格处理不同，精确匹配就老老实实写 `=`。

## 中级

### 4. BETWEEN 边界

```sql
SELECT id, product, amount
FROM orders
WHERE amount BETWEEN 100 AND 300;
```

预期结果：4 行，id 为 1（300.00）、5（128.00）、10（199.00）、13（159.00）。
讲解：`BETWEEN 100 AND 300` 等价于 `amount >= 100 AND amount <= 300`，两端都包含。所以金额正好 300.00 的 id=1 在结果里；id=2 的 99.00 差一点被排除。`NOT BETWEEN 100 AND 300` 等价于 `amount < 100 OR amount > 300`，即落在区间之外。
易错点：第一，小值必须写在前面，`BETWEEN 300 AND 100` 不报错但查不到任何行（因为它等价于 `>= 300 AND <= 100`，永远不成立），这是个静默的坑。第二，`BETWEEN` 里的 `AND` 是它自己语法的一部分，不要和后面再接的 `AND` 条件搞混，复杂时加括号。第三，日期字段用 `BETWEEN` 要小心时间部分，见第 9 题。

### 5. AND / OR 优先级与括号

```sql
-- 正确版：括号把 OR 的两项绑在一起
SELECT id, product, category, amount, status
FROM orders
WHERE (category = '数码' OR category = '家电')
  AND amount < 500
  AND status = '已支付';
```

预期结果（正确版）：2 行，id 为 1（无线机械键盘）、3（USB_C数据线）。
去掉括号的版本会查出 5 行：id 为 1、3、4、9、11，多出 4、9、11。
讲解：`AND` 的优先级高于 `OR`。去掉括号后，条件被理解成 `category = '数码' OR (category = '家电' AND amount < 500 AND status = '已支付')`，也就是「只要是数码就全进来」——于是待支付的 id=4、已退款的 id=9、金额 1299 的 id=11 全部漏进来，金额和状态条件只对家电那一支生效。
易错点：只要 `AND` 和 `OR` 混用，就把 `OR` 的部分用括号括起来，不要靠记优先级——可读性差且极易写错，这是实际项目里查出「多查了数据」类 bug 的头号原因。面试也常问这个优先级：`NOT` > `AND` > `OR`。

### 6. IS NULL 与「不等于」的坑

```sql
-- (a) 没用优惠券
SELECT id, product, coupon
FROM orders
WHERE coupon IS NULL;

-- (b) 正确版：优惠券不是 20 元（含没用券的）
SELECT id, product, coupon
FROM orders
WHERE coupon IS NULL OR coupon <> 20;
```

预期结果：(a) 6 行，id 为 2、4、7、8、12、13。(b) 正确版 13 行，即除 id=1（coupon 正好 20.00）外的全部。
讲解：NULL 表示「未知」，和任何值比较（`=、<>、>、<`）结果都是 UNKNOWN（不是 TRUE 也不是 FALSE），`WHERE` 只保留 TRUE，所以这些行被默默过滤掉。因此 `coupon = NULL` 永远查不到任何行，必须用 `IS NULL`；同理「不是 NULL」用 `IS NOT NULL`。而 `coupon <> 20` 只能查到 7 行（coupon 有值且不等于 20 的：3、5、6、9、10、11、14），没用券的 6 行因为 `NULL <> 20` 是 UNKNOWN 被漏掉——这就是题目里那个写法的 bug。修正就是把 NULL 的情况单独用 `OR coupon IS NULL` 补回来。注意 id=9 的 coupon 是 0.00（用了 0 元券），它不是 NULL，所以不在 (a) 的结果里，但在 (b) 里。
易错点：第一，永远不要写 `= NULL` 或 `<> NULL`。第二，凡是写 `<>`、`NOT IN`、`NOT LIKE` 这类否定条件，先想一想该字段有没有 NULL，有的话结果会不会少行——这是条件查询最高频的坑，和 Day01 的「NULL 参与运算得 NULL」是同一套三值逻辑（TRUE / FALSE / UNKNOWN）。第三，MySQL 有个 NULL 安全等于运算符 `<=>`，`coupon <=> NULL` 等价于 `IS NULL`，面试可能会提，日常写 `IS NULL` 更清楚。

## 高级

### 7. NOT IN 里混入 NULL

```sql
-- (a)
SELECT id, product, category
FROM orders
WHERE category NOT IN ('服饰', '图书');
```

预期结果：(a) 8 行，id 为 1、3、4、6、7、9、11、12（全部数码 + 家电）。
(b) `category NOT IN ('服饰', '图书', NULL)` 查出 0 行。
讲解：`x NOT IN (a, b, c)` 本质展开为 `x <> a AND x <> b AND x <> c`。混入 NULL 后，第三项 `category <> NULL` 永远是 UNKNOWN；`TRUE AND UNKNOWN = UNKNOWN`，`WHERE` 只保留 TRUE，所以一行都出不来。哪怕 category 是「数码」，明明不等于服饰和图书，也会被 UNKNOWN 拖死。
易错点 / 面试追问：这个坑在实际开发里最常见的形态是子查询版——`WHERE id NOT IN (SELECT user_id FROM blacklist)`，如果子查询结果里混进一个 NULL，整条查询直接返回空集且不报错，排查时非常隐蔽（子查询是 Day10 的内容，先记住结论）。防御办法：子查询里加 `WHERE user_id IS NOT NULL`，或改用 `NOT EXISTS`。同理 `IN` 里混 NULL 不会全军覆没（`TRUE OR UNKNOWN = TRUE`），只是 NULL 那一项永远匹配不上，危害小得多——`IN` 与 `NOT IN` 对 NULL 的敏感度完全不对称，这一点面试很爱问。

### 8. LIKE 匹配字面量 % 和 _

```sql
-- (a) 商品名里真正包含 % 字符
SELECT id, product FROM orders WHERE product LIKE '%!%%' ESCAPE '!';

-- (b) 商品名里真正包含 _ 字符
SELECT id, product FROM orders WHERE product LIKE '%!_%' ESCAPE '!';

-- (c) 以 iphone（小写）开头
SELECT id, product FROM orders WHERE product LIKE 'iphone%';
```

预期结果：(a) 1 行，id=2（100%纯棉T恤）。(b) 1 行，id=3（USB_C数据线）。(c) 1 行，能查到 id=4（iPhone手机壳）。
讲解：`%` 和 `_` 在 `LIKE` 里是通配符，想匹配它们本身必须转义。`ESCAPE '!'` 把 `!` 指定为转义符，于是 `!%` 表示字面量 `%`、`!_` 表示字面量 `_`，两端的 `%` 仍是通配符。MySQL 默认转义符是反斜杠，也可以写 `LIKE '%\%%'`、`LIKE '%\_%'`，但反斜杠在字符串里本身还有一层转义、又受 `sql_mode` 里 `NO_BACKSLASH_ESCAPES` 影响，写 `ESCAPE` 更明确、跨数据库也通用。(c) 能查到是因为默认排序规则（如 `utf8mb4_0900_ai_ci` / `utf8mb4_general_ci`，后缀 `_ci` 表示 case-insensitive，不区分大小写），`=` 和 `LIKE` 的字符串比较都受它影响；想要严格区分大小写，要用 `_bin` 排序规则或 `BINARY` 关键字。
易错点：如果直接写 `product LIKE '%%%'`，等于匹配所有非 NULL 商品名，14 行全回来；写 `'%_%'` 等于匹配所有至少一个字符的商品名，也是全表——两个都是「看起来在查、其实没过滤」的静默错误。用户输入拼进 `LIKE` 时（比如搜索框关键词），也要先转义其中的 `%`、`_`，否则用户输入 `%` 就能把全表搜出来。

### 9. 日期范围与隐式转换排查

```sql
-- (a) 正确版：左闭右开
SELECT id, buyer, product, created_at
FROM orders
WHERE status = '已支付'
  AND created_at >= '2026-12-07'
  AND created_at <  '2026-12-08';
```

预期结果：(a) 正确版 1 行，id=8（周九，2026-12-07 23:59:00）。原写法查不到 id=8，结果 0 行。
讲解（a）：`created_at` 是 DATETIME，字符串 `'2026-12-07'` 被理解为 `2026-12-07 00:00:00` 这个瞬间。原写法 `BETWEEN '2026-12-07' AND '2026-12-07'` 等价于「等于 12-07 零点整」，当天任何带时间的订单都不在范围内。正确做法是左闭右开：`>= 当天零点 AND < 次日零点`，这样不管时间精度到秒还是毫秒都不会漏。写成 `<= '2026-12-07 23:59:59'` 也能过这道题，但如果字段有毫秒（DATETIME(3)），23:59:59.500 就会被漏掉，所以左闭右开是标准答案。顺带注意 id=7 也是 12-07 下单，但状态是「已取消」，被状态条件排除。
预期结果（b）：三条分别查出 id=1、id=1、id=1。
讲解（b）：数值列和字符串比较时，MySQL 会把字符串隐式转换成数值再比。`'300'` 转成 300，匹配 id=1。`'300元'` 转换时取开头的数字部分，得到 300（同时产生一个 warning），照样匹配 id=1。`id = '1abc'` 同理，`'1abc'` 转成 1，匹配 id=1。也就是说这类写法「不报错、能查到」，但依赖的是 MySQL 的宽容转换，换个数据库可能直接报错，排查数据问题时也容易被误导（比如本该查不到的值查到了）。
易错点：第一，条件值的类型要和列类型一致，Java 里用 MyBatis 传参时别把数值参数传成字符串。第二，反过来「字符串列 = 数值」更危险：`WHERE order_no = 20261201` 会把每一行的 order_no 转成数值再比（`'ORD20261201'` 开头不是数字，转成 0），结果查不到且列上的索引也用不上（索引是 Day18 的内容，先记住「类型不一致会让索引失效」这个结论）。第三，日期范围一律左闭右开，不要用 `BETWEEN 日期 AND 日期` 查 DATETIME 列。
