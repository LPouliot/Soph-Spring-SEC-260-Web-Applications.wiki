# Create MySQL Database

## Basic Operations with MySQL

Here are some basic operations with the MySQL server. [SQL Statement Syntax](https://dev.mysql.com/doc/refman/5.7/en/sql-statements.html) explains in detail the rich syntax and functionality of the SQL statements that are illustrated below.

Log into your MySQL Server:

```
#> mysql -u root -p
```

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/44b12efa-f1b6-42ce-bf56-d631fefb5817)

Showing existing databases.  Use a [SHOW DATABASES](http://dev.mysql.com/doc/refman/5.7/en/show-databases.html) statement:

```
mysql> SHOW DATABASES;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| sys                |
+--------------------+
4 rows in set (0.00 sec)
```

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/46593c54-5832-467b-b771-270380570574)


Creating a new database.  Use a [CREATE DATABASE](http://dev.mysql.com/doc/refman/5.7/en/create-database.html) statement:

```
mysql> CREATE DATABASE pets;
Query OK, 1 row affected (0.01 sec)
```

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/38043a16-a96d-4c24-9504-221ff268246c)

Check if the database has been created:

```
mysql> SHOW DATABASES;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| pets               |
| sys                |
+--------------------+
5 rows in set (0.00 sec)
```

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/bbbb1ec7-cc91-44aa-9cda-67a746dfc19a)

Creating a table inside a database.  First, pick the database in which you want to create the table with a [USE](http://dev.mysql.com/doc/refman/5.7/en/use.html) statement:

```
mysql> USE pets
Database changed
```

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/ab68bc77-8dd0-44b4-b177-3f96c5367895)

The [USE](http://dev.mysql.com/doc/refman/5.7/en/use.html) statement tells MySQL to use pets as the default database for subsequent statements. Next, create a table with a [CREATE TABLE](http://dev.mysql.com/doc/refman/5.7/en/create-table.html) statement:

```
CREATE TABLE cats
(
  id              INT unsigned NOT NULL AUTO_INCREMENT, # Unique ID for the record
  name            VARCHAR(150) NOT NULL,                # Name of the cat
  owner           VARCHAR(150) NOT NULL,                # Owner of the cat
  birth           DATE NOT NULL,                        # Birthday of the cat
  PRIMARY KEY     (id)                                  # Make the id the primary key
);
```

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/f64c52b0-e449-4684-9805-bfac22d1549f)

