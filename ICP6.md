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

Import the dataset to the schema

![](https://github.com/scvnq/big-data/blob/master/ICP6/img/Screen%20Shot%202020-03-03%20at%2010.41.06%20AM.png)

show in the solr

![](https://github.com/scvnq/big-data/blob/master/ICP6/img/Screen%20Shot%202020-03-03%20at%2010.41.38%20AM.png)

query 
![](https://github.com/scvnq/big-data/blob/master/ICP6/img/Screen%20Shot%202020-03-03%20at%2010.42.04%20AM.png)