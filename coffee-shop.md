- Step 1 : Load data into Power BI Desktop, dataset is a csv file.
- Step 2 : Open power query editor & in view tab under Data preview section, check "column distribution", "column quality" & "show whitespace" options.
- Step 3 : It was observed that there is no columns errors & empty values.
- Step 4 : Then select close&apply to start the visualization process.
- Step 5 : For easier visualization we created a new table by going to table vier , choose home and select new table.
- Step 6 : New tabel was created in which, to make it easier to visualize date and time.
 For creating new table following DAX expression was written;
          Date table = CALENDAR(MIN(Transactions[transaction_date]), MAX(Transactions[transaction_date]))
- Step 7 : creating new columns to show month name and number.
 For creating new column following DAX expression was written;
          Month = FORMAT('Date table'[Date], "mmm")
          Month Nub = MONTH('Date table'[Date])
- Step 8 :
- Step 1 :
- Step 1 : 
- Step 1 :
- Step 1 : 
- Step 1 :
- Step 1 :
- Step 1 :