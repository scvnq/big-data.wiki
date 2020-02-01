**Lesson Title:** Installation/Cloudera / HueLesson 

**Description:** Installation of Cloudera and visualize data with HueLesson

**Goal**
* Use the given dataset
* Load it in hadoop hdfs
* Use the secondfile
* Append it to the first file
* Visualize file with Hue
* View the first and last lines(approximately 5) of merged dataset using appropriate hdfs commands
* Create a new text file and load it into hdfs and try to append all three datasets.

**Step:**

Load it in hadoop hdfs

**hadoop fs -put '/home/cloudera/Desktop/word_list.txt' /user/hadoop**
 
**hadoop fs -ls /user/hadoop**

Then, we can see the .txt file was uploaded successfully.

![](https://github.com/scvnq/big-data/blob/master/image1/Screen%20Shot%202020-02-01%20at%202.54.16%20AM.png)

**use hadoop fs - cat to show the txt**

![](https://github.com/scvnq/big-data/blob/master/image1/Screen%20Shot%202020-01-29%20at%2011.11.10%20PM.png)

![](https://github.com/scvnq/big-data/blob/master/image1/Screen%20Shot%202020-01-29%20at%2011.11.37%20PM.png)

**Visualize file with Hue**

![](https://github.com/scvnq/big-data/blob/master/image1/Screen%20Shot%202020-01-29%20at%2011.09.12%20PM.png)

Append it to the first file:

**hdfs dfs -appendToFile '/home/cloudera/Desktop/1.txt' /user/hadoop/word_list.txt**

We can found the result that the number of words in the word_list.txt file has changed(33584 instead of 16792.

![](https://github.com/scvnq/big-data/blob/master/image1/Screen%20Shot%202020-02-01%20at%203.06.03%20AM.png)

View the first and last lines(approximately 5) of merged dataset using appropriate hdfs commands

Get the head and tail from the shakespeare.txt

**hadoop fs -cat /user/hadoop/shakespeare.txt | head** 

![](https://github.com/scvnq/big-data/blob/master/image1/Screen%20Shot%202020-01-29%20at%2011.15.51%20PM.png)

**hadoop fs -cat tail /user/hadoop/shakespeare.txt**

![](https://github.com/scvnq/big-data/blob/master/image1/Screen%20Shot%202020-01-29%20at%2011.16.34%20PM.png)

Create a new text file and load it into hdfs and try to append all three datasets.

Merge tail and head to a new txt file named tailfile, and then append all three datasets.

**hdfs dfs -appendToFile '/home/cloudera/Desktop/tailfile' /user/hadoop/word_list.txt**

**hadoop fs -cat /user/hadoop/word_list.txt**

We can found the result that the number of words in the word_list.txt file has changed(5623773 instead of 33584).

![](https://github.com/scvnq/big-data/blob/master/image1/Screen%20Shot%202020-01-29%20at%2011.11.37%20PM.png)

![](https://github.com/scvnq/big-data/blob/master/image1/Screen%20Shot%202020-02-01%20at%203.26.37%20AM.png)