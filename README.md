# 🗄️ SQL Assignment – Basic Queries

![SQL](https://img.shields.io/badge/SQL-MySQL-blue)
![Level](https://img.shields.io/badge/Level-Beginner-green)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

---

## 📌 Overview

This repository contains a **Basic SQL Assignment** covering fundamental database operations like:

* Data Retrieval 📊
* Filtering 🔍
* Sorting 📈
* Aggregation 📉
* Data Manipulation (UPDATE, DELETE) ✏️

📂 Source File: 

---

## 🎯 Concepts Covered

✔ SELECT Statements
✔ WHERE Clause
✔ ORDER BY, LIMIT, OFFSET
✔ Aggregate Functions (COUNT, AVG, MAX, MIN)
✔ UPDATE & DELETE Queries
✔ DISTINCT & Filtering

---

## 📚 Questions Covered

### 🔹 Data Retrieval

* Fetch all customers
* Show customer names and cities
* Customers from Mumbai

### 🔹 Filtering & Conditions

* Orders after a specific date
* Products priced above ₹5000
* Products between ₹2000–₹6000
* Customers from Mumbai OR Chennai

### 🔹 Data Manipulation

* Update customer city
* Delete an order

### 🔹 Aggregate Functions

* Count total customers
* Average order amount
* Highest & lowest values
* Total money spent

---

## 💻 Sample Queries

### 🔍 Fetch All Customers

```sql
SELECT * FROM retaildb_1.customers;
```

---

### 🏙️ Customers from Mumbai

```sql
SELECT * FROM retaildb_1.customers
WHERE city = 'Mumbai';
```

---

### 💰 Products Above ₹5000

```sql
SELECT * FROM retaildb_1.products
WHERE price > 5000;
```

---

### 📊 Count Total Customers

```sql
SELECT COUNT(*) AS total_customers
FROM retaildb_1.customers;
```

---

### 📈 Average Order Amount

```sql
SELECT AVG(total_amount) AS average_order_amount
FROM retaildb_1.orders;
```

---

## 🧪 Output Insights

📌 According to the assignment screenshots:

* Total customers in system: **15** (shown on page 3)
* Highest order amount recorded: visible in query result (page 7)
* Products filtered correctly using conditions (page 2 & 5)

---

## 🛠️ How to Run

1. Install MySQL / any SQL tool (e.g., MySQL Workbench)
2. Create database:

```sql
CREATE DATABASE retaildb_1;
```

3. Import tables (customers, products, orders)
4. Run queries from the assignment

---

## ✨ Features

✔ Beginner-friendly queries
✔ Real-world retail database example
✔ Step-by-step query solutions
✔ Includes screenshots for output verification

---

## 📈 Learning Outcomes

After completing this assignment, you will:

* Understand SQL basics 🧠
* Write efficient queries ⚡
* Work with real datasets 📊
* Perform data analysis using SQL

---

## 🤝 Contributing

Feel free to:

* Improve queries
* Add joins & advanced queries
* Optimize performance

---

## 📬 Contact

For any queries or suggestions, feel free to connect!

---

⭐ If you found this helpful, don’t forget to **star the repo!**
