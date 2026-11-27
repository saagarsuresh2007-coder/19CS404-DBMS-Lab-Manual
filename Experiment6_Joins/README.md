**# Experiment 6: Joins

## AIM
To study and implement different types of joins.

## THEORY

SQL Joins are used to combine records from two or more tables based on a related column.

### 1. INNER JOIN
Returns records with matching values in both tables.

**Syntax:**
```sql
SELECT columns
FROM table1
INNER JOIN table2
ON table1.column = table2.column;
```

### 2. LEFT JOIN
Returns all records from the left table, and matched records from the right.

**Syntax:**

```sql
SELECT columns
FROM table1
LEFT JOIN table2
ON table1.column = table2.column;
```
### 3. RIGHT JOIN
Returns all records from the right table, and matched records from the left.

**Syntax:**

```sql
SELECT columns
FROM table1
RIGHT JOIN table2
ON table1.column = table2.column;
```
### 4. FULL OUTER JOIN
Returns all records when there is a match in either left or right table.

**Syntax:**

```sql
SELECT columns
FROM table1
FULL OUTER JOIN table2
ON table1.column = table2.column;
```

**Question 1**
--
-- Paste Question 1 here

```sql
-- Paste your SQL code below for Question 1
```

**Output:**

![Output1](output.png)

**Question 2**
---
-- Paste Question 2 here

```sql
-- Paste your SQL code below for Question 2
```

**Output:**

![Output2](output.png)

**Question 3**
---
-- Paste Question 3 here

```sql
-- Paste your SQL code below for Question 3
```

**Output:**

![Output3](output.png)

**Question 4**
---
-- Paste Question 4 here

```sql
-- Paste your SQL code below for Question 4
```

**Output:**

![Output4](output.png)

**Question 5**
---
-- Paste Question 5 here

```sql
-- Paste your SQL code below for Question 5
```

**Output:**

![Output5](output.png)

**Question 6**
---
-- Paste Question 6 here

```sql
-- Paste your SQL code below for Question 6
```

**Output:**

![Output6](output.png)

**Question 7**
---
-- Paste Question 7 here

```sql
-- Paste your SQL code below for Question 7
```

**Output:**

![Output7](output.png)

**Question 8**
---
-- Paste Question 8 here

```sql
-- Paste your SQL code below for Question 8
```

**Output:**

![Output8](output.png)

**Question 9**
---
-- Paste Question 9 here

```sql
-- Paste your SQL code below for Question 9
```

**Output:**

![Output9](output.png)

**Question 10**# Experiment 6: Joins

## AIM
To study and implement different types of joins.

## THEORY

SQL Joins are used to combine records from two or more tables based on a related column.

### 1. INNER JOIN
Returns records with matching values in both tables.

**Syntax:**
```sql
SELECT columns
FROM table1
INNER JOIN table2
ON table1.column = table2.column;
```

### 2. LEFT JOIN
Returns all records from the left table, and matched records from the right.

**Syntax:**
```sql
SELECT columns
FROM table1
LEFT JOIN table2
ON table1.column = table2.column;
```

### 3. RIGHT JOIN
Returns all records from the right table, and matched records from the left.

**Syntax:**
```sql
SELECT columns
FROM table1
RIGHT JOIN table2
ON table1.column = table2.column;
```

### 4. FULL OUTER JOIN
Returns all records when there is a match in either left or right table.

**Syntax:**
```sql
SELECT columns
FROM table1
FULL OUTER JOIN table2
ON table1.column = table2.column;
```

**Question 1**

Write a SQL query to find the salesperson and customer who reside in the same city. Return Salesman, cust_name and city.

```sql
SELECT s.name AS Salesman, c.cust_name, s.city
FROM salesman s
INNER JOIN customer c
ON s.city = c.city
ORDER BY s.salesman_id, c.customer_id;
```

**Output:**

<img width="1373" height="263" alt="image" src="https://github.com/user-attachments/assets/5e360810-b7aa-41dd-8c4b-a1fba4f578b8" />

---

**Question 2**

Write a SQL query to locate salespeople who do not live in the same city as their customers and have received a commission of more than 12%. Return Customer Name, customer city, Salesman, salesman city and commission.

```sql
SELECT c.cust_name AS "Customer Name",
       c.city,
       s.name AS Salesman,
       s.city,
       s.commission
FROM customer c
INNER JOIN salesman s
ON c.salesman_id = s.salesman_id
WHERE c.city <> s.city
AND s.commission > 0.12;
```

