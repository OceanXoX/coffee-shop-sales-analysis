# Coffee Shop Sales Analysis
A sorted dataset using python and SQL

## Project Overview
Analysis of **~149,000 coffee shop orders** (worth **$698,812.33** in total sales) across three new york locations. This answers 3 important business questions:

1. **Which products** are sold the most?
2. **What time of day** are the shops busiest?
3. **How does each store** compare to one another? 

---

## Tools i used:

* **Python (Pandas):** Data cleaning by checking the data for blank/missing values and creating a 'revenue' column ('quantity x price').
* **SQL (SQLite):** Grouped and sorted the 149,000 rows to calculate the most sold product, busiest hours, and compared the store locations
* **Google Sheets:** Turned the SQL tables into bar and line charts.

---

## Discoveries

* **Best selling products:** The top 5 products bring in 51.4% of revenue to these businesses ($358,870.75). **Barista espresso** is the #1 moneymaker at **$91,406.20** (29,943 cups sold). Even though fewer cups than Gourmet Brewed Coffee, it has brought in $21,371.60 more.
* **Busiest Hours:** Orders quickly climb from 6AM and peak between 8AM and 10AM across all three shops so queues are faster during the peak.
* **Store locations:** All three shops perform exceptionally well. But **Hell's Kitchen** has made the most revenue, then followed by **Astoria** ($232,243.91) and **Lower Manhattan** made the least revenue out of the three ($230,057.25). However, customers in Lower Manhattan spend more per order (**$4.81 on average**).

---

## Recommendations

1. **Extra staff should be assigned to the morning rush:** Schedule more baristas between **7:30AM* and 10:30AM** across all three shops, making queues move faster during the peak.
2. **Offer morning deals:** pair popular coffees with pastries in Hell's Kitchen and Astoria to raise their average customer spends closer to Lower Manhattan's $4.81.

## Charts
*(Blue = Units Sold, Red = Total Revenue)*

![Top products](<Top products.png>)


---
![Customers by Hour of the day](hourly_sales.png)

---

![Total Revenue per store](<Store Performance.png>)

## Code screenshots

![Python Data Cleaning](<Python code.png>)

![SQL Store Performance](<SQL code Store performance.png>)
![SQL Best Products](<SQL code best products.png>)
![SQL Hourly Sales](<SQL code hourly sales.png>)
