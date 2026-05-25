# SQL 零基础入门笔记

> 这本笔记是为完全没接触过 SQL 的初学者写的。每一个概念、每一个关键字、每一行代码都会有详细的文字解释，帮助你理解 SQL 到底在干什么，而不只是记住语法。
>
> 我们使用的练习数据库叫 CSU2404，里面有三张表：**S**（学生信息表）、**C**（课程信息表）、**SC**（选课记录表）。下面的内容围绕这三张表展开。

---

## 一、先认识我们要操作的三张表

在写任何 SQL 语句之前，你需要先搞清楚每张表里存了什么数据、每一列是什么意思。这就像你到一个陌生仓库找东西，第一步是搞清楚仓库里有什么货架、每个货架上摆了什么东西。

### S 表 — 学生信息表

这张表存放的是所有学生的基本信息。你可以把它想像成一个 Excel 表格，每一行代表一个学生，每一列代表学生的某个属性。

表中的列（或者说字段）包括：

| 列名 | 含义 | 补充说明 |
|------|------|----------|
| Sno | 学号 | 10 位字符，比如 8209240401。这是每个学生独一无二的编号，在数据库里叫做「主键」，通过学号可以唯一确定一个学生 |
| Sname | 姓名 | 可变长度字符串，最长 20 个字符，用来存中文姓名 |
| Sex | 性别 | 固定 2 个字符，取值是「男」或「女」 |
| Sage | 年龄 | 整数类型，直接存数字 |
| Sdept | 所在系（专业） | 可变长度字符串，比如「计算机科学与技术」「软件工程」等 |

这张表目前有 31 条记录，其中 30 条是我们通过 CSV 文件导入的，最后 1 条是手动添加的。

### C 表 — 课程信息表

这张表存放的是所有课程的信息。每一行代表一门课。

| 列名 | 含义 | 补充说明 |
|------|------|----------|
| Cno | 课程编号 | 4 位字符，比如 C001、C002。也是主键，每门课的编号唯一 |
| Cname | 课程名称 | 比如「数据库原理」「高等数学」 |
| Cpno | 先修课号 | 学这门课之前必须先修完哪门课。比如 C003「数据结构」需要先修 C001「数据库原理」。如果这个字段是 NULL，表示没有先修课要求 |
| Ccredit | 学分数 | 这门课值几个学分，数字越小意味着学时越短 |

目前有 7 门课程。

### SC 表 — 选课记录表

这张表是 S 表和 C 表之间的桥梁。它记录了「哪个学生选了哪门课，考了多少分」。每一行代表一个学生的一门选课记录。如果一个学生选了 3 门课，那 SC 表里他就有 3 行。

| 列名 | 含义 | 补充说明 |
|------|------|----------|
| Sno | 学号 | 指向 S 表，表示是哪个学生 |
| Cno | 课程号 | 指向 C 表，表示选了哪门课 |
| Grade | 成绩 | 整数，0-100 分 |

重要的是理解 Sno 和 Cno 两列合在一起构成复合主键，意思是同一个学生不能重复选同一门课（但可以选多门不同的课）。

目前有 68 条选课记录（随机生成的）。

---

## 二、最基本的查询：看一眼表里有什么

学习 SQL 的第一步不是写复杂查询，而是学会「看」。你总得先知道表里有啥数据，才好决定怎么查。

### 2.1 SELECT * — 看全部

```sql
SELECT * FROM S;
```

这条语句到底在做什么？我们可以把它拆成三个关键词来理解：

- **SELECT**：英文原意是「选择」。在这里的意思是「我要把某些数据查出来显示」。SELECT 后面跟的是你想看哪些列，`*` 是一个通配符，表示「所有列」。
- **FROM**：英文原意是「来自」。后面跟表名，告诉数据库去哪张表里找数据。
- 连起来读：**从 S 表里把所有列查出来给我看。**

执行后你会看到 S 表的全部 31 行、全部 5 列数据。

### 2.2 只看某几列

大多数时候你不需要看全部列，可能只需要看学号和姓名。这时候把 `*` 换成具体的列名：

```sql
SELECT Sno, Sname FROM S;
```

