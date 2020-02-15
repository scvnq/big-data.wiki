**Chen Sun #16**

## Goal:

Suppose we have a pxq matrix M, whose element in row i and column j will be denoted m_{ij} and a qxr matrix N whose element in row j and column k is donated by n_{jk} then the product P = MN will be pxr matrix P whose element in row i and column k will be donated by p_{ik}, where P(i,k) = m_{ij} * n_{jk}.

Create a Map-Reduce Program to perform the task of matrix multiplication

## Code:

### Map

In the map phase, we need to prepare the data. The element Mij from matrix M is marked as p <key, value>, key=" I,k", (where k=1,2... ,p), value="M:j,Mij"; Identify the element Nij from matrix N as m <key, value> form, key="k,j" (where k=1,2... ,m), value="N: I,Nij".
After processing, we get he same key (" I,j"). In the value, the element can be distinguished from matrix M or matrix N and the specific position.

![](https://github.com/scvnq/big-data/blob/master/ICP3/document/img/Screen%20Shot%202020-02-14%20at%207.26.47%20PM.png)

### Reduce:

The data pair in key (I,j) is its position in matrix P, row I, column j.
Value is look like (x:y,z), just find the same two elements of y from different matrices (x is M and N),then multiply z, and add the sum

![](https://github.com/scvnq/big-data/blob/master/ICP3/document/img/Screen%20Shot%202020-02-14%20at%207.27.18%20PM.png)

### Result: 

**Input:**

![](https://github.com/scvnq/big-data/blob/master/ICP3/document/img/Screen%20Shot%202020-02-14%20at%207.29.46%20PM.png)

![](https://github.com/scvnq/big-data/blob/master/ICP3/document/img/Screen%20Shot%202020-02-14%20at%207.29.56%20PM.png)

**Output:**

![](https://github.com/scvnq/big-data/blob/master/ICP3/document/img/Screen%20Shot%202020-02-14%20at%207.30.18%20PM.png)

### Conclusion:

Learn more algorithms about MapReduce.
But, when the data volume is large, it is easy to cause memory overflow, so for large matrix operation, we also need other methods.