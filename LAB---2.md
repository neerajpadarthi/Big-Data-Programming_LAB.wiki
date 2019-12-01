# BigData Programming LAB - 2 

## Team Members:
* Neeraj Padarthi - 19
* Hiresh Jakkala - 11
* Hari Yadav - 29


# Task -1
<Strong>Introduction:</Strong><br><br>
This lab assignment consists of finding Facebook mutual friends using Spark as the first part.
<br><br>
<Strong>Objective:</Strong><br>
1. MapReduce algorithm for finding Facebook common friends on Apache Spark<br>

<Strong>Approach:</Strong><br>
First, take the input as discussed in the use case as "A -> B C D, B -> A C D E, C -> A B D E, D -> A B C E, E -> B C D" Then in map phase find the mutual friends of two people. Group them based on the mutual pair key and finally reduce them to get the mutual friends list.

<Strong>Workflow:</Strong><br>
Create a mapper class as shown in the code snippet below. Each line of the input file is split based on "". Then its length is computed = 2, where the first part is source or base user and the rest of the split is considered as list of friends of the user. Then the keys are prepared as (A,B) or (B,A) based on the integer values of A & B in the input.
![mapper](https://github.com/hbyadav/BigData/blob/master/BigDataLabAssignment2/MutualFriendCode.png)
 
Create a reducer class where the data is grouped based on the key values (A,B) or (B,C) and their list of friends as produced. Then finally reduced to find the mutual friends of (A,B).

A main method which acts as a driver to set mapper and reducer class which takes the input and produces the output.<br>

Data set and Parameter
The input file for this can be found at https://github.com/hbyadav/BigData/blob/master/BigDataLabAssignment2/facebook_combined.txt


<Strong>Evaluation</Strong> <br>

Map reduce is very efficient in finding the common/mutual friends of two users when their list of friends are grouped together and filtered using reduce operation
<br>

<Strong>Output:</Strong> <br>
The snapshot for the output is given below<br>
![mapper](https://github.com/hbyadav/BigData/blob/master/BigDataLabAssignment2/Screen%20Shot%202019-11-29%20at%206.21.43%20PM.png)

<Strong>conclusion</Strong>

Representing the mutual friends problem using the map reduce diagram:<br>
![](https://github.com/hbyadav/BigData/blob/master/lab1/mapping%20conclusion.png)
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


# Task - 3
### Perform Word-Count on Twitter Streaming Data using Spark.

* “tweepy” Package which we found on a Python Twitter developer site.
* Twitter developer credentials to quickly grab the Twitter stream
* The json.loads() method to find that “lang” key in the JSON version of the tweet.
* collecting up Apache Spark Streaming to an incoming Twitter Stream
* Filtering the tweets on a particular keywords
* Capturing the tweets and filtering the tweets on specific keywords which are sports-related which are:-
1.'sport'
2.'cricket'
3.'football'
4.'baseball'
5.'badminton'
6.'golf'
7.'hockey'
8.'tennis' 
* Next step is to parse the incoming JSON and filtered using key lookup for keywords used and checked for existence of those key words
* Writing that final filtered stream out to the console(3rd Question - Socket.ipynb) which starting writing into loclhost:5551 and waits for the client connection 
* Now, we will run the py(3rd Question - Word Count.ipynb) which creates a connection to the server
* Here, we created a temporary table by following the below logic which is
1. Did a flatmap operation on the dstreams and did split operation on the space characters.
2. Now, filtered the words started with a hash tag '#'
3. Did map operation to convert into lower case and created a tuple with values as 1
4. Called a tweet function which creates a named tuple and on this we registered a temporary table 
* Then performed the word count for the hashtags in the window range.

![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/lab2/3-1.png)
![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/lab2/3-2.png)
![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/lab2/3-3.png)
![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/lab2/3-4.png)

# Task -4 Spark Graphx Task (Optional)
### Data Set Choosen -  Word Game Dataset

* Perform Page Rank
* State importance of using graphx on the chosen dataset
* In the given dataset, after removing the duplicated rows in the selected columns we split the data into vertices and edges. 
* For vertices, we have chosen author,id,word2,source,sourceID
* For edges, we have chosen id as src,word2 as DST, source as the source and grouped with id,word2, source
* The importance of using graphs is given the edge src and DST, we are going to find how associated is one group to another.
* There is a field called weight which determines that group 1 and group 2 are the columns that we consider as source and destination.

![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/lab2/4-1.png)
![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/lab2/4-2.png)
![](https://github.com/neerajpadarthi/Big-Data-Programming_LAB/blob/master/Documentation/lab2/4-3.png)


 