多个列名之间用逗号隔开，顺序就是你想要的显示顺序。比如你写 `SELECT Sname, Sno FROM S;`，显示时姓名会在学号左边。

---

## 三、按条件过滤：WHERE 子句

实际应用中你几乎不可能每次都查全部数据，大多数情况是「查某个系的学生」「查年龄大于 20 的人」这种带条件的查询。WHERE 就是用来加条件的。

### 3.1 精确匹配 =

```sql
SELECT * FROM S WHERE Sdept = '计算机科学与技术';
```

这条语句的执行过程是这样的：MySQL 首先把 S 表的 31 行数据从头到尾扫一遍，每读一行就拿它的 Sdept 值和 `'计算机科学与技术'` 做比较，相等的就保留，不相等的就跳过。扫完 31 行后，剩下符合条件的几行才被返回给你。

WHERE 后面跟的是一个判断条件，只有条件成立（结果为真）的行才会出现在最终结果里。

几个要点：
- 字符串值必须用单引号 `' '` 包起来，不能用双引号。
- `=` 在 SQL 里不是赋值，而是「是否相等」。
- 表里的列名不需要加引号，只有字面值才加引号。

### 3.2 常用比较运算符

SQL 提供了丰富的比较运算，以下是常用的：

| 运算符 | 含义 | 举例 | 举例的意思是 |
|--------|------|------|-------------|
| = | 等于 | `Sex = '男'` | 性别是男的 |
| < 或 > | 小于 / 大于 | `Sage > 20` | 年龄大于 20 |
| <= 或 >= | 不小于 / 不大于 | `Sage >= 18` | 年龄大于等于 18 |
| <> 或 != | 不等于 | `Sex <> '男'` | 性别不是男的 |
| BETWEEN x AND y | 在 x 到 y 之间（包含两端） | `Sage BETWEEN 19 AND 21` | 年龄在 19、20、21 之间 |
| IN (值1, 值2, ...) | 在给定的列表里 | `Sdept IN ('软件工程', '人工智能')` | 专业是这两个之一 |
| LIKE | 模糊匹配 | `Sname LIKE '王%'` | 姓王，% 是通配符，代表后面跟什么都行 |
| IS NULL | 字段为空 | `Cpno IS NULL` | 先修课号为空，没有先修课要求 |

### 3.3 特别强调：NULL 的判断必须用 IS NULL

很多初学者会写 `WHERE Cpno = NULL`，这是错误的。NULL 在数据库里是一个特殊值，表示「不知道」「不存在」，它不等于任何东西，甚至不等于另一个 NULL。所以判断一个字段是不是 NULL，必须写 `IS NULL` 或 `IS NOT NULL`。

例子：查询没有先修课要求的课程：

```sql
SELECT Cname, Ccredit FROM C WHERE Cpno IS NULL;
```

### 3.4 用 AND 和 OR 组合多个条件

单一条件往往不够精确，你可能需要「CS 系里年龄不在 19 到 21 之间的学生」。这时用 AND 或 OR 把多个条件串起来：

```sql
SELECT Sno, Sname
FROM S
WHERE Sdept = '计算机科学与技术'
  AND Sage NOT BETWEEN 19 AND 21;
```

- **AND**：两个条件必须同时满足，缺一不可。筛选结果是更少的行。
- **OR**：两个条件满足任意一个就行。筛选结果是更多的行。
- **NOT**：对条件取反。`NOT BETWEEN` 就是「不在这个范围内」。

你可以把 WHERE 条件想像成一个筛子，AND 让筛孔更细（条件更严格），OR 让筛孔更粗（条件更宽松）。

---

## 四、聚合函数与分组统计

前面的查询都是一行一行地显示原始数据。但很多时候我们需要对数据做统计：「多少人」「平均多少」「最大多少」。这就要用到聚合函数和分组。

### 4.1 COUNT — 数数有几行

```sql
-- CS 系有多少学生？
SELECT COUNT(*) FROM S WHERE Sdept = '计算机科学与技术';
```

COUNT 是最常用的聚合函数。它的工作方式是：把 WHERE 过滤后的所有行挨个数一遍，每数到一行就加一，最后返回总数。

COUNT 有三种常见用法：

