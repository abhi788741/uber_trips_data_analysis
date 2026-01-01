# 🚀 Uber trips data analysis (Power BI Project)
# Project Overview -
This project is about analysis of uber trips data to understand ride patterns, demand trends, and overall revenue using Power BI.
The goal is to convert raw trips data into meaningful insights that can support business decisions.

# Business Problem -
Uber wants to know:
1. Which locations is generating highest & lowest revenue?
2. How is revenue performance day by day?
3. Customers prefering for which payment type most?
4. Trips duration Vs total revenue?

# Dataset Description -
The dataset consists of 2 files:
1. location data-
   - location id
   - location name
2. trips data-
   - trip id
   - pickup & drop date, time
   - fare amount
   - surge fair
   - payment type
   - passenger count
   - Pickup & Drop location ID

# Tools Used -
Power BI
  1. Power query editor
  2. Data transformation
  3. Data modeling 
  4. Measures & DAX queries
  5. KPIs, slicers & filters
  6. Charts & visuals
  7. Dashboard Design

# Challenges -
In power query editor pickup date & drop date columns are in text format while converting the datatype to date column faced the errors in 60% of rows.

# Solution -
Successfully handled the data by "using locale" method in power query editor to handle these errors and convert the columns in stadard format.

# Insights -
1. Last day of month generating highest revenue than others.
2. Top 10 locations that is performing top in generating the revenue.
3. 97% of customers are prefering for one payment type only than others.
4. Analyze the KPI like Targete revenue Vs actual revenue.
5. Top 10 locations that have with highest passengers.

# Result -
1. Clean the unstrctured data and handle the incosistencies in data.
2. Identified the locations that generating highest & lowest revenue.
3. Helped to show that which day is generating more revenue.
4. Created relationship between duration, revenue and location.
5. Showcased that the customers prefering for which payment type.
6. Build the interactive dashboard.
