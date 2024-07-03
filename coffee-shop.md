- Step 1 : Load data into Power BI Desktop, dataset is a csv file.
- Step 2 : Open power query editor & in view tab under Data preview section, check "column distribution", "column quality" & "show whitespace" options.
- Step 3 : It was observed that there is no columns errors & empty values.
- Step 4 : Then select close&apply to start the visualization process.
- Step 5 : For easier visualization we created a new table by going to table vier , choose home and select new table.
- Step 6 : New tabel was created in which, to make it easier to visualize date and time.
 For creating new table following DAX expression was written;
       ** Date table = CALENDAR(MIN(Transactions[transaction_date]), MAX(Transactions[transaction_date]))**
- Step 7 : creating new columns to make it easier to visualize the date and time.
 For creating new column following DAX expression was written;
       
       **Month = FORMAT('Date table'[Date], "mmm")**
      
       **Month Nub = MONTH('Date table'[Date])**
       
       **Date Year = FORMAT('Date table'[Date],"mmm yyyy")**
       
       **Day Name = FORMAT('Date table'[Date],"ddd")**
       
       **Week Numbeer = WEEKNUM('Date table'[Date],1)**
        
       **Day Number = FORMAT( 'Date table'[Date], "d")**
        
       **Week Day Number = WEEKDAY('Date table'[Date],1)**
       
       **Weekday/Weekend = IF( 'Date table'[Day Name] = "Sun" || 'Date table'[Day Name]="Sat" ,"Weekend","Weekday")**
- Step 8 : Create a relationship between the two tables by going to model veiw the drag the date column from the Date Table to the transaction_date from the Transactions table.
- Step 9 : Adding some shapes  and fromating it make it more relevant to start applying some charts.
- Step 10 : Calculating the KPI's requirments, 
 
 1- calculate the total sales by calculating the sales by multiplying the unit_price and the transaction_qty, and create a new measure with the dax expression;
    
      **Total Sales = SUM(Transactions[Sales])**
  
2- calculate the total orders by creating a new measure with the dax expression;
   
      **Total Orders = DISTINCTCOUNT(Transactions[transaction_id])**

3- calculate the total qty sold; 
   
      **Total qty Sold = SUM(Transactions[transaction_qty])**

- Step 11 : Start visualizing the data we got.

     1- 3 main cards to show the total sales, total orders and the total quality.

     2- date slicer to show the progress in each month.

     3- a day table calender with a tooltip map to show the total sales, total quantity and the total orders in the seleced day.

     4- a dount chart to show the total sales in the weekdays and the weekends.

     5- a stocked bar chart to show the total sales for each location store location.

     6- a stocked column chart that shows the transaction_date and the total sales with an average  sales line.

     7- a stocked bar chart to show the top 10 bestselles products.

     8- a stocked bar chart to show the sales of each product category.

     9- a matrix table to show hour, day name and the total sales with a tooltip to make it easier to read and understand.

    10- a stocked bar chart for total sales ber hour.

    11- a stocked column chart for total sales ber day name.