Data types you can use in each column are explained in [Data Types](http://dev.mysql.com/doc/refman/5.7/en/data-types.html). [Using Primary Keys](http://dev.mysql.com/doc/refman/5.7/en/optimizing-primary-keys.html) explains the concept of a primary key. What follows a # on each line is a comment, which is ignored by the mysql client; see [Comment SyntaxLinks to an external site.](http://dev.mysql.com/doc/refman/5.7/en/comments.html) for other comment styles.

Check if the table has been created with a [SHOW TABLES](http://dev.mysql.com/doc/refman/5.7/en/show-tables.html) statement:

```
mysql> SHOW TABLES;
+----------------+
| Tables_in_pets |
+----------------+
| cats           |
+----------------+
1 row in set (0.00 sec)
```

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/d56e16ae-c910-4eda-9d91-9dad807dc11b)


[DESCRIBE](http://dev.mysql.com/doc/refman/5.7/en/explain.html) shows information on all columns of a table:

```
mysql> DESCRIBE cats;
+-------+------------------+------+-----+---------+----------------+
| Field | Type             | Null | Key | Default | Extra          |
+-------+------------------+------+-----+---------+----------------+
| id    | int(10) unsigned | NO   | PRI | NULL    | auto_increment |
| name  | varchar(150)     | NO   |     | NULL    |                |
| owner | varchar(150)     | NO   |     | NULL    |                |
| birth | date             | NO   |     | NULL    |                |
+-------+------------------+------+-----+---------+----------------+
4 rows in set (0.00 sec)
```

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/99edb285-89e6-407d-9af9-87a481f54401)

Adding records into a table.  Use, for example, an [INSERT...VALUES](http://dev.mysql.com/doc/refman/5.7/en/insert.html) statement:

```
INSERT INTO cats ( name, owner, birth) VALUES
  ( 'Siggy', 'Harold', '2018-01-05' ),
  ( 'Freya', 'Gutenberg', '2017-11-10' ),
  ( 'Patches', 'Charlie', '2015-05-15' );
```

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/db41ccfc-6f92-4aa9-8e18-d332e9a205c7)


See [Literal Values](http://dev.mysql.com/doc/refman/5.7/en/literals.html) for how to write string, date, and other kinds of literals in MySQL.

Retrieving records from a table.  Use a [SELECT](http://dev.mysql.com/doc/refman/5.7/en/select.html) statement, and “*” to match all columns:

```
mysql> SELECT * FROM cats;
+----+---------+--------+------------+
| id | name    | owner  | birth      |
+----+---------+--------+------------+
|  1 | Siggy   | Harold | 2018-01-05 |
|  2 | Freya  | Greta  | 2017-11-10 |
|  3 | Patches | Charlie  | 2015-05-15 |
+----+---------+--------+------------+
3 rows in set (0.00 sec)
```

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/6d57a18b-99a1-42e9-a114-03b63d264aa5)

To select specific columns and rows by a certain condition using the WHERE clause:

```
mysql> SELECT name FROM cats WHERE owner = 'Charlie';
+--------+
| name   |
+--------+
| Patches|
+--------+
1 row in set (0.00 sec)
```

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/98e16214-3580-4bd7-8ac9-8c700e3c90bd)

Deleting a record from a table.  Use a [DELETE](http://dev.mysql.com/doc/refman/5.7/en/delete.html) statement to delete a record from a table, specifying the criterion for deletion with the WHERE clause:

```
mysql> DELETE FROM cats WHERE name = 'Freya';
Query OK, 1 row affected (0.05 sec)

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/ecb17610-141a-4e5b-a601-8f2b247fccde)

mysql> SELECT * FROM cats;
+----+---------+--------+------------+
| id | name    | owner  | birth      |
+----+---------+--------+------------+
|  1 | Siggy   | Harold | 2018-01-05 |
|  3 | Patches | Charlie | 2015-05-15 |
+----+---------+--------+------------+
2 rows in set (0.00 sec)
```

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/1bd154d9-8ad3-4ac1-acb3-31c25776307f)

Adding or deleting a column from a table.  Use an [ALTER TABLE...ADD](http://dev.mysql.com/doc/refman/5.7/en/alter-table.html) statement to add a column. You can use, for example, an AFTER clause to specify the location of the new column:

```
mysql> ALTER TABLE cats ADD gender CHAR(1) AFTER name;
Query OK, 0 rows affected (0.24 sec)
Records: 0  Duplicates: 0  Warnings: 0
```

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/ee39a6c6-1e3e-4d6b-9c3d-831f4bd1b37b)

Use [DESCRIBE](http://dev.mysql.com/doc/refman/5.7/en/explain.html) to check the result:

```
mysql> DESCRIBE cats;
+--------+------------------+------+-----+---------+----------------+
| Field  | Type             | Null | Key | Default | Extra          |
+--------+------------------+------+-----+---------+----------------+
| id     | int(10) unsigned | NO   | PRI | NULL    | auto_increment |
| name   | varchar(150)     | NO   |     | NULL    |                |
| gender | char(1)          | YES  |     | NULL    |                |
| owner  | varchar(150)     | NO   |     | NULL    |                |
| birth  | date             | NO   |     | NULL    |                |
+--------+------------------+------+-----+---------+----------------+
5 rows in set (0.00 sec)
```

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/4d99360a-c833-440f-817a-d2fc0d1008c9)


[SHOW CREATE TABLE](http://dev.mysql.com/doc/refman/5.7/en/show-create-table.html) shows a [CREATE TABLE](http://dev.mysql.com/doc/refman/5.7/en/create-table.html) statement, which provides even more details on the table:

```
mysql> SHOW CREATE TABLE cats\G
*************************** 1. row ***************************
       Table: cats
Create Table: CREATE TABLE `cats` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `name` varchar(150) NOT NULL,
  `gender` char(1) DEFAULT NULL,
  `owner` varchar(150) NOT NULL,
  `birth` date NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=4 DEFAULT CHARSET=latin1
1 row in set (0.00 sec)
```

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/441073fe-8ffa-48d0-9d23-e00d3c0ffe65)

Use [ALTER TABLE...DROP](http://dev.mysql.com/doc/refman/5.7/en/alter-table.html) to delete a column:

```
mysql> ALTER TABLE cats DROP gender;
Query OK, 0 rows affected (0.19 sec)
Records: 0  Duplicates: 0  Warnings: 0

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/252c13d5-9510-4606-8c64-2557d7d8175f)

mysql> DESCRIBE cats;
+-------+------------------+------+-----+---------+----------------+
| Field | Type             | Null | Key | Default | Extra          |
+-------+------------------+------+-----+---------+----------------+
| id    | int(10) unsigned | NO   | PRI | NULL    | auto_increment |
| name  | varchar(150)     | NO   |     | NULL    |                |
| owner | varchar(150)     | NO   |     | NULL    |                |
| birth | date             | NO   |     | NULL    |                |
+-------+------------------+------+-----+---------+----------------+
4 rows in set (0.00 sec)
```

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/ef646dd2-b7ed-4437-beba-9eb49fc03378)

*** 

## `SUBMIT: Screenshots of:`

SELECT * FROM cats;

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/d5530176-0560-4ec0-92ca-ff29c396da7b)

DESCRIBE cats;

![image](https://github.com/LPouliot/Soph-Spring-SEC-260-Web-Applications/assets/113251856/996a136a-1a23-4dd8-b7ec-488cd1bb0d82)