```sql
COUNT(*)              -- 数行数，每行都算，不管有没有 NULL
COUNT(列名)           -- 数值数，但这列的值如果是 NULL 就跳过不算
COUNT(DISTINCT 列名)  -- 先去掉重复值，再数有几个不同的值
```

为什么要区分 `COUNT(*)` 和 `COUNT(列名)`？看这个例子：如果 SC 表里有个学生没选课，LEFT JOIN 后他那行的 SC.Cno 是 NULL。用 `COUNT(*)` 会计成 1 行（错了），用 `COUNT(SC.Cno)` 才会得到 0（正确）。后面讲 LEFT JOIN 的时候会再提到。

### 4.2 GROUP BY — 分组

GROUP BY 的意思是「把相同的归到一组」，然后对每组单独做统计。

举个例子：「统计各系的学生人数」——这句话里，「各系」意味着要把同一个系的学生归到一起，「人数」意味着对每组用 COUNT。

```sql
SELECT Sdept, COUNT(*) AS 人数
FROM S
GROUP BY Sdept;
```

这条语句的执行逻辑是这样的：

1. MySQL 读取 S 表的 31 行数据
2. 按 Sdept 列的值分组：所有「软件工程」的行捆在一起，所有「数据科学」的行捆在一起，以此类推
3. 对每一组分别执行 `COUNT(*)`，数出该组有几行
4. 每组输出一行，包含组名（Sdept）和统计结果（人数）

可以把 GROUP BY 想像成「用 Sdept 列的值做标签，把相同的标签的纸条捆在一起，然后对每捆单独处理」。

### 4.3 分组后排序 — ORDER BY

分组出来的结果是乱序的（或者说顺序是数据库内部决定的，不可预测）。你需要用 ORDER BY 来指定排序规则：

```sql
SELECT Sdept, COUNT(*) AS 人数
FROM S
GROUP BY Sdept
ORDER BY 人数 ASC;
```

- `ORDER BY 人数` 意思是按照「人数」这一列的值来排序
- `ASC` (ascending / 升序) 意思是小的排前面、大的排后面（1、2、3...）
- `DESC` (descending / 降序) 意思是大的排前面、小的排后面（3、2、1...）
- 如果不写 ASC 或 DESC，默认是 ASC

### 4.4 其他聚合函数

除了 COUNT，还有几个常用的：

```sql
AVG(Sage)    -- 平均值：把所有行的 Sage 值加起来再除以行数
MAX(Sage)    -- 最大值：找出该列最大的那个值
MIN(Sage)    -- 最小值：找出该列最小的那个值
SUM(Ccredit) -- 总和：把所有行的 Ccredit 值加在一起
```

例子——各系平均年龄，从大到小排列：

```sql
SELECT Sdept, AVG(Sage) AS 平均年龄
FROM S
GROUP BY Sdept
ORDER BY 平均年龄 DESC;
```

### 4.5 SELECT 里的列名规则（容易犯错）

当你使用 GROUP BY 时，SELECT 后面能写的列是有限制的：**要么是 GROUP BY 后面的列，要么是聚合函数的结果**。如果你写了一个既不在 GROUP BY 里、也不是聚合函数的列，MySQL 不知道要显示该组的哪个值（因为组里可能有多行，每行该列的值都不一样），就会报错或者返回不可预知的结果。

---

## 五、分组后过滤：HAVING

WHERE 和 HAVING 都用来过滤，但作用时机完全不同。这是初学者最容易混淆的概念之一。

### 5.1 WHERE vs HAVING 的本质区别

```
SQL 语句的执行顺序：
FROM → JOIN → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT
```

从上面可以看到，WHERE 在 GROUP BY 之前执行，HAVING 在 GROUP BY 之后执行。这意味着：

- **WHERE** 过滤的是原始行（分组之前的数据）。这时候还没有分组，聚合函数（AVG、COUNT 等）根本不存在。
- **HAVING** 过滤的是分组结果（分组之后的数据）。这时候聚合值已经算出来了，你可以根据聚合结果做判断。

### 5.2 什么时候用 HAVING

任何涉及聚合函数的过滤条件都必须放在 HAVING 里：

