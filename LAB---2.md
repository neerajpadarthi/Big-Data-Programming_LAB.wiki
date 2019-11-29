# BigData Programming LAB - 2 

## Team Members:
* Neeraj Padarthi - 19
* Hiresh Jakkala - 11
* Hari Y - 29

# Task -2 

## Objective

* Spark Data Frames
* Datasets:
* 1.FIFA World Cup:https://www.kaggle.com/abecklas/fifa-world-cup#WorldCupMatches.csv
* 2.Kickstarter Projects https://www.kaggle.com/kemical/kickstarter-projectsa.
* Create a Spark DataFrame using one of the datasets and try to use all different StructType.
* b.Perform   10 intuitive questions in   Dataset   (e.g.: pattern recognition,   topic discussion, most important terms, etc.). Use your innovation to think out of the box. 
* c.Perform any 5 queries in Spark RDD’s and Spark  Data  Frames.  Compare the results. (  for  e.g. Selecting  no  of  times  Brazil  won  the  World Cup, Selecting  the Argentina WorldCup statistics, etc)

## Loading and modifying columns names in Data Frame

![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/lab2/2-1.png)

![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/lab2/2-2.png)

## Running 10 Queries 

###  Query 1: Find the number of games played in each Year
![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/lab2/2-3.png)

###  Query 2: Finding the distinct stadium in the world cup dataset
![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/lab2/2-4.png)

###  Query 3: Find the top 10 maximum people attended stadiums
![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/lab2/2-5.png)

###  Query 4: Finding the Win Conditions and their distributions
![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/lab2/2-6.png)

###  Query 5: Sum of home goals scored and grouped by home team country 
![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/lab2/2-7.png)

###  Query 6: Sum of home goals scored in each phasing stage
![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/lab2/2-8.png)

###  Query 7: Display the max Home goals scored year wise
![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/lab2/2-9.png)

###  Query 8: pairing stage-wise matches with Away_Team
![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/lab2/2-10.png)

###  Query 9: Count the total no. of matches played in 2010 
![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/lab2/2-11.png)

###  Query 10: Describing mean, max, min of the Home_Team_Goals
![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/lab2/2-12.png)


## Loading the DataSet and creating RDD, Schema and converting the RDD to a data frame

![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/lab2/7-1.png)
![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/lab2/7-2.png)

## Running 5 Queries RDD vs Data Frame

### Query 1 : For each Stadium finding out the no of goals
![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/lab2/7-3.png)
![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/lab2/7-4.png)
### Query 2 : Filter USA Countries
![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/lab2/7-5.png)
### Query 3 : Displaying the distinct Winners
![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/lab2/7-6.png)
![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/lab2/7-7.png)
### Query 4 : Displaying the records where Country and Winner is same
![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/lab2/7-8.png)
![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/lab2/7-9.png)
### Query 5 : Total People Attended in Each Year
![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/lab2/7-10.png)
![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/lab2/7-11.png)

## RDD VS DataFrames 
![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/lab2/7-12.png)








