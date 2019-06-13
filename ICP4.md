**Problem statements:**
1. Create Hive Tables and Perform Queries for Use Case based on Petrol Data. 
2. Create Hive Tables and Perform Queries for Use Case based on Olympics Data.

**Queries and Output:**

SELECT distributer_name,SUM(vol_OUT)  FROM  petrol GROUP  BY distributer_name;
![](https://raw.githubusercontent.com/Tejadevarapalli/bigdataprogramming/master/ICP4/images/1.query1.JPG)
SELECT distributer_id,vol_OUTFROM petrol order by vol_OUT desc limit 10;
![](https://raw.githubusercontent.com/Tejadevarapalli/bigdataprogramming/master/ICP4/images/1.query2.JPG)
 SELECT distributer_id,vol_OUTFROM petrol order by vol_OUT limit 10;
![](https://raw.githubusercontent.com/Tejadevarapalli/bigdataprogramming/master/ICP4/images/1.query3.JPG)
select country,SUM(total) from olympicwhere sport = “Swimming” GROUP BY country;
![](https://raw.githubusercontent.com/Tejadevarapalli/bigdataprogramming/master/ICP4/images/2.query1.JPG)
 select year,SUM(total) from olympicwhere country = “India” GROUP BY year
![](https://raw.githubusercontent.com/Tejadevarapalli/bigdataprogramming/master/ICP4/images/2.query2.JPG)
select country,SUM(total) from olympicGROUP BY country;
![](https://raw.githubusercontent.com/Tejadevarapalli/bigdataprogramming/master/ICP4/images/2.query3.JPG)
select country,SUM(gold) from olympicGROUP BY country;
![](https://raw.githubusercontent.com/Tejadevarapalli/bigdataprogramming/master/ICP4/images/2.query4.JPG)
select distributer_name, Year, (vol_in-vol_out) diff from petrol where (vol_in-vol_out)>500
![](https://raw.githubusercontent.com/Tejadevarapalli/bigdataprogramming/master/ICP4/images/ICP4_USECASE1.JPG)
select Country, year from sports where Total_medals>0 and sport='Shooting' order by year
![](https://raw.githubusercontent.com/Tejadevarapalli/bigdataprogramming/master/ICP4/images/ICP4_USECASE2.JPG)

Bonus:
1. Split the Petrol or Olympics Data and perform a meaningful Join Operation on the Data.
2. Use where clause as condition in both Data

create table olympic1  as select athelete,
age,country,year,closing,sport from olympic;

create table olympic2 as select athelete,
year,gold,silver,bronze,total from olympic;

select a.athelete,a.year,age,country,
total from
olympic1 a join olympic2 b on
a.athelete=b.athelete and a.year=b.year
where country='United States'
![](https://raw.githubusercontent.com/Tejadevarapalli/bigdataprogramming/master/ICP4/images/bonus.JPG)

**My Learning Outcomes:**
Understood DDL and DML operations in HIVE and usage of HIVE.

