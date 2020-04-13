**Chen Sun #16**

### Lesson Title: Data Frame and SQL

### Description: Distributed Collection of Data

### Part –1:

**1.Import the dataset and create data frames directly on import.**

**2.Save data to file.**

**3.Check for Duplicate records in the dataset.**

**4.Apply Union operation on the dataset and order the output by CountryName alphabetically.**

**5.Use Group by Query based on treatment.**

### Part –2:

**1.Apply the basic queries related to Joins and aggregate functions(at least 2)**

**2.Write a query to fetch 13th Row in the dataset.**

### Part –3:(bonus)

**1.Write a parseLine method to split the comma-delimited row and create a Data frame.**

### Tools

1.IntelliJ

2.Apache Spark

### Code and Result

**Part –1:**

1.1Import the dataset and create data frames directly on import.

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP3/img/Screen%20Shot%202020-04-11%20at%2010.59.14%20PM.png)

**Result:**

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP3/img/Screen%20Shot%202020-04-11%20at%208.32.22%20PM.png)

1.2.Save data to file.

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP3/img/Screen%20Shot%202020-04-11%20at%2011.01.04%20PM.png)

**Result:**

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP3/img/Screen%20Shot%202020-04-11%20at%209.56.50%20PM.png)

1.3.Check for Duplicate records in the dataset.

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP3/img/Screen%20Shot%202020-04-11%20at%2011.05.15%20PM.png)

**Result**

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP3/img/Screen%20Shot%202020-04-11%20at%2011.03.41%20PM.png)

1.4.Apply Union operation on the dataset and order the output by CountryName alphabetically.

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP3/img/Screen%20Shot%202020-04-11%20at%2011.11.07%20PM.png)

**Result**

 -unoinDf.show()

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP3/img/Screen%20Shot%202020-04-11%20at%2010.07.04%20PM.png)

 -unoinDf.orderBy("Country").show()

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP3/img/Screen%20Shot%202020-04-11%20at%2010.10.32%20PM.png)



1.5.Use Group by Query based on treatment.

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP3/img/Screen%20Shot%202020-04-11%20at%2011.16.41%20PM.png)

**Result**

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP3/img/Screen%20Shot%202020-04-11%20at%209.16.18%20PM.png)

**Part –2:**

2.1.Apply the basic queries related to Joins and aggregate functions(at least 2)

**Join functions:**

I used two different ways to do join function.

join function1:

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP3/img/Screen%20Shot%202020-04-11%20at%209.31.57%20PM.png)

**Result:**
![](https://github.com/scvnq/big-data/blob/master/Module2_ICP3/img/Screen%20Shot%202020-04-11%20at%209.31.36%20PM.png)

join function2:

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP3/img/Screen%20Shot%202020-04-11%20at%209.38.53%20PM.png)

**Result**

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP3/img/Screen%20Shot%202020-04-11%20at%209.39.03%20PM.png)

**Aggregate functions:**

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP3/img/Screen%20Shot%202020-04-11%20at%209.45.02%20PM.png)

**Result:**

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP3/img/Screen%20Shot%202020-04-11%20at%209.44.40%20PM.png)

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP3/img/Screen%20Shot%202020-04-11%20at%209.45.46%20PM.png)

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP3/img/Screen%20Shot%202020-04-11%20at%209.45.32%20PM.png)

2.Write a query to fetch 13th Row in the dataset. 

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP3/img/Screen%20Shot%202020-04-11%20at%209.48.17%20PM.png)

**Result:**

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP3/img/Screen%20Shot%202020-04-11%20at%209.47.56%20PM.png)

**Part –3:(bonus)**

1.Write a parseLine method to split the comma-delimited row and create a Data frame.

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP3/img/Screen%20Shot%202020-04-12%20at%208.54.23%20PM.png)

**Result**

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP3/img/Screen%20Shot%202020-04-12%20at%208.54.32%20PM.png)

### Conclusion:

Understand what are data frames and use it with spark sql.

### References:

https://stackoverflow.com/questions/51689460/select-specific-columns-from-spark-dataframe

https://jaceklaskowski.gitbooks.io/mastering-spark-sql/spark-sql-aggregate-functions.html

https://stackoverflow.com/questions/29704333/spark-load-csv-file-as-dataframe