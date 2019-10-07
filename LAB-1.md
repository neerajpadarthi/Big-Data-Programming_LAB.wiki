Name : Hari Yadav
Class Id: 15
 
 
Introduction
This lab assignment deals with understanding the concepts of hadoop - map reduce and also implementing a map reduce algorithm to find the mutual friends concept. The second part deals with comparison of Hbase and Cassandra based on a use case and user own data set.

Objective
1. Implement MapReduce algorithm for finding Facebook common friends problem and run the MapReduce job on Apache Hadoop. Show your implementation through map-reduce diagram
Approach
First, take the input as discussed in the use case as "A -> B C D, B -> A C D E, C -> A B D E, D -> A B C E, E -> B C D" Then in map phase find the mutual friends of two people. Group them based on the mutual pair key and finally reduce them to get the mutual friends list.
Workflow
Create a mapper class as shown in the code snippet below. Each line of the input file is split based on "tab". Then its length is computed = 2, where the first part is source or base user and the rest of the split is considered as list of friends of the user. Then the keys are prepared as (A,B) or (B,A) based on the integer values of A & B in the input.
![mapper](https://github.com/hbyadav/BigData/blob/master/lab1/mapPrograme.png)
 
Create a reducer class where the data is grouped based on the key values (A,B) or (B,C) and their list of friends as produced. Then finally reduced to find the mutual friends of (A,B).
 ![reducer](https://github.com/hbyadav/BigData/blob/master/lab1/reduceProgram.png)
A main method which acts as a driver to set mapper and reducer class which takes the input and produces the output.
![main method](https://github.com/hbyadav/BigData/blob/master/lab1/mainMethod.png) 

Data set and Parameter
The input file for this can be found at https://github.com/hbyadav/BigData/blob/master/lab1/input/fbMutualFriendIp.txt


Evaluation

Hadoop map reduce is very efficient in finding the common/mutual friends of two users when their list of friends are grouped together and filtered using reduce operation

conclusion

Representing the mutual friends problem using the map reduce diagram  
![](https://github.com/hbyadav/BigData/blob/master/lab1/mapping%20conclusion.png)


## Hive

* Create Table

![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/Hive/1.png)

* Insert Data

![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/Hive/2.png)

* Q1: Find the distinct Currencies and their MIN, MAX and AVG values.

![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/Hive/3.png)

* Q2: Number of restaurants for each city

![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/Hive/4.png)

* Q3: Finding the distinct cities

![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/Hive/5.png)

* Q4: Each city and its no of restaurants

![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/Hive/6.png)

* Q5: Finding the costly restaurant in each city

![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/Hive/7.png)

* Q6: Getting cities like '%Vizag%'

![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/Hive/8.png)

* Q7: Categorizing the restaurants based on their price    

![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/Hive/9.png)

* Q8: Concat the city and code

![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/Hive/10.png)

* Q9: Converting the array to string and comparing the cuisines like INDIAN

![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/Hive/11.png)

* Q10: Number of cuisines greater than 3 which are offered by restaurants

 ![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/Hive/12.png)


## SOLR

* Schema

![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/Solr/schema.png)

* Q1: Find the people with Height 185.0

![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/Solr/1.png)

* Q2: Finding the people with Gender 'M' and Publisher is 'DC'

![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/Solr/2.png)

* Q3: Finding the people with a height between 190 to 200

![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/Solr/3.png)

* Q4: Applying boost operator for the publisher DC Comics

![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/Solr/4.png)

* Q5: Applying a sort on the returned data

![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/Solr/5.png)

* Q6: Highlighting Name and Age for the query returned Data

![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/Solr/6.png)

* Q7: Displaying the 2 details for the name as Agent

![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/Solr/7.png)

* Q8: Counting the number of records for F gender

![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/Solr/8.png)

* Q9: Using Facet to get the count of 170 CM people when Gender is F

![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/Solr/9.png)

* Q10: Using Facet with gender as Female

![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/Solr/10.png)