**Output:**

<img width="1158" height="255" alt="image" src="https://github.com/user-attachments/assets/f49902f5-8c1e-4cc4-bdb7-ba612a7881d7" />


---

**Question 3**

Write a SQL query to find the details of an order. Return ord_no, ord_date, purch_amt, Customer Name, grade, Salesman and commission.

```sql
SELECT o.ord_no,
       o.ord_date,
       o.purch_amt,
       c.cust_name AS "Customer Name",
       c.grade,
       s.name AS Salesman,
       s.commission
FROM orders o
INNER JOIN customer c
ON o.customer_id = c.customer_id
INNER JOIN salesman s
ON o.salesman_id = s.salesman_id;
```

**Output:**

<img width="1075" height="317" alt="image" src="https://github.com/user-attachments/assets/db68612e-6195-4b26-a2a0-b38387528bf3" />


---

**Question 4**

Write a SQL statement to make a report with customer name, city, order number, order date and order amount in ascending order according to the order date. Include customers who have not placed an order.

```sql
SELECT c.cust_name,
       c.city,
       o.ord_no,
       o.ord_date,
       o.purch_amt AS "Order Amount"
FROM customer c
LEFT JOIN orders o
ON c.customer_id = o.customer_id
ORDER BY o.ord_date ASC;
```

**Output:**

 <img width="1073" height="648" alt="image" src="https://github.com/user-attachments/assets/dfaccad3-92e3-45d8-aa45-93ed5f0b9eab" />


---

**Question 5**

Write a SQL query to select the nurse ID and department name for a nurse whose first name is David and last name is Moore.

```sql
SELECT n.nurse_id, d.department_name
FROM nurses n
INNER JOIN departments d
ON n.department_id = d.department_id
WHERE n.first_name = 'David'
AND n.last_name = 'Moore';
```

**Output:**

 <img width="1073" height="648" alt="image" src="https://github.com/user-attachments/assets/a05dd2db-abf8-4c5d-a677-9b0de97940c8" />


---

**Question 6**

Write a SQL query to select the names of salespeople who have customers in New York. Use a LEFT JOIN on salesman_id.

```sql
SELECT s.name
FROM salesman s
LEFT JOIN customer c
ON s.salesman_id = c.salesman_id
WHERE c.city = 'New York';
```

**Output:**

 <img width="1387" height="786" alt="image" src="https://github.com/user-attachments/assets/70203b20-0ec3-4809-b681-0e9e24a61b0b" />


---

**Question 7**

Write a SQL query to find the salesperson and customer represented by them. Return Customer Name, city, Salesman and commission.

```sql
SELECT c.cust_name AS "Customer Name",
       c.city,
       s.name AS Salesman,
       s.commission
FROM customer c
INNER JOIN salesman s
ON c.salesman_id = s.salesman_id;
```

**Output:**


---

**Question 8**

Write a SQL query to find patients whose doctor is John Smith.

```sql
SELECT p.*
FROM patients p
INNER JOIN doctors d
ON p.doctor_id = d.doctor_id
WHERE d.first_name = 'John'
AND d.last_name = 'Smith';
```

**Output:**

 <img width="742" height="253" alt="image" src="https://github.com/user-attachments/assets/1c9a9f93-6dd9-4d7c-b03f-cb5ce16c965a" />


---

**Question 9**

Write a SQL query to display the first name of patients and all surgery details for patients whose date of birth is after 1990-01-01.

```sql
SELECT p.first_name, s.*
FROM patients p
INNER JOIN surgeries s
ON p.patient_id = s.patient_id
WHERE p.date_of_birth > '1990-01-01';
```

**Output:**

<img width="732" height="458" alt="image" src="https://github.com/user-attachments/assets/e1b01ce7-e324-4710-a776-9fd102edd883" />


---

**Question 10**

Write a SQL query to display all salesman details for salespeople associated with the customer named Fabian Johns.

```sql
SELECT s.*
FROM salesman s
LEFT JOIN customer c
ON s.salesman_id = c.salesman_id
WHERE c.cust_name = 'Fabian Johns';
```

**Output:**

<img width="1178" height="745" alt="image" src="https://github.com/user-attachments/assets/ec7d3d28-77fb-45b0-b299-dcb40f900380" />


## RESULT
Thus, the SQL queries to implement different types of joins have been executed successfully.



## RESULT
Thus, the SQL queries to implement different types of joins have been executed successfully.**
