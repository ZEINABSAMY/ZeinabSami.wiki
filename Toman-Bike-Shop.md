1- By using microsoft SQL server to make the upcomming query;

**with cte as(**

**select * from bike_share_yr_0**

**union**

**select * from bike_share_yr_1)**

**select dteday,**

**season,**


**cte.yr,**

**weekday,**

**rider_type,**

**riders,**

**price,**

**COGS,**

**hr,**

**price * riders as Revenue,**

**(price * riders) - COGS as profit**

**from cte**

**left join cost_table c**

**on c.yr = cte.yr**
2-by using the new measure feature we calculated the PROFIT MERGIN the dax expression;

**Profit Margin = (SUM(Query1[Revenue])- SUM(Query1[profit]))/ SUM(Query1[profit])**

3- visualizing the data by showing the AVERAGE REVENUE for the days of the week for each hour, 