```sql
-- ✅ 正确：用 HAVING，因为 AVG 是分组后才算出来的
SELECT Sno, AVG(Grade) AS 平均分
FROM SC
GROUP BY Sno
HAVING AVG(Grade) > 85;
```

```sql
-- ❌ 错误：用 WHERE，因为 WHERE 执行时 AVG 还没算出来
SELECT Sno, AVG(Grade)
FROM SC
WHERE AVG(Grade) > 85
GROUP BY Sno;
```

对比记忆：
- `WHERE Sdept = '计算机科学与技术'` —— 这是普通列，用 WHERE，分组前筛
- `HAVING COUNT(*) > 3` —— 这是聚合值，用 HAVING，分组后筛

---

## 六、子查询：查询里面套查询

有些问题不能一查询解决，需要分两步甚至多步。比如「找出 CS 系年龄最大的学生」，你需要先知道最大年龄是多少，再去找谁是那个年龄。子查询就是让这两步变成一步。

### 6.1 什么是子查询

把一个 SELECT 语句放到另一个 SELECT 语句的括号里，这个括号里的查询就叫子查询。数据库会先执行括号里的子查询，把子查询的结果当作外层查询的输入，再执行外层查询。

### 6.2 找出 CS 系年龄最大的学生

思路是：第一步算出 CS 系最大年龄是多少，第二步找出 CS 系里年龄等于那个值的人。

```sql
SELECT Sno, Sname
FROM S
WHERE Sdept = '计算机科学与技术'
  AND Sage = (SELECT MAX(Sage) FROM S WHERE Sdept = '计算机科学与技术');
```

执行过程：
1. 数据库先执行括号里的 `SELECT MAX(Sage) FROM S WHERE Sdept = '计算机科学与技术'`，假设 CS 系最高年龄是 24
2. 然后用 24 替换子查询的位置，外层查询变成 `WHERE Sdept = '计算机科学与技术' AND Sage = 24`
3. 执行这个查询，返回满足条件的人

如果 CS 系有多个人的年龄都是 24，这些人都会出现在结果里。这是子查询对比 LIMIT 1 的一个优势。

### 6.3 找出各系年龄最大的学生

这个问题更复杂一些——不是找一个系的，而是每个系都找。思路还是两步：先算出每个系的最大年龄，再回去匹配。

```sql
SELECT Sno, Sname, Sdept
FROM S
WHERE (Sdept, Sage) IN (
    SELECT Sdept, MAX(Sage) FROM S GROUP BY Sdept
);
```

内层子查询 `SELECT Sdept, MAX(Sage) FROM S GROUP BY Sdept` 的结果是：
```
软件工程 | 24
数据科学 | 22
人工智能 | 25
...
```

外层查询用 `IN` 来匹配组合值：某学生的 (系, 年龄) 是否出现在子查询的结果列表里。如果在，说明这个学生是他系年龄最大的之一。

### 6.4 用窗口函数（另一种思路，更简洁但需要一点概念积累）

窗口函数是 SQL 里比较高级但非常强大的工具。上例问题用窗口函数可以这样写：

```sql
SELECT Sno, Sname, Sdept
FROM (
    SELECT *, RANK() OVER (PARTITION BY Sdept ORDER BY Sage DESC) AS rk
    FROM S
) AS t
WHERE rk = 1;
```

逐步解释：
- `PARTITION BY Sdept`：按系把数据分成几个「窗口」（分堆），每个系是一堆
- `ORDER BY Sage DESC`：每堆里按年龄从大到小排序
- `RANK()`：对每堆里的行从 1 开始编号（排名），年龄最大的给 1，次大的给 2，以此类推。如果有并列，给相同的编号
- `WHERE rk = 1`：只要每堆里排第一的，也就是年龄最大的

窗口函数的好处是写法清晰——「先分组，再排序，再编号」，最后取编号为 1 的行。与子查询相比不用关心「子查询的结果如何与外层匹配」，因为一切都在 PARTITION BY 里自动处理好了。

---

## 七、多表连接：JOIN

实际业务中，你需要的数据往往分散在多张表里。比如 SC 表里只有学号和课程号，要想显示学生姓名和课程名称，就必须把 S 表和 C 表也连进来。JOIN 就是用来连接多张表的。

### 7.1 为什么需要 JOIN

