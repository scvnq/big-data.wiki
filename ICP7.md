**#16 Chen Sun**
### Lesson Title: CassandraLesson 

### Description: Independent Column based No SQL Tool -Cassandra

### Lesson Overview: •Cassandra Introduction•Strengths•Architecture•Data Types•Commands

**Task1: Create a KEYSPACE**

**Task2: 5 Queries**

**Bonus:**
1.    Write a query that displays last names with first letter capitalized and all other letters in lowercase and length of lastnames whose lastnames start with J, G or S.

2.    Import any data from the given data set and apply any commands like above.

### Step and result:
Task1. Create KEYSPACE use command:

_- CREATE KEYSPACE KEYSPACENAME WITH REPLICATION={'class':'SimpleStrategy','replication_factor':3}_

![](https://github.com/scvnq/big-data/blob/master/ICP7/img/Screen%20Shot%202020-03-09%20at%206.51.38%20PM.png)

Task2: 5 Queries

Step1: Use the KEYSPACE just create

Command：use KEYSPACENAME

Step2: Create table named employees

![](https://github.com/scvnq/big-data/blob/master/ICP7/img/Screen%20Shot%202020-03-09%20at%208.06.09%20PM.png)

Step3: Insert data so the employees table. (copy from the local），and then select the data from employees to check if the data has been import successful.

![](https://github.com/scvnq/big-data/blob/master/ICP7/img/Screen%20Shot%202020-03-12%20at%202.56.10%20PM.png)
![](https://github.com/scvnq/big-data/blob/master/ICP7/img/Screen%20Shot%202020-03-12%20at%202.56.22%20PM.png)

Step4: do the  query 

1.List the empID,ename,jobtitle,and hiredate of employee from the employee table.

Conmmand:

-select employee_id, lastname,hiredate from employees;

![](https://github.com/scvnq/big-data/blob/master/ICP7/img/Screen%20Shot%202020-03-12%20at%202.59.36%20PM.png)

2.List the name,salary of the employees who are clerks.

Conmmand:

-select lastname,salary from employees where jobtitle='clerks' allow filtering;

![](https://github.com/scvnq/big-data/blob/master/ICP7/img/Screen%20Shot%202020-03-12%20at%203.02.39%20PM.png)

3.List the name,job,salary of every employee joined on ‘february18,2000’,

Conmmand:

-select lastname,jobtitle,salary from employees where hiredate > '2000-02-18' allow filtering;

![](https://github.com/scvnq/big-data/blob/master/ICP7/img/Screen%20Shot%202020-03-12%20at%203.06.46%20PM.png)

4.List name and annual salary of all the employees.

Conmmand:

-select lastname, salary from employees;

![](https://github.com/scvnq/big-data/blob/master/ICP7/img/Screen%20Shot%202020-03-12%20at%203.09.05%20PM.png)

5.Display employees’ names, salary and manager values of those employees whose salary is 45000 from EMP table using SELECT statement.

Conmmand:

-select lastname, salary,managerid  from employees where salary = 45000 allow filtering;

![](https://github.com/scvnq/big-data/blob/master/ICP7/img/Screen%20Shot%202020-03-12%20at%203.10.30%20PM.png)

### Bonus:

Write a query that displays last names with first letter capitalized and all other letters in lowercase and length of lastnames whose lastnames start with J, G or S.

The Cassandra branch does not support fuzzy queries.The LIKE operation is not supported, and cassandra3.4 can be used later, but with many limitations.

![](https://github.com/scvnq/big-data/blob/master/ICP7/img/Screen%20Shot%202020-03-13%20at%203.01.24%20PM.png)

![](https://github.com/scvnq/big-data/blob/master/ICP7/img/Screen%20Shot%202020-03-13%20at%203.01.49%20PM.png)

Create a new table named  catfood2, and then import the data

![](https://github.com/scvnq/big-data/blob/master/ICP7/img/Screen%20Shot%202020-03-13%20at%2012.17.17%20AM.png)

Some queries:

![](https://github.com/scvnq/big-data/blob/master/ICP7/img/Screen%20Shot%202020-03-13%20at%2012.44.25%20AM.png)

![](https://github.com/scvnq/big-data/blob/master/ICP7/img/Screen%20Shot%202020-03-13%20at%2012.46.31%20AM.png)

### Conclusion:
Through learning Cassandra, I know that there are many differences between CQL and SQL. I also encountered many problems. I'm still learning it.

Problem 1: Cassandra where syntax does not support OR

Problem 2: Cassandra branch does not support fuzzy queries

### Reference:

http://www.tsoft.se/wp/2016/08/12/sql-like-operation-in-cassandra-is-possible-in-v3-4/