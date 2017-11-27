# Table of contents

1. [Introduction](#introduction)
2. [JDBC](#jdbc-api---java-database-connection-api)
3. [JPA](#jpa---java-persistent-api)
4. [Exercises](#exercises)
5. [Sources](#sources)

# Introduction

# JDBC API - Java Database Connection API

This is a part of Java language. One thing you need to use this mechanism is knowledge how to create simple SQL queries.

We need to use 4 interfaces
- `Driver`
- `Connection`
- `Statement`
- `ResultSet`

Implementation of `Driver` interface knows how to obtain the `Connection` object to database. Object of `Connection` knows how to communicate with the database. From `Connection` we are able to obtain a `Statement` object which is able to execute SQL queries. As a result of `SELECT` query we get a `ResultSet` object.

Implementations of these classes are distributed in special jar files. Every platform has its own jar file.

See the following source code:
```Java
Connection conn = DriverManager.getConnection(url);
Statement stmt = conn.createStatement();
ResultSet rs = stmt.executeQuery("SELECT * FROM users");
while (rs.hasNext()) {
    // do something with result set
}
```
You can see the main idea of JDBC usage.

Let's see how to connect to the some different databases:

## Sqlite3

We have simple database file in our repository: `/Wiki/Databases/test.sqlite3`. Our connection url is the following string:  
`jdbc:sqlite:../Wiki/Databases/test.sqlite3`  
To use this driver we need to add the following dependency to our maven project:
```xml
<dependency>
	<groupId>org.xerial</groupId>
	<artifactId>sqlite-jdbc</artifactId>
	<version>3.21.0</version>
</dependency>
```
According to [CodeJava](http://www.codejava.net/java-se/jdbc/connect-to-sqlite-via-jdbc), we can create database in memory - it is very useful during tests.

### Exercise

Display all records and all rows in the table users. Display number of columns and their types. Hint: you can use `getMetaData()` method of `ResultSet` object.

Check `pl.edu.bogdan.training.db.App1` class in `Training010`.

## Derby

Derby is simple database which can be used without installation. We can use it if we add the following dependency to `pom.xml` file:
```xml
<dependency>
	<groupId>org.apache.derby</groupId>
	<artifactId>derby</artifactId>
	<version>10.14.1.0</version>
</dependency>
```

Connection url is the following string  
`jdbc:derby:path`  
where `path` is path to database file.

See the following example:
```Java
public class App2 {

	public static void main(String[] args) {
		String url = "jdbc:sqlite:../Wiki/Databases/derby_test_1";
		try (Connection conn = DriverManager.getConnection(url);
			Statement stmt = conn.createStatement()) {
			
			stmt.executeUpdate("CREATE TABLE persons ("
					+ "ID integer PRIMARY KEY, "
					+ "first_name VARCHAR(50), "
					+ "last_name VARCHAR(50))");
			
			stmt.executeQuery("INSERT INTO persons VALUES (1, 'Pawel', 'Bogdan')");
			stmt.executeQuery("INSERT INTO persons VALUES (2,'Adam', 'Mickiewicz')");
			
		} catch (SQLException e) {
			e.printStackTrace();
		} 
	}
}
```

Be careful, this program will throw en exception if the database exists. To avoid this error you can use the following url string  
`jdbc:derby:path;create=true`  
but you will erase any changes you did to database.

### Exercise

Use `pl.edu.bogdan.training.db.App3` to display the content of database and add yourself to `persons` table.

## Postgres (PostgreSQL)

Is quite big piece of software. We can use it via command line:
```bash
> psql
```
But if we run this command for the first time we will get a following error:
```bash
psql: FATAL:  role "javahero" does not exist
```

To avoid this error we need to do some [configuration](https://stackoverflow.com/questions/9832648/password-for-postgres):
```bash
> sudo -u postgres psql postgres
```
We launch `psql` as `postgres` user. We need to set password:
```bash
postgres=# \password postgres
```
Set whatever you want to:) But remember this. We can use GUI application `pgAdminIII`, but to use it we need to to set password for `postgres` user. Let's launch the `pgAdmin` application. As we can see there is one database already created. Let's create our own named `test1`, we can execute the following query:
```sql
CREATE TABLE persons
(
ID integer PRIMARY KEY,
NAME VARCHAR(50),
LAST_NAME VARCHAR(50),
AGE integer
);
```

We can also add some data to this table:
```sql
INSERT INTO persons VALUES (1, 'Pawel', 'Bogdan', 28);
INSERT INTO persons VALUES (2, 'Adam', 'Mickiewicz', 44);
```

To use this database in Java program we need to add the following dependency to `pom.xml` file:
```xml
<dependency>
	<groupId>org.postgresql</groupId>
	<artifactId>postgresql</artifactId>
	<version>42.1.4</version>
</dependency>
```

And we need to create connection in different way:
```Java
Connection conn = DriverManager.getConnection(url, "postgres", "postgres");
```

### Exercise

Use `pl.edu.bogdan.training.db.App4` to display the whole table `persons` from `test1` database.

## Exercises

Go to page [anonco.pl](http://anonco.pl/przykladowa-baza-danych-biblioteka/) and download zip file from [this link](http://anonco.pl/contents/sql/training-databases/library/script_structure_data.zip). This file contains the definition of structure of our database and some example data. After unziping it, execute the following commands:
```bash
> iconv -f ascii -t utf8 biblioteka\ -\ skrypt\ struktura\ +\ dane.sql > temp.sql
> sed -i 's/NVARCHAR/VARCHAR/g' temp.sql
> tail -n +10 temp.sql > biblioteka.sql
> cp biblioteka.sql /tmp/
> sudo -u postgres psql -W -f /tmp/biblioteka.sql biblioteka postgres
```

Now in the project `Training011` add following features:
1. Add page displaying all authors
2. Add page displaying all books with authors and genre
3. Add possibility to display all books of chosen author
4. Add possibility to display all books of chosen genre
5. Add possibility to display all books of chosen publisher
6. Add possibility to add book

## Additional sources after our discussion

1. [How often should Connection, Statement and ResultSet be closed in JDBC?](https://stackoverflow.com/questions/5602772/how-often-should-connection-statement-and-resultset-be-closed-in-jdbc)
2. [When my app loses connection, how should I recover it?](https://stackoverflow.com/questions/8345133/when-my-app-loses-connection-how-should-i-recover-it)
3. [Is it safe to use a static java.sql.Connection instance in a multithreaded system?](https://stackoverflow.com/questions/9428573/is-it-safe-to-use-a-static-java-sql-connection-instance-in-a-multithreaded-syste/)
4. [How should I connect to JDBC database / datasource in a servlet based application?](https://stackoverflow.com/questions/2299469/how-should-i-connect-to-jdbc-database-datasource-in-a-servlet-based-applicatio)
5. [Am I Using JDBC Connection Pooling?](https://stackoverflow.com/questions/7592056/am-i-using-jdbc-connection-pooling)
6. [Pretty interesting tutorial](http://balusc.omnifaces.org/2008/07/dao-tutorial-data-layer.html)

# JPA - Java Persistent API

# Exercises

# Sources
1. Oracle Certified Proffesional Java SE 8 Programmer II. Study Guide - book written by J. Boyarsky and S. Selikoff
2. [Tutorialspoint - jdbc](https://www.tutorialspoint.com/jdbc/index.htm)
3. [Tutorialspoint - sqlite](https://www.tutorialspoint.com/sqlite/index.htm)
4. [CodeJava](http://www.codejava.net/java-se/jdbc/connect-to-sqlite-via-jdbc)