看一个具体需求：「显示每个学生的学号、姓名、选修的课程号和课程名、成绩」。

这个需求涉及三张表：
- 学号、姓名在 S 表
- 课程号、成绩在 SC 表
- 课程名在 C 表

你不连接的话，SC 表给出来的只是 `8209240401、C005、63`，你根本不知道 8209240401 是谁、C005 是什么课。JOIN 的作用就是通过「连接条件」把这些分散的信息拼在一起。

### 7.2 INNER JOIN — 两边都有才保留

```sql
SELECT s.Sno, s.Sname, sc.Cno, c.Cname, sc.Grade
FROM S AS s
JOIN SC AS sc ON s.Sno = sc.Sno
JOIN C AS c ON sc.Cno = c.Cno
ORDER BY s.Sno, sc.Cno;
```

拆开来理解：

**第一对连接**：`S AS s JOIN SC AS sc ON s.Sno = sc.Sno`
- 这里的 `AS s` 是给 S 表起别名，s 就代表 S 表。后面用 `s.Sno` 这种写法比写全名更简洁。`AS` 可以省略不写。
- `ON` 后面是连接条件：`s.Sno = sc.Sno`，意思是当 S 表某行的学号等于 SC 表某行的学号时，就把这两行拼在一起。
- 连接的结果是：每个学生的选课记录后面都贴上了他的姓名。

**第二对连接**：`JOIN C AS c ON sc.Cno = c.Cno`
- 在第一步的结果上再连一张 C 表，条件是 `sc.Cno = c.Cno`。
- 连接后每行选课记录又贴上了课程名称。
- 现在你既知道学生叫什么，也知道他选了什么课、考了多少分。

**最终结果**是人、课、成绩拼在一起的一张完整大表。

关于 `JOIN`（也就是 `INNER JOIN` 的简写）：它只保留「两边能连上的行」。如果一个学生没有任何选课记录，他在 SC 表里找不到匹配行，内连接的结果就不会有他。

### 7.3 LEFT JOIN — 左边的人全保留

有些需求要求包含「没选课的学生」。内连接做不到这一点，因为没选课的人在 SC 表里找不到对应行，直接被干掉了。这时就要用 LEFT JOIN。

```sql
-- 查询没有选课的学生
SELECT s.*
FROM S AS s
LEFT JOIN SC AS sc ON s.Sno = sc.Sno
WHERE sc.Sno IS NULL;
```

LEFT JOIN 的规则是：**左边的表（FROM 后面的那张）所有行都保留**。如果能连上，贴右表的数据；连不上的，右表那些列全部填 NULL。

换句话说，连不上的行不会消失，只是右表的列都变成 NULL。然后我们用 `WHERE sc.Sno IS NULL` 就能认出谁没选过课。

### 7.4 INNER JOIN vs LEFT JOIN 图解

```
S 表（左表）       SC 表（右表）
┌─────────┐        ┌─────────┐
│ 学生甲   │──────▶│ 有 3 行  │  甲选了课 → JOIN 保留 ✅  LEFT JOIN 保留 ✅
│ 学生乙   │──────▶│ 有 1 行  │  乙选了课 → JOIN 保留 ✅  LEFT JOIN 保留 ✅
│ 学生丙   │──────▶│  空     │  丙没选课 → JOIN 丢弃 ❌  LEFT JOIN 保留 ✅（右表列 NULL）
└─────────┘        └─────────┘
```

一句话总结：要用 JOIN 还是 LEFT JOIN，取决于「如果连不上，要不要保留这个人的信息」。统计相关的内容（比如门数、总学分）通常用 LEFT JOIN；查询选课详情通常用 JOIN。

---

## 八、综合查询练习

以下是对前面知识点的综合应用，每个查询都有详细的文字解释。

### 8.1 每位学生的选课门数、总学分、平均成绩

```sql
SELECT
    s.Sno,
    s.Sname,
    COUNT(sc.Cno) AS 选课门数,
    COALESCE(SUM(c.Ccredit), 0) AS 总学分,
    ROUND(AVG(sc.Grade), 1) AS 平均成绩
FROM S AS s
LEFT JOIN SC AS sc ON s.Sno = sc.Sno
LEFT JOIN C AS c ON sc.Cno = c.Cno
GROUP BY s.Sno, s.Sname
ORDER BY s.Sno;
```

