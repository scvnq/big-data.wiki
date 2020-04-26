**Chen Sun:#16**

### Lesson Title: Graph Frames and GraphX

### Lesson Description: Distributed Collection of Data

### In class exercise:

1.Import the dataset as a csv file and create data frames directly on import than create graph out of the data frame created.

2.Concatenate chunks into list & convert to DataFrame

3.Remove duplicates

4.Name Columns

5.Output DataFrame

6.Create vertices

7.Show some vertices

8.Show some edges

9.Vertex in-Degree

10.Vertex out-Degree

11.Apply the motif findings.

### Tools:

IntelliJ

### Code and Result:

**1.Import the dataset as a csv file and create data frames directly on import than create graph out of the data frame created.**

First step, I updated the build.sbt file with scala version and graphframes. I used scala 2.11, spark 2.4, so I downloaded
 
_libraryDependencies += "graphframes" % "graphframes" % "0.7.0-spark2.4-s_2.11"_

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP5/Screen%20Shot%202020-04-25%20at%2010.52.02%20PM.png)

Next, import csv file from the local, and show the trip table.

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP5/Screen%20Shot%202020-04-26%20at%2011.01.20%20AM.png)

**Result:**

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP5/Screen%20Shot%202020-04-26%20at%2011.08.42%20AM.png)

**2.Concatenate chunks into list & convert to DataFrame**

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP5/Screen%20Shot%202020-04-25%20at%2011.45.51%20PM.png)

**Result:**

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP5/Screen%20Shot%202020-04-26%20at%2011.12.02%20AM.png)

**3.Remove duplicates**

I used distinct to show the trip table

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP5/Screen%20Shot%202020-04-26%20at%2011.13.07%20AM.png)

**Result:**

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP5/Screen%20Shot%202020-04-26%20at%2011.15.53%20AM.png)

**4.Name Columns**

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP5/Screen%20Shot%202020-04-26%20at%2011.17.20%20AM.png)

**Result:**

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP5/Screen%20Shot%202020-04-26%20at%2011.18.16%20AM.png)

**5.Output DataFrame**
  *  6.Create vertices
*    7.Show some vertices
*    8.Show some edges
*    9.Vertex in-Degree 
*    10.Vertex out-Degree

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP5/Screen%20Shot%202020-04-26%20at%2011.44.57%20AM.png)

**Results:**

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP5/Screen%20Shot%202020-04-26%20at%2011.47.18%20AM.png)

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP5/Screen%20Shot%202020-04-26%20at%2011.47.18%20AM.png)

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP5/Screen%20Shot%202020-04-26%20at%2011.35.51%20AM.png)

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP5/Screen%20Shot%202020-04-26%20at%2011.36.08%20AM.png)

**11.Apply the motif findings.**

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP5/Screen%20Shot%202020-04-26%20at%2011.41.18%20AM.png)

**Results:**
![](https://github.com/scvnq/big-data/blob/master/Module2_ICP5/Screen%20Shot%202020-04-26%20at%2011.36.28%20AM.png)

### References:

https://spark-packages.org/package/graphframes/graphframes

https://stackoverflow.com/questions/40328948/java-lang-nosuchmethoderror-scala-predef-refarrayops/40330029

https://sparkbyexamples.com/spark/using-lit-and-typedlit-to-add-a-literal-or-constant-to-spark-dataframe/

https://spark.apache.org/docs/latest/graphx-programming-guide.html
