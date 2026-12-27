# Day04 参考答案：数据处理函数（字符串、数字）

- 日期：2026-12-26
- 对应题目：`../2026-12-26-day04-string-number-functions.md`
- 说明：每题含完整 SQL + 讲解 + 预期结果 + 易错点。先做完再看。

## 初级

### 1. 大小写转换 + 长度

```sql
SELECT id,
       UPPER(TRIM(ename))        AS clean_name,
       LOWER(job)                AS job_lower,
       LENGTH(TRIM(ename))       AS len_bytes,
       CHAR_LENGTH(TRIM(ename))  AS len_chars
FROM emp;
```

讲解：

- `TRIM(str)` 默认去掉首尾空格（只去空格，不去中间的）；`UPPER/LOWER` 转大小写，函数可以嵌套，先 `TRIM` 再 `UPPER`。
- `LENGTH` 返回**字节数**，`CHAR_LENGTH` 返回**字符数**。utf8mb4 下一个汉字占 3 字节，所以张三丰是 9 字节 / 3 字符，李四是 6 字节 / 2 字符；英文字母 1 字节 = 1 字符，两个值相同。

预期结果（12 行）：

| id | clean_name | job_lower | len_bytes | len_chars |
|---|---|---|---|---|
| 1 | SMITH | clerk | 5 | 5 |
| 2 | ALLEN | salesman | 5 | 5 |
| 3 | WARD | salesman | 4 | 4 |
| 4 | JONES | manager | 5 | 5 |
| 5 | 张三丰 | 开发工程师 | 9 | 3 |
| 6 | 李四 | 前端开发 | 6 | 2 |
| 7 | MILLER | clerk | 6 | 6 |
| 8 | BLAKE | manager | 5 | 5 |
| 9 | CLARK | manager | 5 | 5 |
| 10 | KING | president | 4 | 4 |
| 11 | TURNER | salesman | 6 | 6 |
| 12 | ADAMS | clerk | 5 | 5 |

易错点：

- 不先 `TRIM` 就量长度，id=1 的 `'  smith  '` 的 `LENGTH` 是 9 不是 5——脏数据会把长度也污染。
- 判断「姓名几个字」要用 `CHAR_LENGTH`，用 `LENGTH` 遇到中文立刻翻车。

### 2. substr / left / right 截取

```sql
SELECT id,
       TRIM(ename)                    AS clean_name,
       SUBSTR(TRIM(ename), 1, 3)      AS name_head,
       RIGHT(TRIM(ename), 2)          AS name_tail
FROM emp;
```

讲解：

- `SUBSTR(str, pos, len)`：从第 `pos` 个**字符**开始截 `len` 个字符，下标从 **1** 开始（和 Java/JS 的 0 不一样，这是前端转过来最容易错的点）。
- `LEFT(str, n)` 等价于 `SUBSTR(str, 1, n)`；`RIGHT(str, n)` 取最后 n 个字符。截取长度超过字符串本身时不报错，有多少给多少（如李四只有 2 个字，前 3 个字符就是「李四」）。

预期结果（12 行）：

| id | clean_name | name_head | name_tail |
|---|---|---|---|
| 1 | smith | smi | th |
| 2 | ALLEN | ALL | EN |
| 3 | ward | war | rd |
| 4 | Jones | Jon | es |
| 5 | 张三丰 | 张三丰 | 三丰 |
| 6 | 李四 | 李四 | 李四 |
| 7 | MILLER | MIL | ER |
| 8 | blake | bla | ke |
| 9 | CLARK | CLA | RK |
| 10 | king | kin | ng |
| 11 | Turner | Tur | er |
| 12 | aDaMs | aDa | Ms |

易错点：`SUBSTR` 还有负数下标用法（`SUBSTR(str, -2)` 表示从倒数第 2 个字符截到结尾），和 `RIGHT` 效果接近，知道即可。

### 3. round / truncate / ceil / floor

