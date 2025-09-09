# MySQL 

==============

1: CREATE DATABASE <database-name>;

2: SHOW DATABASES;

3: USE <database-name>;

4: DROP DATABASE <database-name>;

5: CREATE TABLE <table-name> (
	column-name-1 datatype constraint,		> id INT  PRIMARY KEY,
	column-name-2 datatype constraint,	> name	VARCHAR(50),
	...									> ...
	column-name-n datatype constraint		> age  INT NOT NULL
   );

6: INSERT INTO <table-name> VALUES(col1-val, col2-val, ... , coln-val);	> (1, "JATIN", 21);

7: SELECT * FROM <table-name>;

8: SHOW TABLES;

--------------------------------------------------------------------------------------------------------------
 Types of SQL Commands
--------------------------------------------------------------------------------------------------------------
1: DDL (Data Definition Language) : create, alter, rename, truncate \& drop

2: DQL (Data Query Language) : select

3: DML (Data Manipulation Language) : insert, update \& delete

4: DCL (Data Control Language) : grant \& revoke permission to users

5: TCL (Transaction Control Language) : start transaction, commit, rollback
--------------------------------------------------------------------------------------------------------------

9: CREATE DATABASE IF NOT EXISTS <db-name>

10: DROP DATABASE IF EXIST <db-name>

11: DROP TABLE <table-name>;

12: DESC <table-name>;


----------------------------------------------------------
KEYS
----------------------------------------------------------
1. Primary Key: Not null, Each value is unique, One table has only one primary key, Table1's primary is work as foreign key in table2.