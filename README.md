# 📘 Employees SQL Project — README

## 📌 Overview  
This project contains a set of SQL queries that demonstrate the creation, manipulation, and updating of an **Employees** database table.  
The file includes practical tasks such as:

- Creating a table  
- Inserting records  
- Altering schema  
- Updating and deleting data  
- Running analytical queries  

This SQL exercise is ideal for beginners and intermediate learners who want to strengthen their database fundamentals with hands-on examples.

---

## 🗂️ What’s Inside (SQL Highlights)

### ✔️ 1. Table Creation  
- Creates an `employees` table with constraints:  
  - `salary > 0`  
  - `age >= 18`  
  - Non-NULL fields  
  - Auto-incrementing `employee_id`

### ✔️ 2. Data Insertion  
- Inserts sample employee records across various departments:  
  - IT, HR, Finance, Operations, Marketing

### ✔️ 3. SQL Tasks Included  
This SQL file includes solutions for:

| Task | Description |
|------|-------------|
| Q1 | Retrieve first name & department |
| Q2 | Increase salary of IT department employees by 10% |
| Q3 | Delete employees older than 34 |
| Q4 | Add a new column `email` |
| Q5 | Rename column `department` → `dept_name` |
| Q6 | Find employees who joined after Jan 1, 2021 |
| Q7 | Convert salary data type from DECIMAL → INTEGER |
| Q8 | List employees ordered by salary (DESC) |
| Q9 | Insert new Marketing employee record |
| Q10 | Increment all employees' age by +1 |

---

## 🛠️ Technologies Used  
- **PostgreSQL** (syntax compatible)  
- SQL constraints (CHECK, PRIMARY KEY)  
- DDL, DML & Querying

---

## ▶️ How to Use  

1. Clone or download the repository.
2. Open **Employees-Project.sql** in:
   - pgAdmin  
   - DBeaver  
   - SQL Shell (psql)  
   - Any PostgreSQL-compatible editor
3. Run the queries **one by one** to understand table evolution.

---

## 📂 File Structure  
```
/SQL-Employees-Project
│── Employees-Project.sql     # Complete SQL exercise file
│── README.md                 # Project documentation
```

---

## 🚀 Learning Outcomes  
By completing this SQL project, you will learn:

- How to create SQL tables with constraints
- How to alter table schema safely
- How to insert, update, and delete records
- How SQL ordering, filtering, and conditions work
- Practical business-style SQL problem solving

---

## 👨‍💻 Author  
Created by **Deepak**  
If you’d like to view the project snapshots, you can also find them on my **LinkedIn** profile.