```sql
SELECT id, sal,
       ROUND(sal)       AS round0,
       ROUND(sal, 1)    AS round1,
       TRUNCATE(sal, 1) AS trunc1,
       CEIL(sal)        AS ceil_sal,
       FLOOR(sal)       AS floor_sal
FROM emp
WHERE id IN (1, 2, 3, 5);
```

讲解：

- `ROUND(x)` 四舍五入到整数；`ROUND(x, d)` 保留 d 位小数再四舍五入。
- `TRUNCATE(x, d)` 是**直接截断**，不看下一位大小：1600.49 截到 1 位小数是 1600.4，而 `ROUND(1600.49, 1)` 因为第 2 位是 9，进位成 1600.5——这就是两者在 id=2 的差别。
- `CEIL` 向上取整（往大里靠），`FLOOR` 向下取整（往小里靠），都返回整数。

预期结果（4 行）：

| id | sal | round0 | round1 | trunc1 | ceil_sal | floor_sal |
|---|---|---|---|---|---|---|
| 1 | 800.50 | 801 | 800.5 | 800.5 | 801 | 800 |
| 2 | 1600.49 | 1600 | 1600.5 | 1600.4 | 1601 | 1600 |
| 3 | 1250.50 | 1251 | 1250.5 | 1250.5 | 1251 | 1250 |
| 5 | 12345.67 | 12346 | 12345.7 | 12345.6 | 12346 | 12345 |

易错点：`ROUND` 的第二个参数可以是负数，如 `ROUND(12345.67, -2)` = 12300（四舍五入到百位），报表里常用。

## 中级

### 4. concat 与 concat_ws 的 NULL 坑

```sql
SELECT id,
       CONCAT(TRIM(ename), '-', LOWER(email))            AS label1,
       CONCAT_WS('-', TRIM(ename), LOWER(email), job)    AS label2
FROM emp
WHERE id IN (1, 5, 6);
```

讲解：

- `CONCAT` 只要**任意一个参数是 NULL，结果就是 NULL**（和算术运算里 NULL 参与运算结果为 NULL 是同一类规则）。
- `CONCAT_WS(sep, ...)` 第一个参数是分隔符，它会**跳过 NULL 参数**，剩下的照常拼接。所以 id=6 的 label2 是「李四-前端开发」，中间不会出现 `--` 双分隔符。
- 注意 `CONCAT_WS` 的分隔符本身如果是 NULL，结果也是 NULL。

预期结果（3 行）：

| id | label1 | label2 |
|---|---|---|
| 1 | smith-smith@example.com | smith-smith@example.com-clerk |
| 5 | 张三丰-zhangsanfeng@example.com | 张三丰-zhangsanfeng@example.com-开发工程师 |
| 6 | NULL | 李四-前端开发 |

易错点：拼展示字符串（姓名+邮箱、地址拼接）时优先想 `CONCAT_WS`，或者先把 NULL 处理掉（空处理函数是 Day05 的内容）；直接 `CONCAT` 拼带 NULL 的列，整列变 NULL 是经典事故。

### 5. 清洗电话 + 补零工号

```sql
SELECT LPAD(id, 4, '0')                                AS emp_no,
       TRIM(ename)                                     AS clean_name,
       REPLACE(REPLACE(phone, '-', ''), ' ', '')       AS clean_phone,
       CHAR_LENGTH(REPLACE(REPLACE(phone, '-', ''), ' ', '')) AS phone_len
FROM emp;
```

讲解：

- `LPAD(str, len, pad)` 在左侧补齐到 len 位：`LPAD(1, 4, '0')` = `'0001'`。对应的 `RPAD` 是右侧补。工号、订单号补零展示常用。
- `REPLACE(str, from, to)` 把所有出现的 from 换成 to；去两种分隔符就套两层。表达式要在 `phone_len` 里再写一遍，是因为同一层 `SELECT` 里不能引用刚起的别名做计算（别名只能在 `ORDER BY` 里用，Day03 第 6 题讲过）。

预期结果（12 行，phone_len 全部为 11）：

