# 🍕 SQL Pizza Sales Analysis Project

## 📊 Project Overview
The **Pizza Sales SQL Project** analyzes a pizza restaurant's sales data to uncover key business insights.  
This project uses **SQL queries** to explore total sales, revenue trends, top-selling pizzas, and customer preferences — helping improve data-driven decision-making and restaurant performance.

---

## 🛠️ Tools & Technologies Used
- **SQL** – for data extraction, transformation, and analysis  
- **MySQL / PostgreSQL / SQL Server** – database environment (use whichever applies)  
- **Excel / CSV Dataset** – used as the data source  
- **Power BI / Excel** *(optional)* – for visualization (if applicable)  

---

## 🔍 Key Analysis Performed
Below are the major insights derived through SQL queries:

1. **Total Orders** – Retrieve the total number of pizza orders placed.  
2. **Total Revenue** – Calculate the total sales revenue generated.  
3. **Highest Priced Pizza** – Identify the most expensive pizza on the menu.  
4. **Most Common Pizza Size** – Find which pizza size is ordered most frequently.  
5. **Top 5 Most Ordered Pizzas** – List the top-selling pizza types with their quantities.  
6. **Pizza Category Quantity** – Join tables to calculate the total quantity per pizza category.  
7. **Hourly Order Distribution** – Determine peak ordering hours.  
8. **Category-wise Sales** – Analyze which pizza categories perform best.  
9. **Daily Average Orders** – Group orders by date and calculate daily averages.  
10. **Top 3 Revenue-Generating Pizzas** – Identify the pizzas contributing the most to total revenue.  
11. **Revenue Contribution %** – Calculate each pizza type’s share of total revenue.  
12. **Cumulative Revenue Over Time** – Track how revenue grows throughout the period.  
13. **Top 3 by Category Revenue** – Find top pizzas by revenue within each category.

---

## 🧩 Database Structure
Typical tables used:
- **orders** – order_id, order_date, time  
- **order_details** – order_id, pizza_id, quantity  
- **pizzas** – pizza_id, pizza_type_id, size, price  
- **pizza_types** – pizza_type_id, category, name  

These tables were joined using primary and foreign keys to extract insights efficiently.

---

## 💡 Sample SQL Queries

```sql
-- 1. Total Revenue
SELECT ROUND(SUM(order_details.quantity * pizzas.price), 2) AS Total_Revenue
FROM order_details
JOIN pizzas ON order_details.pizza_id = pizzas.pizza_id;

-- 2. Top 5 Most Ordered Pizzas
SELECT pt.name AS Pizza_Name, SUM(od.quantity) AS Total_Ordered
FROM order_details od
JOIN pizzas p ON od.pizza_id = p.pizza_id
JOIN pizza_types pt ON p.pizza_type_id = pt.pizza_type_id
GROUP BY pt.name
ORDER BY Total_Ordered DESC
LIMIT 5;
# PIZZA-SALES-SQL
