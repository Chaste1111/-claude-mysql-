# CSU2404 数据库完整执行记录

> 按执行顺序编号，仅保留正确语句，重复和错误的已剔除。

---

## 1. 创建数据库

**1-1**
```sql
CREATE DATABASE CSU2404 CHARACTER SET utf8;
```

**1-2**
```sql
USE CSU2404;
```

---

## 2. 建表

**2-1**
```sql
CREATE TABLE S (
    Sno CHAR(10) PRIMARY KEY,
    Sname VARCHAR(20) NOT NULL,
    Sex CHAR(2),
    Sage INT,
    Sdept VARCHAR(30)
);
```

**2-2**
```sql
CREATE TABLE C (
    Cno CHAR(4) PRIMARY KEY,
    Cname VARCHAR(40) NOT NULL,
    Cpno CHAR(4),
    Ccredit SMALLINT
);
```

**2-3**
```sql
CREATE TABLE SC (
    Sno CHAR(10),
    Cno CHAR(4),
    Grade SMALLINT,
    PRIMARY KEY (Sno, Cno),
    FOREIGN KEY (Sno) REFERENCES S(Sno),
    FOREIGN KEY (Cno) REFERENCES C(Cno)
);
```

**2-4**
```sql
SHOW TABLES;
```

**2-5**
```sql
DESC S;
```

**2-6**
```sql
DESC C;
```

**2-7**
```sql
DESC SC;
```

---

## 3. 插入课程数据

**3-1**
```sql
INSERT INTO C VALUES ('C001', '数据库原理', NULL, 4);
```

**3-2**
```sql
INSERT INTO C VALUES ('C002', '高等数学', NULL, 5);
```

**3-3**
```sql
INSERT INTO C VALUES ('C003', '数据结构', 'C001', 3);
```

**3-4**
```sql
INSERT INTO C VALUES ('C004', '操作系统', NULL, 4);
```

**3-5**
```sql
INSERT INTO C VALUES ('C005', '计算机网络', NULL, 3);
```

**3-6**
```sql
INSERT INTO C VALUES ('C006', '软件工程', 'C001', 4);
```

**3-7**
```sql
SELECT * FROM C;
```

---

## 4. 导入学生数据

**4-1**
```sql
SET NAMES utf8mb4;
```

**4-2**
```sql
LOAD DATA LOCAL INFILE '/home/chaste/information/students.csv'
INTO TABLE S
CHARACTER SET utf8mb4
FIELDS TERMINATED BY ','
LINES TERMINATED BY '\n'
IGNORE 1 ROWS
(Sno, Sname, Sex, Sage, Sdept);
```

**4-3**
```sql
INSERT INTO S VALUES ('8209240431', '欧英驰', '男', 19, '软件工程');
```

**4-4**
```sql
SELECT * FROM S;
```

---

## 5. 基本查询

**5-1** 查软件工程的学生
```sql
SELECT * FROM S WHERE Sdept = '软件工程';
```

**5-2** 模糊查询含"计算机"的专业
```sql
SELECT * FROM S WHERE Sdept LIKE '%计算机%';
```

**5-3** 软件工程系年龄不在19~21之间的学生
```sql
SELECT Sno, Sname
FROM S
WHERE Sdept = '软件工程' AND (Sage < 19 OR Sage > 21);
```

**5-4** 软件工程系年龄最大的学生（子查询）
```sql
SELECT Sno, Sname
FROM S
WHERE Sdept = '软件工程'
  AND Sage = (SELECT MAX(Sage) FROM S WHERE Sdept = '软件工程');
```

**5-5** 各系年龄最大的学生（相关子查询）
```sql
SELECT Sno, Sname, Sdept
FROM S AS a
WHERE Sage = (SELECT MAX(Sage) FROM S AS b WHERE b.Sdept = a.Sdept);
```

