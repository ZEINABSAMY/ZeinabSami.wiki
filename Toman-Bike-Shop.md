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