**为什么要用 LEFT JOIN？** 因为 31 个学生里有些人可能没选课（随机生成的 SC 表覆盖不全）。如果用 INNER JOIN，没选课的人在结果里就直接消失了。用了 LEFT JOIN 后，没选课的人也会出现在结果里，他们的选课门数是 0、总学分是 0。

**为什么 COUNT 用 `sc.Cno` 而不是 `*`？** 回到之前讲过的。没选课的人在 LEFT JOIN 后 SC 表的列全是 NULL。`COUNT(*)` 不关心 NULL，看到一行就加一，所以没选课的人也会被计为「1 门课」——这是错的。`COUNT(sc.Cno)` 看到 NULL 就跳过，返回 0——正确。

**COALESCE 是做什么的？** `SUM(NULL)` 的结果是 NULL。没选课的人没有 Ccredit 可以加，SUM 自然返回 NULL。但 NULL 出现在结果里不直观，`COALESCE(值, 0)` 的意思是「如果值是 NULL，就用 0 代替」。所以没选课的人总学分显示为 0 而不是空。

**ROUND(AVG(sc.Grade), 1)** 的第一个参数是要四舍五入的值，第二个参数 1 表示保留 1 位小数。

### 8.2 每门课程的选课人数和平均成绩

```sql
SELECT
    c.Cno, c.Cname,
    COUNT(sc.Sno) AS 选课人数,
    ROUND(AVG(sc.Grade), 1) AS 平均成绩
FROM C AS c
LEFT JOIN SC AS sc ON c.Cno = sc.Cno
GROUP BY c.Cno, c.Cname
ORDER BY c.Cno;
```

这一次主表换成了 C（课程表）。LEFT JOIN 保证即使某门课没人选，它也会出现在结果里。没人选的课，选课人数显示为 0（因为 `COUNT(sc.Sno)` 遇到 NULL 跳过），平均成绩显示为空（因为 `AVG(NULL)` 返回 NULL）。

### 8.3 选了 C001 或 C002 的学生

```sql
SELECT DISTINCT s.Sno, s.Sname
FROM S AS s
JOIN SC AS sc ON s.Sno = sc.Sno
WHERE sc.Cno IN ('C001', 'C002');
```

`IN ('C001', 'C002')` 等价于 `sc.Cno = 'C001' OR sc.Cno = 'C002'`，但更简洁。

`DISTINCT` 在这里很关键：如果某个学生同时选了 C001 和 C002 两门课，不加 DISTINCT 他会出现两次。加上 DISTINCT 后，重复的行只保留一次。

### 8.4 数据库原理不及格（低于 60 分）的学生

```sql
SELECT s.Sno, s.Sname, sc.Grade
FROM S AS s
JOIN SC AS sc ON s.Sno = sc.Sno
JOIN C AS c ON sc.Cno = c.Cno
WHERE c.Cname = '数据库原理' AND sc.Grade < 60;
```

三表连在一起，形成了一条完整的信息链：学生姓名 → 课程名 → 成绩。WHERE 条件同时约束课程名和成绩。

### 8.5 至少有一门成绩在 80 分以上的学生

```sql
SELECT DISTINCT Sno FROM SC WHERE Grade >= 80;
```

只需要查 SC 表，不需要连 S 表（因为只需要学号）。为什么加 DISTINCT？如果一个学生有两门课都在 80 分以上，不加 DISTINCT 他会在这个查询结果里出现两次——但这种重复对你来说只是噪音。DISTINCT 帮你去掉了。

### 8.6 所有课程都在 80 分以上的学生

```sql
SELECT Sno FROM SC GROUP BY Sno HAVING MIN(Grade) >= 80;
```

这个查询的思路很巧妙：如果一个人的最低分都大于等于 80，那他考的所有课的成绩当然都大于等于 80。用 GROUP BY 把人分组，用 MIN 找每个人的最低分，用 HAVING 筛出最低分 ≥ 80 的人。

### 8.7 选修了 3 门以上课程的学生

```sql
SELECT Sno FROM SC GROUP BY Sno HAVING COUNT(*) >= 3;
```