**5-6** 统计人工智能系人数
```sql
SELECT COUNT(*) FROM S WHERE Sdept = '人工智能';
```

**5-7** 各系人数（升序）
```sql
SELECT Sdept, COUNT(*) AS cnt
FROM S
GROUP BY Sdept
ORDER BY cnt ASC;
```

**5-8** 各系平均年龄（降序）
```sql
SELECT Sdept, AVG(Sage) AS avg_age
FROM S
GROUP BY Sdept
ORDER BY avg_age DESC;
```

**5-9** 无先修课的课程
```sql
SELECT Cname, Ccredit
FROM C
WHERE Cpno IS NULL;
```

---

## 6. 连接查询（JOIN）

**6-1** 每位学生选课门数、总学分、平均成绩
```sql
SELECT
    s.Sno,
    s.Sname,
    COUNT(SC.Cno) AS 选课门数,
    COALESCE(SUM(c.Ccredit), 0) AS 总学分,
    ROUND(AVG(SC.Grade), 1) AS 平均成绩
FROM S AS s
LEFT JOIN SC ON s.Sno = SC.Sno
LEFT JOIN C AS c ON SC.Cno = c.Cno
GROUP BY s.Sno, s.Sname
ORDER BY s.Sno;
```

**6-2** 每门课程选课人数和平均成绩
```sql
SELECT
    c.Cno,
    c.Cname,
    COUNT(SC.Sno) AS 选课人数,
    ROUND(AVG(SC.Grade), 1) AS 平均成绩
FROM C AS c
LEFT JOIN SC ON c.Cno = SC.Cno
GROUP BY c.Cno, c.Cname
ORDER BY c.Cno;
```

**6-3** 平均成绩85分以上（按系分组，平均分升序）
```sql
SELECT
    s.Sno,
    s.Sname,
    s.Sdept,
    ROUND(AVG(sc.Grade), 1) AS avg_grade
FROM S AS s
JOIN SC AS sc ON s.Sno = sc.Sno
GROUP BY s.Sno, s.Sname, s.Sdept
HAVING AVG(sc.Grade) > 85
ORDER BY s.Sdept, avg_grade ASC;
```

**6-4** 选修了C001或C002的学生
```sql
SELECT DISTINCT s.Sno, s.Sname
FROM S AS s
JOIN SC AS sc ON s.Sno = sc.Sno
WHERE sc.Cno IN ('C001', 'C002');
```

**6-5** 数据库原理不及格的学生
```sql
SELECT s.Sno, s.Sname, sc.Grade
FROM S AS s
JOIN SC AS sc ON s.Sno = sc.Sno
JOIN C AS c ON sc.Cno = c.Cno
WHERE c.Cname = '数据库原理' AND sc.Grade < 60;
```

**6-6** 每位学生选课详情（学号、姓名、课程号、课程名、成绩）
```sql
SELECT s.Sno, s.Sname, sc.Cno, c.Cname, sc.Grade
FROM S AS s
JOIN SC AS sc ON s.Sno = sc.Sno
JOIN C AS c ON sc.Cno = c.Cno
ORDER BY s.Sno, sc.Cno;
```

**6-7** 没有选课的学生
```sql
SELECT s.*
FROM S AS s
LEFT JOIN SC AS sc ON s.Sno = sc.Sno
WHERE sc.Sno IS NULL;
```

---

## 7. 分组与HAVING

**7-1** 选修3门以上课程的学生
```sql
SELECT Sno
FROM SC
GROUP BY Sno
HAVING COUNT(*) >= 3;
```

**7-2** 至少有一门80分以上
```sql
SELECT DISTINCT Sno
FROM SC
WHERE Grade >= 80;
```

**7-3** 所有课程均在80分以上
```sql
SELECT Sno
FROM SC
GROUP BY Sno
HAVING MIN(Grade) >= 80;
```

---

## 8. 写操作

