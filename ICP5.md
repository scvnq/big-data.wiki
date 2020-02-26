**Chen Sun #16**

### Lesson Title: Sqoop Lesson

### Description: Hadoop and SQL Transfer Tool -SqoopLesson 

### Overview: Sqoop is a transfer tool between Hadoop and SQL or Relational Databases

### Task:

1.Use Sqoop to import and export mySQL Tables to HDFS.

2.Create Hive Tables through HQL Script , Use Sqoop to import and export tables to Relational Databases

3.Perform three queries from databases

### Exercise:

### In Class Exercise (Part-1)

**Step1:**

**Start the MySQL service**sudo service mysqld start

**Enter MySQL shell:** mysql-u root -pcloudera

![](https://github.com/scvnq/big-data/blob/master/ICP5/img/Screen%20Shot%202020-02-26%20at%202.42.33%20PM.png)

**Step:2**

**List database**

![](https://github.com/scvnq/big-data/blob/master/ICP5/img/Screen%20Shot%202020-02-26%20at%202.49.36%20PM.png)
![](https://github.com/scvnq/big-data/blob/master/ICP5/img/Screen%20Shot%202020-02-26%20at%202.48.45%20PM.png)

**Step:3**

**Create table,and insert values inside table**

![](https://github.com/scvnq/big-data/blob/master/ICP5/img/Screen%20Shot%202020-02-24%20at%203.39.08%20PM.png)

**Sqoop -import**

**Import a table**

**Import command:** sqoopimport --connect jdbc:mysql://localhost/db1 --username root --password cloudera--table 

acad--m 1

hadoop fs -ls 

hadoop fs –ls acad/

hadoop fs -cat acad/*

![](https://github.com/scvnq/big-data/blob/master/ICP5/img/Screen%20Shot%202020-02-24%20at%203.51.52%20PM.png)
![](https://github.com/scvnq/big-data/blob/master/ICP5/img/Screen%20Shot%202020-02-24%20at%204.28.41%20PM.png)

**Importing into Target Directory**

![](https://github.com/scvnq/big-data/blob/master/ICP5/img/Screen%20Shot%202020-02-24%20at%205.43.28%20PM.png)

**verify the imported  data in /sc directory form acad table.**
![](https://github.com/scvnq/big-data/blob/master/ICP5/img/Screen%20Shot%202020-02-24%20at%205.42.22%20PM.png)

**Sqoop -Export**

**Create a table named employee**

![](https://github.com/scvnq/big-data/blob/master/ICP5/img/Screen%20Shot%202020-02-24%20at%205.46.21%20PM.png)

**Export the table data from hadoopto Sql**

![](https://github.com/scvnq/big-data/blob/master/ICP5/img/Screen%20Shot%202020-02-24%20at%206.18.55%20PM.png)
![](https://github.com/scvnq/big-data/blob/master/ICP5/img/Screen%20Shot%202020-02-26%20at%203.09.01%20PM.png)

### In Class Exercise (Part -2)

**Create Hive Tables Using HQL**

![](https://github.com/scvnq/big-data/blob/master/ICP5/img/Screen%20Shot%202020-02-24%20at%206.39.18%20PM.png)

**Hive table to Mysql**

![](https://github.com/scvnq/big-data/blob/master/ICP5/img/Screen%20Shot%202020-02-24%20at%206.40.39%20PM.png)
![](https://github.com/scvnq/big-data/blob/master/ICP5/img/Screen%20Shot%202020-02-24%20at%206.42.13%20PM.png)

**Create target table use Mysql**

![](https://github.com/scvnq/big-data/blob/master/ICP5/img/Screen%20Shot%202020-02-24%20at%206.46.21%20PM.png)

**Exporting Table to MySQL empNew through sqoop**

![](https://github.com/scvnq/big-data/blob/master/ICP5/img/Screen%20Shot%202020-02-24%20at%206.50.42%20PM.png)

**The Data from Hive Table has been transferred to the MySQL Table**

![](https://github.com/scvnq/big-data/blob/master/ICP5/img/Screen%20Shot%202020-02-24%20at%206.52.19%20PM.png)

### In Class Exercise (Part -3)

**I choose the dividend dataset.And create Hive Table and export to MySQL**

**Create a table named dividend by Hive, and load the data to the table**

![](https://github.com/scvnq/big-data/blob/master/ICP5/img/Screen%20Shot%202020-02-26%20at%203.25.35%20PM.png)

**Create a table named dividend1 by Mysql**

![](https://github.com/scvnq/big-data/blob/master/ICP5/img/Screen%20Shot%202020-02-25%20at%2012.04.03%20PM.png)

**Exporting Table from Hive to MySQL dividend1 through sqoop**

![](https://github.com/scvnq/big-data/blob/master/ICP5/img/Screen%20Shot%202020-02-26%20at%203.34.39%20PM.png)

**The Data from Hive Table has been transferred to the MySQL Table**

![](https://github.com/scvnq/big-data/blob/master/ICP5/img/Screen%20Shot%202020-02-25%20at%2012.09.51%20PM.png)

**Perform three queries from databases**

1.Find the count of num in the table in 1992

![](https://github.com/scvnq/big-data/blob/master/ICP5/img/Screen%20Shot%202020-02-25%20at%2012.14.34%20PM.png)

2.Find the all the count of d_date in the table 

![](https://github.com/scvnq/big-data/blob/master/ICP5/img/Screen%20Shot%202020-02-25%20at%2012.12.25%20PM.png)

3.Find the data from the table which num>0.1

![](https://github.com/scvnq/big-data/blob/master/ICP5/img/Screen%20Shot%202020-02-25%20at%2012.11.23%20PM.png)

4.Find the num from the table in 1992, and group by date;

![](https://github.com/scvnq/big-data/blob/master/ICP5/img/Screen%20Shot%202020-02-25%20at%2012.17.08%20PM.png)

### Conclusion:

MySQL does not support complex data types, so there are  some complex data types are not compatible between Hive and Mysql.I have to modify some raw data so that make them transfer successfully.