先按学号分组（一个人一组），然后 COUNT 每人的行数（也就是他选了几门课），最后以 HAVING 筛出 ≥ 3 的。

### 8.8 平均成绩大于 85 的学生，按系分组、按平均分升序

```sql
SELECT
    s.Sno,
    s.Sname,
    s.Sdept,
    ROUND(AVG(sc.Grade), 1) AS 平均分
FROM S AS s
JOIN SC AS sc ON s.Sno = sc.Sno
GROUP BY s.Sno, s.Sname, s.Sdept
HAVING AVG(sc.Grade) > 85
ORDER BY s.Sdept, 平均分 ASC;
```

`ORDER BY` 后面跟了两个排序条件：先按系名排序（同一系的放一起），再按平均分升序。多个排序条件用逗号隔开，优先级从左到右。

---

## 九、修改数据：增删改

### 9.1 DELETE — 删除数据

```sql
DELETE FROM S WHERE Sno >= '8209240401' AND Sno <= '8209240430';
```

DELETE 是逐行删除，所以外键约束不会阻止你（前提是不违反参照完整性，即 SC 表没有指向这些被删学生的记录）。删除操作默认可以回滚（如果在事务中）。

### 9.2 TRUNCATE — 清空整张表

```sql
TRUNCATE TABLE S;
```

TRUNCATE 的操作方式是直接丢弃整张表然后重建一个空表。它不能加 WHERE 条件，要么全清。如果这张表被其他表的外键引用，TRUNCATE 会直接报错。

简单记法：精确控制用 DELETE，快速清空用 TRUNCATE。

### 9.3 UPDATE — 修改数据

```sql
UPDATE SC AS sc
JOIN C AS c ON sc.Cno = c.Cno
SET sc.Grade = sc.Grade * 1.1
WHERE c.Cname = '数据结构';
```

这段 SQL 的意思是：找到 SC 表中课程名为「数据结构」的所有行，把它们的成绩乘以 1.1（提高 10%）。JOIN 的作用是让 UPDATE 能够通过课程号找到对应的课程名。

### 9.4 INSERT INTO ... SELECT — 把查询结果写入新表

```sql
CREATE TABLE S_GRADE (
    SNO CHAR(10) PRIMARY KEY,
    AVG_GRADE DECIMAL(5,1)
);

INSERT INTO S_GRADE (SNO, AVG_GRADE)
SELECT s.Sno, AVG(sc.Grade)
FROM S AS s
JOIN SC AS sc ON s.Sno = sc.Sno
WHERE s.Sex = '男'
GROUP BY s.Sno
HAVING AVG(sc.Grade) > 80;
```

这个过程分两部分：先 CREATE TABLE 建一张新表，定义好列。然后 INSERT INTO SELECT 把查询结果直接插入新表。这比手动一个一个 INSERT 高效得多，你不需要事先知道 SELECT 的结果是什么，MySQL 自动接管。

---

## 十、CSV 导入：LOAD DATA

当你有大量数据在 CSV 文件里时，逐条 INSERT 写 30 行还可以接受，5000 行就不现实了。LOAD DATA 就是用来解决这个问题的——它直接读取 CSV 文件并批量导入。

完整模板：

```sql
SET NAMES utf8mb4;
LOAD DATA LOCAL INFILE '/home/chaste/information/students.csv'
INTO TABLE S
CHARACTER SET utf8mb4
FIELDS TERMINATED BY ','
LINES TERMINATED BY '\n'
IGNORE 1 ROWS
(Sno, Sname, Sex, Sage, Sdept);
```

逐行解释：

- `SET NAMES utf8mb4`——把客户端和服务端之间的通信编码设为 UTF-8，确保中文不乱码
- `LOAD DATA LOCAL INFILE '文件路径'`——LOCAL 表示文件在你的客户端机器上，不是服务端机器上。MySQL 通过客户端读取文件内容再发给服务端
- `INTO TABLE 表名`——数据往哪张表里倒
- `CHARACTER SET utf8mb4`——声明 CSV 文件的编码是 UTF-8。**这个参数非常重要，不写的话中文大概率乱码或错位**
- `FIELDS TERMINATED BY ','`——字段之间用什么分隔。CSV 的 C 就是 Comma（逗号）
- `LINES TERMINATED BY '\n'`——每行数据以什么字符结束。'\n' 是 LF 换行，'\r\n' 是 Windows 风格
- `IGNORE 1 ROWS`——跳过 CSV 的第一行（因为第一行通常是列名表头）
- `(列1, 列2, ...)`——告诉 MySQL CSV 的列依次对应表的哪几列。**这个也必须写**，不然 MySQL 按表结构默认列顺序匹配，可能对不上