**8-1** 创建S_GRADE表（男同学平均分>80写入新表）
```sql
CREATE TABLE S_GRADE (
    SNO CHAR(10) PRIMARY KEY,
    AVG_GRADE DECIMAL(5,1)
);
```

**8-2**
```sql
INSERT INTO S_GRADE (SNO, AVG_GRADE)
SELECT s.Sno, AVG(sc.Grade)
FROM S AS s
JOIN SC AS sc ON s.Sno = sc.Sno
WHERE s.Sex = '男'
GROUP BY s.Sno
HAVING AVG(sc.Grade) > 80;
```

**8-3**
```sql
SELECT * FROM S_GRADE;
```

**8-4** 数据结构课程成绩提高10%
```sql
UPDATE SC AS sc
JOIN C AS c ON sc.Cno = c.Cno
SET sc.Grade = sc.Grade * 1.1
WHERE c.Cname = '数据结构';
```

---

## 9. 视图（VIEW）

**9-1** 查看现有视图
```sql
SHOW FULL TABLES WHERE Table_type = 'VIEW';
```

**9-2**
```sql
SHOW CREATE VIEW V_SSCH;
```

**9-3**
```sql
DESC V_SSCH;
```

**9-4**
```sql
SELECT * FROM V_SSCH;
```

**9-5** 创建视图 V_S_C_G
```sql
CREATE VIEW V_S_C_G AS
SELECT
    s.Sno,
    s.Sname,
    c.Cno,
    c.Cname,
    sc.Grade
FROM S AS s
JOIN SC AS sc ON s.Sno = sc.Sno
JOIN C AS c ON sc.Cno = c.Cno
ORDER BY s.Sno, c.Cno;
```

**9-6** 创建视图 V_NUM_AVG
```sql
CREATE VIEW V_NUM_AVG AS
SELECT
    Sdept AS 系名,
    COUNT(*) AS 人数,
    ROUND(AVG(Sage), 1) AS 平均年龄
FROM S
GROUP BY Sdept
ORDER BY 人数 DESC;
```

**9-7** 创建视图 V_AVG_S_G
```sql
CREATE VIEW V_AVG_S_G AS
SELECT
    s.Sno,
    s.Sname,
    COUNT(sc.Cno) AS 选课门数,
    ROUND(AVG(sc.Grade), 1) AS 平均成绩
FROM S AS s
LEFT JOIN SC AS sc ON s.Sno = sc.Sno
GROUP BY s.Sno, s.Sname
ORDER BY s.Sno;
```

**9-8** 通过视图插入
```sql
INSERT INTO V_SSCH (Sno, Sname, Sex, Sage, Sdept)
VALUES ('8209240433', '周晓燕', '女', 19, '软件工程');
```

**9-9** 验证插入（视图 + 真实表）
```sql
SELECT * FROM V_SSCH WHERE Sno = '8209240433';
```

**9-10**
```sql
SELECT * FROM S WHERE Sno = '8209240433';
```

**9-11** 通过视图删除
```sql
DELETE FROM V_SSCH WHERE Sno = '8209240433';
```

**9-12** 验证删除
```sql
SELECT * FROM S WHERE Sno = '8209240433';
```

**9-13** 通过视图更新
```sql
UPDATE V_SSCH SET Sname = '中南人' WHERE Sno = '8209240431';
```

**9-14** 验证更新
```sql
SELECT * FROM V_SSCH WHERE Sno = '8209240431';
```

**9-15** 利用视图简化查询
```sql
SELECT Sno, Sname, 平均成绩
FROM V_AVG_S_G
WHERE 平均成绩 >= 90;
```

---

## 10. 触发器（TRIGGER）

**10-1** 查看触发器
```sql
SHOW TRIGGERS;
```

