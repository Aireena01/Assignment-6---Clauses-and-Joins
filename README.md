# Assignment-6---Clauses-and-Joins
https://drive.google.com/drive/u/0/folders/10afzMcc8fXOiCfGlvwNxnOcaV-zAg1ke

## 📌 Objective
This assignment focuses on using SQL clauses and different types of joins to retrieve, filter, group, and combine data from multiple tables in a relational database.

## 🛠️ Tools Used
- MySQL Workbench
- MySQL Server

## 📂 Database Tables
The following tables were used:

- `employees`
- `departments`
- `locations`

## 🔹 Clauses Used

### 1. WHERE Clause
Used to filter records based on specified conditions.

```sql
SELECT *
FROM employees
WHERE salary > 30000;
```

### 2. ORDER BY Clause
Used to sort records in ascending or descending order.

```sql
SELECT *
FROM employees
ORDER BY department_id ASC, salary DESC;
```

### 3. GROUP BY Clause
Used to group rows that have the same values.

```sql
SELECT department_id, COUNT(*) AS total_employees
FROM employees
GROUP BY department_id;
```

### 4. HAVING Clause
Used to filter grouped data.

```sql
SELECT department_id, COUNT(*) AS total_employees
FROM employees
GROUP BY department_id
HAVING COUNT(*) < 3;
```

---

## 🔹 Joins

### 1. Inner Join
List employee names, their designations, and department names where employees are assigned to a department.

```sql
SELECT e.employee_name,
       e.designation,
       d.department_name
FROM employees e
INNER JOIN departments d
ON e.department_id = d.department_id;
```

### 2. Left Join
List all departments along with the total number of employees in each department, including departments with no employees.

```sql
SELECT d.department_name,
       COUNT(e.employee_id) AS total_employees
FROM departments d
LEFT JOIN employees e
ON d.department_id = e.department_id
GROUP BY d.department_id, d.department_name;
```

### 3. Right Join
Display all locations along with the names of employees assigned to each location. If no employees are assigned to a location, display NULL for employee name.

```sql
SELECT l.location_name,
       e.employee_name
FROM employees e
RIGHT JOIN locations l
ON e.location_id = l.location_id;
```

---

## ✅ Learning Outcomes

- Applied filtering using `WHERE`.
- Sorted records using `ORDER BY`.
- Grouped data using `GROUP BY`.
- Filtered grouped results using `HAVING`.
- Combined data from multiple tables using:
  - `INNER JOIN`
  - `LEFT JOIN`
  - `RIGHT JOIN`
- Retrieved meaningful insights from relational database tables.

## 📚 Conclusion

This assignment helped in understanding how SQL clauses and joins are used to retrieve, filter, organize, and combine data from multiple tables efficiently. These concepts are fundamental for database querying and data analysis.
