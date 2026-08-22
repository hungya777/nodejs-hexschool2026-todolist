# 任務二：資料庫 SQL 語法練習

## 作業一：拯救明華國小的資料庫，哪個欄位適合變成外來鍵？

答案：班級

```sql
CREATE TABLE classes (
	id SERIAL PRIMARY KEY,
  name VARCHAR(10)
);

CREATE TABLE students (
  id SERIAL PRIMARY KEY,
  name VARCHAR(10),
  gender VARCHAR(1),
  age INTEGER,
  class_id INTEGER,
  FOREIGN KEY (class_id) REFERENCES classes(id)
);

INSERT INTO classes (name) VALUES
	('三年一班'),
  ('三年二班');

INSERT INTO students (name, gender, age, class_id) VALUES
	('小明','男',8,1),
  ('小華','女',9,2),
  ('小美','男',8,1),
  ('小強','女',8,1),
  ('小智','男',9,2);
```

## 作業二：第一題的延伸，多了一個班級老師

```sql
ALTER TABLE classes
ADD teacher VARCHAR(10);

UPDATE classes SET teacher = '廖洧杰' WHERE id = 1;
UPDATE classes SET teacher = '卡斯伯' WHERE id = 2;
```

## 作業三：小孩的家庭歸類資料庫，父母資料一直重複實在討厭

```sql
CREATE TABLE parents(
  id SERIAL PRIMARY KEY,
  name VARCHAR(10),
  phone VARCHAR(10),
  gender VARCHAR(1)
);

ALTER TABLE students
ADD parent_id INTEGER;

ALTER TABLE students
ADD CONSTRAINT fk_students_parents
FOREIGN KEY (parent_id) REFERENCES parents(id);
```