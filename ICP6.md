**Chen Sun #16**

### Lesson Title: Solr & LuceneLesson 

### Description: Parallel Indexing : Solr and LuceneLesson 

### Task: Execute any 5 queries on the given dataset (films and books) 

### Task1:

**Created collection for FILMS datase and run 5 different queries**

Instancedir and collection 

•solrctl instancedir --create films /tmp/films

•solrctl collection --create films

![](https://github.com/scvnq/big-data/blob/master/ICP6/img/Screen%20Shot%202020-03-02%20at%202.39.28%20PM.png)

Edit Schema 

•ls /tmp/films/conf/

•gedit/tmp/films/conf/schema.xml

![](https://github.com/scvnq/big-data/blob/master/ICP6/img/Screen%20Shot%202020-03-02%20at%202.44.51%20PM.png)

I edited schema like this:

I added the "require =false" to <name=_s>, in order to the value can be null.

![](https://github.com/scvnq/big-data/blob/master/ICP6/img/Screen%20Shot%202020-03-06%20at%206.51.14%20PM.png)

Import the dataset to the schema

![](https://github.com/scvnq/big-data/blob/master/ICP6/img/Screen%20Shot%202020-03-03%20at%2010.41.06%20AM.png)

show in the solr

![](https://github.com/scvnq/big-data/blob/master/ICP6/img/Screen%20Shot%202020-03-03%20at%2010.41.38%20AM.png)

5 queries

1.

![](https://github.com/scvnq/big-data/blob/master/ICP6/img/Screen%20Shot%202020-03-03%20at%2010.42.04%20AM.png)

2.select the data which initial release data from 2002-1-1 to 2007-3-2

![](https://github.com/scvnq/big-data/blob/master/ICP6/img/Screen%20Shot%202020-03-06%20at%206.29.47%20PM.png)

3.select the data which id:0 to 150

![](https://github.com/scvnq/big-data/blob/master/ICP6/img/Screen%20Shot%202020-03-06%20at%206.34.13%20PM.png)

4.select the data which directed by "Gray Lonnon"

![](https://github.com/scvnq/big-data/blob/master/ICP6/img/Screen%20Shot%202020-03-06%20at%206.31.34%20PM.png)

5.select the data which genre is Japanese Movie drama

![](https://github.com/scvnq/big-data/blob/master/ICP6/img/Screen%20Shot%202020-03-06%20at%206.32.50%20PM.png)

Task2:

Created collection for Books datase and run 5 different queries

Similar step to create collection 

![](https://github.com/scvnq/big-data/blob/master/ICP6/img/Screen%20Shot%202020-03-06%20at%207.21.29%20PM.png)

![](https://github.com/scvnq/big-data/blob/master/ICP6/img/Screen%20Shot%202020-03-06%20at%207.24.20%20PM.png)

![](https://github.com/scvnq/big-data/blob/master/ICP6/img/Screen%20Shot%202020-03-06%20at%207.31.15%20PM.png)

Import the book dataset data to the schema 

![](https://github.com/scvnq/big-data/blob/master/ICP6/img/Screen%20Shot%202020-03-06%20at%207.47.34%20PM.png)

5 queries

1.select the book which the author is [George  Marti]

![](https://github.com/scvnq/big-data/blob/master/ICP6/img/Screen%20Shot%202020-03-06%20at%207.53.58%20PM.png)

2.select the book which the price is from 2 to 8

![](https://github.com/scvnq/big-data/blob/master/ICP6/img/Screen%20Shot%202020-03-06%20at%207.59.30%20PM.png)

3.select the book which is out of stock 

![](https://github.com/scvnq/big-data/blob/master/ICP6/img/Screen%20Shot%202020-03-06%20at%208.01.16%20PM.png)

4.select the book which the genre belong to fantasy

![](https://github.com/scvnq/big-data/blob/master/ICP6/img/Screen%20Shot%202020-03-06%20at%208.03.51%20PM.png)

5.select start=3 row=8

![](https://github.com/scvnq/big-data/blob/master/ICP6/img/Screen%20Shot%202020-03-06%20at%208.05.52%20PM.png)

Conclusion:

In this ICP ,the most difficult edit the schema.We didn't know how to edit the schema to match the dataset. Finally, I completed it.
