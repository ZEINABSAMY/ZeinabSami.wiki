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
After selecting the data we need we are going to transform the data to power bi.

2-by using the new measure feature we calculated the PROFIT MERGIN the dax expression;

**Profit Margin = (SUM(Query1[Revenue])- SUM(Query1[profit]))/ SUM(Query1[profit])**

3- visualizing the data in 4 main charts:

    1- calculating the average revenue for the weekdays for each hour.

    2- visualizing the sum of riders in each month and having a 2 y-axis lines to show the average profit and the average revenue in each month.

    3- calculating the sum of revene in each season.

    4- visualizing the sum of riders for each type.


