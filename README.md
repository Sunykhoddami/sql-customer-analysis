# Customer Purchase Behavior Analysis using SQL

## 📊 Project Overview
This project analyzes customer purchase behavior using SQL to identify returning and high-value customers.  
The analysis focuses on order frequency, total spending, and purchase timelines to support customer retention insights.

The project is implemented using SQLite and includes real-world analytical SQL queries such as GROUP BY, HAVING, and Window Functions.

---

## 🧱 Database Schema

### users
- user_id (INTEGER, Primary Key)
- signup_date (DATE)

### orders
- order_id (INTEGER, Primary Key)
- user_id (INTEGER, Foreign Key)
- order_date (DATE)
- amount (INTEGER)

---

## 🔍 Key Business Questions

- Which customers are returning customers?
- How many orders has each customer placed?
- What is the total spending per customer?
- What are the first and last purchase dates?
- Which customers are considered high-value?

---

## 🧠 SQL Techniques Used

- JOIN
- GROUP BY & HAVING
- Aggregate Functions (SUM, COUNT, MIN, MAX)
- Window Functions (ROW_NUMBER)
- Subqueries

---

## ⭐ Sample Analysis Query

Identify high-value returning customers:
```sql
SELECT
user_id,
COUNT(*) AS total_orders,
SUM(amount) AS total_spent,
MIN(order_date) AS first_order,
MAX(order_date) AS last_order
FROM orders
GROUP BY user_id
HAVING COUNT(*) > 1;
 Sunykhoddami> Github