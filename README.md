# 📊 SQL Sales Data Analysis Project  

## 📌 Project Overview  
This project focuses on analyzing sales data using SQL to extract meaningful business insights.  

The goal is to understand sales performance, customer behavior, and product trends to support better decision-making.

---

## 🗂️ Dataset  
The dataset contains sales transaction data with the following fields:  
- Order ID  
- Product Name  
- Category  
- Quantity  
- Price  
- Customer ID  
- Order Date  

---

## 🎯 Objectives  
- Analyze overall sales performance  
- Identify top-performing products  
- Understand customer purchasing patterns  
- Evaluate sales trends over time  

---

## 🛠️ Tools Used  
- SQL  

---

## 📊 Key SQL Queries  

### 1. Total Revenue
```sql
SELECT SUM(quantity * price) AS total_revenue
FROM sales;
```

### 2. Top-Selling Products
```sql
SELECT product_name, SUM(quantity) AS total_sold
FROM sales
GROUP BY product_name
ORDER BY total_sold DESC;
```

### 3. Sales by Category
```sql
SELECT category, SUM(quantity * price) AS revenue
FROM sales
GROUP BY category
ORDER BY revenue DESC;
```

### 4. Customer Purchase Analysis
```sql
SELECT customer_id, SUM(quantity * price) AS total_spent
FROM sales
GROUP BY customer_id
ORDER BY total_spent DESC;
```

### 5. Monthly Sales Trend
```sql
SELECT 
    DATE_TRUNC('month', order_date) AS month,
    SUM(quantity * price) AS revenue
FROM sales
GROUP BY month
ORDER BY month;
```

## 📈 Key Insights
- Certain products consistently generate the highest sales
- A small group of customers contributes the most revenue
- Some categories outperform others significantly
- Sales trends can help predict future demand

---

## ✅ Conclusion
- This project demonstrates the use of SQL for data analysis, including querying, aggregation, and extracting actionable business insights.

--- 

## 🚀 Future Improvements
- Add more complex queries (joins, subqueries)
- Connect SQL to Power BI for dashboard visualization
- Use larger, real-world datasets