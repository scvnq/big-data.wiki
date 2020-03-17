
**Chen Sun #16**
### Lesson Title: Apache SparkLesson 
### Description: Apache Spark Introduction
### Task:

**Task 1: Spark Programming**
Write a spark program with an interesting use case using text data as the input and program should have at least Two Spark Transformations and Two Spark Actions. Present your use case in map reduce paradigm as shown below (for word count).

**Task 2: Secondary Sorting in Map Reduce**
Secondary sorting is used to sort the values in the reducer phase. Take any input of your interest and perform secondary sorting on it.

### Configurations
* IntelliJ
* Apache Spark

### Result:

**Task 1 :Word Count**

Read from input file and sort it inside SparkContext. Split the space and map each word inside Map. After that reduce part is use to counts number of words.

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP1/img/Screen%20Shot%202020-03-17%20at%2011.10.08%20AM.png)

Input File

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP1/img/Screen%20Shot%202020-03-17%20at%2011.12.53%20AM.png)

Output:

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP1/img/Screen%20Shot%202020-03-17%20at%2011.17.33%20AM.png)
![](https://github.com/scvnq/big-data/blob/master/Module2_ICP1/img/Screen%20Shot%202020-03-17%20at%2011.18.02%20AM.png)

**Task 2 Secondary Sorting**

In this case we also need read from input file, and put it into SparkContext. Separate file by comma and map two values. Next we group it by key and map it.

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP1/img/Screen%20Shot%202020-03-17%20at%2011.25.08%20AM.png)

input 

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP1/img/Screen%20Shot%202020-03-17%20at%2011.38.16%20AM.png)

output

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP1/img/Screen%20Shot%202020-03-17%20at%2011.38.27%20AM.png)

### Conclusion

There were some problems configuring scala at first, and problems have been saved .

### References
https://stdatalabs.com/2017/02/mapreduce-vs-spark-secondary-sor/

https://www.quora.com/What-is-secondary-sort-in-Hadoop-and-how-does-it-work

https://www.oreilly.com/library/view/data-algorithms/9781491906170/ch01.html

