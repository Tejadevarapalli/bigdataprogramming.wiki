# In Class Programming: 5

## Problem Statements:

1. Use Sqoop to import and export mySQL Tables to HDFS.
2. Create Hive Tables through HQL Script , Use Sqoop to import and export tables to Relational Databases.
3. Perform three queries from databases.

## Part-1:
**1**
CREATED DATABASE OFFICE AND CREATE A TABLE STAFF
![](https://raw.githubusercontent.com/Tejadevarapalli/bigdataprogramming/master/ICP5/images/1.1.JPG)
**2**
INSERT ROWS
![](https://raw.githubusercontent.com/Tejadevarapalli/bigdataprogramming/master/ICP5/images/1.2.JPG)
**3**
SQOOP IMPORT FROM SQL TO HADOOP
![](https://raw.githubusercontent.com/Tejadevarapalli/bigdataprogramming/master/ICP5/images/1.3.JPG)
**4**
FILE IN HDFS
![](https://raw.githubusercontent.com/Tejadevarapalli/bigdataprogramming/master/ICP5/images/1.4.JPG)
**5**
SQOOP IMPORT FROM SQL TO TARGET DIR
![](https://raw.githubusercontent.com/Tejadevarapalli/bigdataprogramming/master/ICP5/images/1.5.JPG)
**6**
TARGET LOCATION DIR
![](https://raw.githubusercontent.com/Tejadevarapalli/bigdataprogramming/master/ICP5/images/1.6.JPG)
**7**
TRUNCATE TABLE
![](https://raw.githubusercontent.com/Tejadevarapalli/bigdataprogramming/master/ICP5/images/1.7.JPG)
**8**
EXPORT FROM HDFS TO MYSQL
![](https://raw.githubusercontent.com/Tejadevarapalli/bigdataprogramming/master/ICP5/images/1.8.JPG)

**PART-2**
**1**
USING .HQL SCRIPT TO CREATE TABLE EMPLOYEE AND LOAD DATA INTO IT.
![](https://raw.githubusercontent.com/Tejadevarapalli/bigdataprogramming/master/ICP5/images/2.1.JPG)
**2**
HIVE TABLE IN HDFS STORAGE
![](https://raw.githubusercontent.com/Tejadevarapalli/bigdataprogramming/master/ICP5/images/2.2.JPG)
**3**
HIVE TABLE EMP WITH SERDE
![](https://raw.githubusercontent.com/Tejadevarapalli/bigdataprogramming/master/ICP5/images/2.3.JPG)
**4**
LOADING DATA TO EMP FROM HDFS
![](https://raw.githubusercontent.com/Tejadevarapalli/bigdataprogramming/master/ICP5/images/2.4.JPG)
**5**
NEW TABLE IN MYSQL
![](https://raw.githubusercontent.com/Tejadevarapalli/bigdataprogramming/master/ICP5/images/2.5.JPG)
**6**
EXPORT TABLE DATA FROM HIVE TO SQL
![](https://raw.githubusercontent.com/Tejadevarapalli/bigdataprogramming/master/ICP5/images/2.6.JPG)


**PART-3**
using shakespeare.txt as input file
**2**
created a table and imported data from the local shakespeare file to hive docs table.
![](https://raw.githubusercontent.com/Tejadevarapalli/bigdataprogramming/master/ICP5/images/3.2.PNG)
**3 Queries**
**3**
**word count**
count of each word in the file
![](https://raw.githubusercontent.com/Tejadevarapalli/bigdataprogramming/master/ICP5/images/3.3.PNG)
**4**
**Statistics**
using command analyze we are pulling the statistics of the file (numrows,totalsize,rawdatasize)
![](https://raw.githubusercontent.com/Tejadevarapalli/bigdataprogramming/master/ICP5/images/3.4.PNG)
**5**
**Identifying pattern**
Using hive QL pattern matching is applied in word counts table.
![](https://raw.githubusercontent.com/Tejadevarapalli/bigdataprogramming/master/ICP5/images/3.5.PNG)

**MY Learning outcomes**
1. Understood the different way to use Sqoop command, and also gained good knowledge data transfer from sql to hive, Hadoop vice versa.


