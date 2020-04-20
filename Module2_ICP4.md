**Chen Sun:#16**

### Lesson Title: Apache SparkStreaming

### Lesson Description: Apache Spark Streaming

### In class exercise:

**1.Spark Streaming using Log File Generator:**

Spark Streaming using log file generator. Use the instructions in the slides

**2.Spark Streaming for TCP Socket:** 

Write a spark word count program of Spark Streaming received from a data server listening on a TCP socket.

### Tools

1.IntelliJ

2.Apache Spark

3.Netcat

### Code and Result:

**1.Spark Streaming using Log File Generator**

Step1, Divided the sb.txt file to 30 .txt files. I divide the file by random.

Step2, Log file generation, the log txt file will be generated into the Directory named log.

Step3, Stream read logs and word counting.

These two classes have to work together.

This is File class to divid the sb.txt.

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP4/img/Screen%20Shot%202020-04-19%20at%203.18.04%20PM.png)

This is Stream to do read logs and word count

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP4/img/Screen%20Shot%202020-04-19%20at%203.19.17%20PM.png)

**Output:**

I got 30 log.txt files

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP4/img/Screen%20Shot%202020-04-19%20at%203.20.58%20PM.png)

Just one work-count example  of the log txt files.

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP4/img/Screen%20Shot%202020-04-19%20at%203.20.01%20PM.png)

**2.Spark Streamingfor TCP Socket:**

Step1, Run the Netcat tool in the terminal.

Type nc–l –p port 9999

Step2, Input some texts

**Input:**

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP4/img/Screen%20Shot%202020-04-19%20at%203.38.42%20PM.png)

Step3, At the same time, I run the NetworkWordCount.

Spark Streaming received from a data server listening on a TCP socket.

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP4/img/Screen%20Shot%202020-04-19%20at%203.54.34%20PM.png)

**Output:**

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP4/img/Screen%20Shot%202020-04-19%20at%203.38.13%20PM.png)

### Conclusion

Netcat and stream need to run together. Find log generation solution take some times.

### References

https://chrisalbon.com/scala/basics/random_integer_between_two_values/

https://spark.apache.org/docs/2.2.0/streaming-programming-guide.html