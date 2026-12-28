# Bike-Share Revenue & Rider Analysis | MySQL + Power BI

This project combines two years of bike-share trip records with pricing and cost information to explore rider activity, revenue, and profit patterns.

## Business Questions
- How do revenue and profit vary over time?
- How does demand differ by season and hour?
- How do registered and casual rider groups contribute to usage?
- How do weather and working-day patterns relate to rider activity?

## Tools
- MySQL
- Power BI

## Data Preparation
The SQL script creates a consolidated view by:
1. Combining the two annual rider tables with `UNION ALL`.
2. Converting the date field into a date value.
3. Joining the rider records to the cost table by year.
4. Calculating revenue as riders multiplied by price.
5. Calculating profit as revenue less cost of goods sold.

## Repository Contents
- [SQL view definition](YT_bike_share-main/sql/01.sql)
- [Power BI report and supporting files](YT_bike_share-main/power%20bi/)

## Key SQL Concepts
CTEs, `UNION ALL`, `LEFT JOIN`, date conversion, calculated fields, and views.

## How to Explore
1. Load the source tables referenced in the SQL script into MySQL.
2. Run the view definition to create `bike_share_view`.
3. Connect Power BI to the resulting view.
4. Explore the dashboard by time, season, rider type, and other available dimensions.

## Interpretation
Revenue and profit are calculated measures based on the pricing and cost table. Interpret comparisons in the context of the source data and the assumptions in that table.

## Author
**Mohammed Dalloul**  
Aspiring Junior Data Analyst | SQL | Power BI | Excel | Python
