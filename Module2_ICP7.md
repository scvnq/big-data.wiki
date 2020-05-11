**Chen Sun #16**

### Lesson Title: Apache SparkMLIB

### Description: Apache Spark MLib

1.Clustering

2.Classification

3.Regression

4.Recommendation

### Task:

**1.Classification:**

a.Naïve Bayes

b.Decision Tree

c.Random Forest

**2.Clustering:**

KMeans

**3.Regression:**

a.Linear Regression

b.Logistic Regression

### Tools:

Spark

IntelliJ

Code and Result:

**Task1:**

**a.Naïve Bayes**

Load data, split it into training and test sets

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP7/1-A.png)

**Output:**

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP7/1-A-1.png)

Execute #Predictions, #Accuracy, #Report

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP7/1-A-2.png)

**b.Decision Tree**

Load data, split it into training and test sets, train on the first dataset, and then evaluate on the held-out test set.

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP7/1-B.png)

Execute #Predictions, #Accuracy, #Report

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP7/1-BB.png)

**Output:**

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP7/1-B-1.png)

**c.Random Forest**

Load dataset, split it into training and test sets, train on the first dataset, and then evaluate on the held-out test set. adding metadata to the DataFrame.

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP7/1-C.png)

**Output:**

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP7/1-C-1.png)

**Task2:**

**KMeans**

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP7/2.png)

**Output**

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP7/2-1.png)

**Task3:**
a.Linear Regression

 Load a sample dataset, execute a training algorithm on this training data using a static method in the algorithm object, and make predictions with the resulting model to compute the training error.

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP7/3-A.png)

b.Logistic Regression

Load  dataset, split it into train and test, and use LogisticRegressionWithLBFGS to fit a logistic regression model. Then the model is evaluated against the test dataset and saved to disk.

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP7/3-b.png)

**Output:**

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP7/3-b-1.png)

### Limitations:
None

### References:

https://spark.apache.org/docs/latest/ml-classification-regression.html