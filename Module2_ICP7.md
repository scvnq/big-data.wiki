**Chen Sun #16**

### Lesson Title: Apache SparkMLIB

### Description: Apache Spark MLib

1.Clustering:group observations into meaningful  groups.

2.Classification:predict class from observations

3.Regression:predict value from observations.

### Task:

**1.Classification:**

a.Naïve Bayes b.Decision Tree c.Random Forest

**2.Clustering:**

KMeans

**3.Regression:**

a.Linear Regression b.Logistic Regression

**Bonus(Precision. Recall, and F1-score have been done for each task):**

1. Show confusion matrix for any machine learning algorithm

2. Calculate Precision. Recall, and F1-score

3. Inference on custom data for any algorithm of your own. 

### Tools:

Pyspark

### Overview:
MLlib is an Apache Spark component focusingonmachine learning:
•MLlib is Spark’s core MLlibrary

•Developed by MLbase team in AMPLab

•80+ contributions from variousorganization

•Support Scala, Python, and JavaAPIs

Code and Result:

**Task1:**

**a.Naïve Bayes**

NaiveBayes implements multinomial naive Bayes. It takes an RDD of LabeledPoint and an optional smoothing parameter lambda as input, an optional model type parameter (default is “multinomial”), and outputs a NaiveBayesModel, which can be used for evaluation and prediction.

Load data, split it into training and test sets

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP7/1-A.png)

**Output:**

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP7/1-A-1.png)

Execute #Predictions, #Accuracy, #Report

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP7/1-A-2.png)

**b.Decision Tree**

The decision tree is a greedy algorithm that performs a recursive binary partitioning of the feature space. The tree predicts the same label for each bottommost (leaf) partition. Each partition is chosen greedily by selecting the best split from a set of possible splits, in order to maximize the information gain at a tree node

Load data, split it into training and test sets, train on the first dataset, and then evaluate on the held-out test set.

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP7/1-B.png)

Execute #Predictions, #Accuracy, #Report

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP7/1-BB.png)

**Output:**

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP7/1-B-1.png)

#Predictions, #Accuracy, #Report

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP7/1-B-2.png)

**c.Random Forest**

Random forests are ensembles of decision trees. Random forests are one of the most successful machine learning models for classification and regression. They combine many decision trees in order to reduce the risk of overfitting

Load dataset, split it into training and test sets, train on the first dataset, and then evaluate on the held-out test set. adding metadata to the DataFrame.

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP7/1-C.png)

**Output:**

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP7/1-C-1.png)

Execute #Predictions, #Accuracy, #Report

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP7/1-C-2.png)


**Task2:**

**KMeans**

Use the KMeans object to cluster the data into two clusters. The number of desired clusters is passed to the algorithm. We then compute Within Set Sum of Squared Error.

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP7/2.png)


**Output**

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP7/2-1.png)


**Task3:**
a.Linear Regression

 Load a sample dataset, execute a training algorithm on this training data using a static method in the algorithm object, and make predictions with the resulting model to compute the training error.

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP7/3-A.png)


Output:
![](https://github.com/scvnq/big-data/blob/master/Module2_ICP7/3-A-1.png)

b.Logistic Regression

Load  dataset, split it into train and test, and use Logistic Regression to fit a logistic regression model. Then the model is evaluated against the test dataset and saved to disk.

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP7/3-b.png)


**Output:**

![](https://github.com/scvnq/big-data/blob/master/Module2_ICP7/3-b-1.png)

**Bonus(Precision. Recall, and F1-score have been done for each task)**

### Limitations:
None

### References:

https://spark.apache.org/docs/latest/ml-classification-regression.html
https://stackoverflow.com/questions/53583199/pyspark-error-unsupported-class-file-major-version-55
https://scikit-learn.org/stable/modules/generated/sklearn.cluster.KMeans.html