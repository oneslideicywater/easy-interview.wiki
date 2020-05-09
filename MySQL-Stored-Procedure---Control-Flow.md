这里我们还是以学生表为准，学生表的结构如下：

```bash
mysql> describe student;
+----------+---------+------+-----+---------+----------------+
| Field    | Type    | Null | Key | Default | Extra          |
+----------+---------+------+-----+---------+----------------+
| id       | int(11) | NO   | PRI | NULL    | auto_increment |
| lessonId | int(11) | YES  |     | NULL    |                |
| score    | int(11) | YES  |     | NULL    |                |
| label    | char(1) | YES  |     | NULL    |                |
+----------+---------+------+-----+---------+----------------+
4 rows in set (0.00 sec)
```

## 写个小栗子

```sql
CREATE PROCEDURE testquery()
BEGIN
	SELECT "hello world";
END

CALL testquery();
```

结果如下：

```sql
mysql> call testquery();
+-------------+
| hello world |
+-------------+
| hello world |
+-------------+
```

## 插入数据（hard-coded）

```sql
-- insert testing
CREATE PROCEDURE testinsert()
BEGIN
	INSERT INTO student(lessonId,score) VALUES(2,89);
END
```



## CASE BRANCH


### 简单验证

```sql
-- case branch
CREATE PROCEDURE testcasebranch(variable varchar(10))
BEGIN
CASE variable
    WHEN 'first' THEN select 'First condition executed';
    WHEN 'second'  THEN select 'Second condition executed';
    WHEN 'third'  THEN select 'Third condition executed';
    ELSE select 'Else condition executed';
END CASE;
END;

-- both are works
call testcasebranch('first');
call testcasebranch("second");

```
CASE 分支使用WHEN后面的条件，THEN后写执行语句。
语法格式：

```sql
CASE case_value
    WHEN expression THEN queries_to_be_executed
    [WHEN expression THEN queries_to_be_executed] ...
    [WHEN expression THEN queries_to_be_executed] ...
    [ELSE queries_to_be_executed]
END CASE;
```

### 一个更实际的例子

使用分数来判定一个学生的成绩评级:

```sql
-- check valid
CREATE PROCEDURE exampass(stuId INT)
BEGIN
	DECLARE score_var INT;
	SELECT score INTO score_var FROM student WHERE id=stuId;
CASE
	WHEN score_var < 35 THEN
		SELECT "Fail";
	WHEN score_var < 50 THEN
	  SELECT "C";
	WHEN score_var < 80 THEN
	  SELECT "B";
	ELSE
	  SELECT "A";
END CASE;
END;

call exampass(6);
```

## LOOP

循环经常使用的是游标（CURSOR）,相当于一个指针指向当前行。每次读取一行后，游标向后挪一行。

```sql
-- loop test

CREATE PROCEDURE looptest()
BEGIN
	DECLARE done INT DEFAULT FALSE;
  DECLARE stuId INT;
  DECLARE score_temp int;
  DECLARE stu_cursor CURSOR FOR select id,score from student;
  DECLARE CONTINUE HANDLER FOR NOT FOUND SET done = TRUE;
  OPEN stu_cursor;

	read_loop: LOOP
    FETCH stu_cursor INTO stuId, score_temp;
    IF  done THEN LEAVE read_loop; END IF;
    IF score_temp <60 THEN update student set  label ='C' where id = stuId;
    ELSE update student set label ='A' where id = stuId;
    END IF;
  END LOOP;
  CLOSE stu_cursor;
END;
```

另外你可以发现，我们使用了if-else,if-else和case的功能更强大，它的表达式判断可以存在多个条件。

```sql
IF search_condition THEN query_statements
    [ELSEIF search_expression THEN query_statements] ...
    [ELSE statement_list]
END IF
```
