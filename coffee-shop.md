- Step 1: Load data into Power BI Desktop, the dataset is a CSV file.
- Step 2: Open the power query editor & in the view tab under the Data Preview section, and check the "column distribution", "column quality" & "show whitespace" options.
- Step 3: It was observed that there are no column errors & empty values.
- Step 4: Then select close&apply to start the visualization process.
- Step 5: For easier visualization, we created a new table by going to table view, choosing the home tab, and selecting new table.
- Step 6: A new table was created in which, to make it easier to visualize date and time.
 For creating a new table following DAX expression was written;
       ** Date table = CALENDAR(MIN(Transactions[transaction_date]), MAX(Transactions[transaction_date]))**
- Step 7: Create new columns to make it easier to visualize the date and time.
 For creating a new column following DAX expression was written;
       
       **Month = FORMAT('Date table'[Date], "mmm")**
      
       **Month Nub = MONTH('Date table'[Date])**
       
       **Date Year = FORMAT('Date table'[Date],"mmm yyyy")**
       
       **Day Name = FORMAT('Date table'[Date],"ddd")**
       
       **Week Numbeer = WEEKNUM('Date table'[Date],1)**
        
       **Day Number = FORMAT( 'Date table'[Date], "d")**
        
       **Week Day Number = WEEKDAY('Date table'[Date],1)**
       
       **Weekday/Weekend = IF( 'Date table'[Day Name] = "Sun" || 'Date table'[Day Name]="Sat" ,"Weekend","Weekday")**
- Step 8: Create a relationship between the two tables by going to model view, and dragging the date column from the Date Table to the transaction_date from the Transactions table.
- Step 9: Adding some shapes and formatting it make it more relevant to start applying some charts.
- Step 10: Calculating the KPI's requirements, 
 
 1- calculate the total sales by calculating sales by multiplying the unit_price and the transaction_qty, and create a new measure with the DAX expression;
    
      **Total Sales = SUM(Transactions[Sales])**
  
2- calculate the total orders by creating a new measure with the DAX expression;
   
      **Total Orders = DISTINCTCOUNT(Transactions[transaction_id])**

3- calculate the total qty sold; 
   
      **Total qty Sold = SUM(Transactions[transaction_qty])**

- Step 11: Start visualizing the data we got.

     1- 3 main cards to show the total sales, total orders, and the total quality.

     2- date slicer to show the progress in each month.

     3- a day table calendar with a tooltip map to show the total sales, total quantity, and total orders on the selected day.

     4- a donut chart to show the total sales on the weekdays and the weekends.

     5- a stacked bar chart to show the total sales for each location store location.

     6- a stacked column chart that shows the transaction_date and the total sales with an average sales line.

     7- a stacked bar chart to show the top 10 best-selling products.

     8- a stacked bar chart to show the sales of each product category.

     9- a matrix table to show the hour, day name, and total sales with a tooltip to make it easier to read and understand.

    10- a stacked bar chart for total sales per hour.

    11- a stacked column chart for total sales ber day name.