**三个最容易出错的地方**：
1. CSV 文件必须有 UTF-8 编码且不带 BOM
2. CHARACTER SET utf8mb4 不能省
3. 最后的字段映射不能省

---

## 十一、SQL 执行顺序（理解这个你就不会再写错了）

SQL 语句看起来是你写的顺序，但数据库执行起来有它自己的一套步骤：

```
FROM     → 先找到要查的表
JOIN     → 如果需要，把多张表连起来
WHERE    → 对每一行做过滤（分组前）
GROUP BY → 把数据分组
HAVING   → 对每一组做过滤（分组后）
SELECT   → 挑出要显示的列
ORDER BY → 排序
LIMIT    → 截断结果，只留前 N 行
```

这就解释了三个让初学者困惑的问题：

1. **为什么 WHERE 不能限制聚合结果？** —— 因为 WHERE 在 GROUP BY 之前执行，那时聚合值还没诞生。
2. **为什么 SELECT 里定义的别名 ORDER BY 能用、WHERE 不能用？** —— SELECT 在 WHERE 之后、在 ORDER BY 之前执行。定义自然在 ORDER BY 可见，在 WHERE 不可见。
3. **为什么 GROUP BY 的列必须在 SELECT 里要么出现、要么是聚合？** —— SELECT 对每组只输出一行，非聚合列如果不在 GROUP BY 里，MySQL 不知道该输出该列的哪个值（组里每行可能都不一样）。

---

## 速查卡片

| 想做什么 | 关键字 | 示例 |
|----------|--------|------|
| 查看全部数据 | `SELECT *` | `SELECT * FROM S;` |
| 只看某几列 | `SELECT 列1, 列2` | `SELECT Sno, Sname FROM S;` |
| 加条件 | `WHERE` | `WHERE Sage > 20` |
| 模糊匹配 | `LIKE` | `WHERE Sname LIKE '王%'` |
| 多个条件 | `AND` / `OR` | `WHERE Sex='男' AND Sage>20` |
| 在列表中 | `IN` | `WHERE Sdept IN ('CS', 'MA')` |
| 排序（升序） | `ORDER BY ... ASC` | `ORDER BY Sage ASC` |
| 排序（降序） | `ORDER BY ... DESC` | `ORDER BY Sage DESC` |
| 只看前几行 | `LIMIT` | `LIMIT 10` |
| 去重 | `DISTINCT` | `SELECT DISTINCT Sdept` |
| 分组 | `GROUP BY` | `GROUP BY Sdept` |
| 分组后过滤 | `HAVING` | `HAVING AVG(Grade) > 80` |
| 计数 | `COUNT` | `COUNT(*)` 或 `COUNT(列名)` |
| 平均 | `AVG` | `AVG(Grade)` |
| 最大/最小 | `MAX` / `MIN` | `MAX(Sage)` |
| 总和 | `SUM` | `SUM(Ccredit)` |
| 空值替换 | `COALESCE` | `COALESCE(SUM(...), 0)` |
| 连表保留左表 | `LEFT JOIN` | `FROM S LEFT JOIN SC ON ...` |
| 连表只保留匹配 | `JOIN`（内连接） | `FROM S JOIN SC ON ...` |
| 子查询 | `(SELECT ...)` | `WHERE Sage = (SELECT MAX(Sage) ...)` |
| 删除 | `DELETE` | `DELETE FROM S WHERE ...` |
| 修改 | `UPDATE` | `UPDATE SC SET Grade = ... WHERE ...` |
| 往表里插数据 | `INSERT INTO` | `INSERT INTO S VALUES (...)` |
| 查询结果直接插入 | `INSERT INTO ... SELECT` | 见 9.4 节 |