| emp_no | clean_name | clean_phone | phone_len |
|---|---|---|---|
| 0001 | smith | 13800001111 | 11 |
| 0002 | ALLEN | 13900002222 | 11 |
| 0003 | ward | 13700003333 | 11 |
| 0004 | Jones | 13600004444 | 11 |
| 0005 | 张三丰 | 13500005555 | 11 |
| 0006 | 李四 | 13400006666 | 11 |
| 0007 | MILLER | 13300007777 | 11 |
| 0008 | blake | 13200008888 | 11 |
| 0009 | CLARK | 13100009999 | 11 |
| 0010 | king | 13000000000 | 11 |
| 0011 | Turner | 19900001111 | 11 |
| 0012 | aDaMs | 19800002222 | 11 |

易错点：分隔符种类越多，`REPLACE` 嵌套越深、越容易漏。根治办法是**入库时就清洗规范化**（只存纯数字），查询时清洗只是补救——这和第 9 题是同一个道理。

### 6. 佣金率 + mod / sign

```sql
SELECT id,
       TRIM(ename)                    AS clean_name,
       sal,
       comm,
       ROUND(comm / sal * 100, 2)     AS comm_rate,
       MOD(id, 2)                     AS id_mod,
       SIGN(comm)                     AS comm_sign
FROM emp
WHERE deptno = 30;
```

讲解：

- 佣金率 = `comm / sal * 100`，再 `ROUND(..., 2)` 保留 2 位。MySQL 里 `/` 是真除法（不会像 Java 整数除法那样截断），`300 / 1600.49` 直接得到小数。
- `MOD(a, b)` 是取余，等价于 `a % b`；`MOD(id, 2)` 判断奇偶。
- `SIGN(x)`：正数返回 1，0 返回 0，负数返回 -1，**NULL 返回 NULL**。
- id=8 的 comm 是 NULL，所以 `comm / sal * 100` 整个表达式为 NULL，`ROUND(NULL, 2)` 还是 NULL——不是 0。id=11 的 comm 是真实的 0.00，佣金率是 0.00、sign 是 0，和 NULL 明确区分。

预期结果（4 行）：

| id | clean_name | sal | comm | comm_rate | id_mod | comm_sign |
|---|---|---|---|---|---|---|
| 2 | ALLEN | 1600.49 | 300.00 | 18.74 | 0 | 1 |
| 3 | ward | 1250.50 | 500.25 | 40.00 | 1 | 1 |
| 8 | blake | 2850.75 | NULL | NULL | 0 | NULL |
| 11 | Turner | 1500.00 | 0.00 | 0.00 | 1 | 0 |

易错点：

- 想把「没佣金」显示成 0，要用 Day05 的空处理函数，不要指望计算自动变 0。
- 除数可能为 0 时 `x / 0` 在 MySQL 里返回 NULL（并给警告），不报错——排查数据时别被这个 NULL 骗了。

## 高级

### 7. length 与 char_length、substr 按字符还是字节

预期结果（1 行）：a=9，b=3，c=5，d=3，e='开发'，f='ab'。

讲解：

- `LENGTH` 数**字节**，`CHAR_LENGTH` 数**字符**。utf8mb4 下汉字 3 字节：'张三丰' 是 9 字节 / 3 字符；'a张b' 是 1+3+1=5 字节 / 3 字符。
- `SUBSTR` 按**字符**截：'前端开发工程师' 第 3 个字符起截 2 个是「开发」；emoji 😀 在 utf8mb4 里是 1 个字符，所以 `SUBSTR('😀abc', 2, 2)` 从 a 开始截 2 个得到 'ab'。
- `VARCHAR(20)` 的 20 是**字符数**，不是字节数——能存 20 个汉字（占 60 字节）。

追问答案：存 emoji 必须用 **utf8mb4**。MySQL 的 `utf8` 是阉割版（实际是 utf8mb3），每个字符最多 3 字节，存不下 4 字节的 emoji 和部分生僻字，插入会报错或被截断；utf8mb4 才是完整的 UTF-8。新建库表一律 utf8mb4。

