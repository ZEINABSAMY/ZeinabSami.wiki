1- Importing the data to Excel and checking for null values or miswritten data.

2- calculating the total score for all students;

    **=SUM([@[writing score]],[@[reading score]],[@[math score]])**

2- Grouping the students by a calculated column called grad;

    **=IFS(I2<100,"F",I2<150,"D",I2<200,"C",I2<250,"B",I2<300,"A")**

3- creating Povit Tables and slicers.

4- Dashboarding the data.