**10-2** 创建权限控制触发器（仅dbo可删）
```sql
DELIMITER //
CREATE TRIGGER trg_S_delete_only_dbo
BEFORE DELETE ON S
FOR EACH ROW
BEGIN
    IF USER() != 'dbo@localhost' THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = '仅允许 dbo 用户删除学生表数据';
    END IF;
END //
DELIMITER ;
```

**10-3** 测试触发器（root 删除被拒）
```sql
DELETE FROM S WHERE Sno = '8209240401';
```

**10-4** 创建级联清理触发器（删学生自动清选课）
```sql
DELIMITER //
CREATE TRIGGER trg_S_delete_cascade_sc
BEFORE DELETE ON S
FOR EACH ROW
BEGIN
    DELETE FROM SC WHERE Sno = OLD.Sno;
END //
DELIMITER ;
```

**10-5** 查看某学生的选课记录
```sql
SELECT * FROM SC WHERE Sno = '8209240401';
```

**10-6** 删除 dbo 限制触发器
```sql
DROP TRIGGER trg_S_delete_only_dbo;
```

**10-7** 删除学生（级联触发器自动清理选课记录）
```sql
DELETE FROM S WHERE Sno = '8209240401';
```

**10-8** 验证级联删除
```sql
SELECT * FROM SC WHERE Sno = '8209240401';
```

**10-9**
```sql
SELECT * FROM S WHERE Sno = '8209240401';
```

**10-10** 创建更新日志表
```sql
CREATE TABLE S_UpdateLog (
    log_id INT AUTO_INCREMENT PRIMARY KEY,
    Sno CHAR(10),
    field_changed VARCHAR(20),
    old_value VARCHAR(40),
    new_value VARCHAR(40),
    changed_by VARCHAR(50),
    changed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**10-11** 创建更新日志触发器
```sql
DELIMITER //
CREATE TRIGGER trg_S_update_log
AFTER UPDATE ON S
FOR EACH ROW
BEGIN
    IF NEW.Sname != OLD.Sname THEN
        INSERT INTO S_UpdateLog (Sno, field_changed, old_value, new_value, changed_by)
        VALUES (NEW.Sno, 'Sname', OLD.Sname, NEW.Sname, USER());
    END IF;
END //
DELIMITER ;
```

**10-12** 测试更新触发器
```sql
UPDATE S SET Sname = '王大锤' WHERE Sno = '8209240431';
```

**10-13** 查看日志
```sql
SELECT * FROM S_UpdateLog;
```

---

## 11. 游标（CURSOR）—— 存储过程

**11-1** 创建存储过程（低于平均分的学生）
```sql
DELIMITER //
CREATE PROCEDURE proc_ShowBelowAvgGrade()
BEGIN
    DECLARE done INT DEFAULT 0;
    DECLARE v_Sno CHAR(10);
    DECLARE v_Cno CHAR(4);
    DECLARE v_Grade SMALLINT;
    DECLARE v_AvgGrade DECIMAL(5,1);

    DECLARE cur_Grade CURSOR FOR
        SELECT Sno, Cno, Grade FROM SC WHERE Grade IS NOT NULL;

    DECLARE CONTINUE HANDLER FOR NOT FOUND SET done = 1;

    SELECT ROUND(AVG(Grade), 1) INTO v_AvgGrade FROM SC;

    SELECT CONCAT('—— 平均成绩：', v_AvgGrade, ' ——') AS '';
    SELECT '低于平均分的学生如下：' AS '';

    OPEN cur_Grade;
    read_loop: LOOP
        FETCH cur_Grade INTO v_Sno, v_Cno, v_Grade;
        IF done THEN
            LEAVE read_loop;
        END IF;
        IF v_Grade < v_AvgGrade THEN
            SELECT v_Sno AS 学号, v_Cno AS 课程号, v_Grade AS 成绩;
        END IF;
    END LOOP;
    CLOSE cur_Grade;
END //
DELIMITER ;
```

**11-2** 调用存储过程
```sql
CALL proc_ShowBelowAvgGrade();
```