易错点：前端 JS 里 `'😀'.length` 是 2（UTF-16 码元），MySQL `CHAR_LENGTH('😀')` 是 1、`LENGTH('😀')` 是 4——三边口径都不同，做长度校验时前后端要对齐口径。

### 8. round 的「.5」与 format 陷阱

预期结果（1 行）：a=3，b=-3，c=123.46，d=-1，e=-1，f=-2，g='12,345.67'。

讲解：

- `ROUND(2.5)` = 3，`ROUND(-2.5)` = **-3**：MySQL 对精确数（DECIMAL）的四舍五入是「.5 往远离 0 的方向进」，不是往正方向进。
- `ROUND(123.455, 2)` = 123.46：字面量 123.455 在 MySQL 里是精确的 DECIMAL，能准确表示，.005 正常进位。
- `TRUNCATE(-1.99, 0)` = -1：截断是直接砍掉小数部分（往 0 靠），不是向下取整。
- `CEIL(-1.1)` = -1（往大靠），`FLOOR(-1.1)` = -2（往小靠）——负数时最容易把 ceil/floor 记反，记住数轴方向即可。
- `FORMAT(12345.67, 2)` = '12,345.67'：带千分位逗号，返回的是**字符串**。

追问答案：

1. 金额用 `DECIMAL` 是因为它是精确十进制存储，0.1 就是 0.1；`FLOAT/DOUBLE` 是二进制浮点，123.455 存进去可能是 123.45499999…，`ROUND` 后就变成 123.45，差一分钱。c 能得到 123.46 正是因为字面量按 DECIMAL 精确处理。
2. `FORMAT` 返回字符串，拿它排序是按字符串字典序排：'9,000.00' 会排在 '12,345.67' 前面（'9' > '1'）。格式化只用于**展示**，排序、计算必须用原始数字列。

易错点：报表导出时把 `FORMAT` 的结果当数字再求和、排序，是财务对不上账的常见来源。

### 9. 脏数据排查 + 函数套在列上为什么慢

（a）参考 SQL：

```sql
SELECT id, ename, email
FROM emp
WHERE LENGTH(ename) <> LENGTH(TRIM(ename))
   OR BINARY email <> BINARY LOWER(email);
```

预期结果（2 行）：id=1（姓名带首尾空格、邮箱含大写）、id=7（姓名带前导空格）。

讲解两个坑：

- `ename <> TRIM(ename)` 查不全：MySQL 默认排序规则是 PAD SPACE 的，字符串比较时**尾部空格被忽略**，`'smith  ' = 'smith'` 为真，所以尾空格脏数据漏检。改用长度比较 `LENGTH(ename) <> LENGTH(TRIM(ename))`，首尾空格都抓得住。
- `email <> LOWER(email)` 查不出来：默认排序规则不区分大小写（`_ci` 结尾），`'Smith@Example.COM' = 'smith@example.com'` 为真。加 `BINARY` 强制按字节比较，大小写差异立刻显形。email 为 NULL 的 id=6，`BINARY NULL <> ...` 结果是 NULL，`WHERE` 不保留——正确，它没有邮箱，不算「邮箱含大写」的脏数据。

（b）为什么慢、怎么改：

- `WHERE LOWER(TRIM(ename)) = 'smith'` 要求对**每一行**先算函数再比较。即使 ename 上有索引（Day18 会讲），索引里存的是原始值，套了函数后没法直接用索引定位，基本只能全表扫描逐行计算，表越大越慢。
- 正确方向是让数据本身干净、查询保持简单：入库时就 `TRIM` + 统一大小写规范化（邮箱统一存小写），查询直接 `WHERE email = 'smith@example.com'`；或者额外维护一列规范化值（如 `email_lower`，可以用生成列）并在那列上建索引/唯一约束。函数清洗适合一次性修数据，不适合每次查询都做。

易错点：这类「结果对但慢」的写法在小表上毫无感觉，上线数据量大了才爆。看到 `WHERE 函数(列) = 值` 就要警觉。
