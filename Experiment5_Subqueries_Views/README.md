# Experiment 5: Subqueries and Views

## AIM

To study and implement subqueries and views.

## THEORY

### Subqueries

A subquery is a query inside another SQL query and is embedded in:

- WHERE clause
- HAVING clause
- FROM clause

**Types:**

- **Single-row subquery**: Sub queries can also return more than one value. Such results should be made use along with the operators IN and ANY.
- **Multiple-row subquery**: Here more than one subquery is used. These multiple sub queries are combined by means of AND and OR keywords.
- **Correlated subquery**: A subquery is evaluated once for the entire parent statement whereas a correlated subquery is evaluated once per row processed by the parent statement.

**Example:**

```sql
SELECT * FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```

### Views

A view is a virtual table based on the result of an SQL SELECT query.

**Create View:**

```sql
CREATE VIEW view_name AS
SELECT column1, column2
FROM table_name
WHERE condition;
```

**Drop View:**

```sql
DROP VIEW view_name;
```

---

## **Question 1**

Write a SQL query to find all the orders issued by the salesman 'Paul Adam'. Return ord_no, purch_amt, ord_date, customer_id and salesman_id.

```sql
SELECT o.ord_no, o.purch_amt, o.ord_date, o.customer_id, o.salesman_id
FROM orders o, salesman s
WHERE o.salesman_id = s.salesman_id
AND s.name = 'Paul Adam';
```

**Output:**

<img width="1027" height="327" alt="image" src="https://github.com/user-attachments/assets/fbc802cd-2f5d-4654-8fec-bde15d898c91" />

---

## **Question 2**

Write a SQL query to retrieve all columns from the CUSTOMERS table for customers whose Address is Delhi and age is below 30.

```sql
SELECT *
FROM CUSTOMERS
WHERE ADDRESS = 'Delhi'
AND AGE < 30
ORDER BY ID;
```

**Output:**

<img width="907" height="322" alt="image" src="https://github.com/user-attachments/assets/148f21b0-1750-4cc1-8dff-69f8618ff247" />

---

## **Question 3**

Write a query to display all the customers whose ID is the difference between the salesperson ID of Mc Lyon and 2001.

```sql
SELECT *
FROM customer
WHERE customer_id = (
    SELECT salesman_id - 2001
    FROM salesman
    WHERE name = 'Mc Lyon'
);
```

**Output:**

<img width="908" height="245" alt="image" src="https://github.com/user-attachments/assets/8240201e-0232-4c20-aa41-b433298e6729" />

---

## **Question 4**

Write a SQL query to find salespeople who had more than one customer. Return salesman_id and name.

```sql
SELECT s.salesman_id, s.name
FROM salesman s
JOIN customer c
ON s.salesman_id = c.salesman_id
GROUP BY s.salesman_id, s.name
HAVING COUNT(c.customer_id) > 1;
```

**Output:**

<img width="652" height="372" alt="image" src="https://github.com/user-attachments/assets/9869d9aa-1361-4ad8-8eae-4297ac8ebdc3" />

---

## **Question 5**

Write a SQL query to retrieve all columns from the CUSTOMERS table for customers whose salary is greater than $4500.

```sql
SELECT *
FROM CUSTOMERS
WHERE SALARY > 4500;
```

**Output:**

<img width="872" height="327" alt="image" src="https://github.com/user-attachments/assets/1d0aa1ea-3f6b-4820-8dfd-f0990b867fc0" />

---

## **Question 6**

Write a SQL query to retrieve the names of customers who have a phone number that is not shared with any other customer.

```sql
SELECT name
FROM customer
WHERE phone IN (
    SELECT phone
    FROM customer
    GROUP BY phone
    HAVING COUNT(*) = 1
);
```

**Output:**

<img width="872" height="327" alt="image" src="https://github.com/user-attachments/assets/4b0b2161-52d3-4d3b-a47f-99a48ff4f361" />

---

## **Question 7**

Write a SQL query that retrieves the names of students and their corresponding grades, where the grade is equal to the maximum grade achieved in each subject.

```sql
SELECT student_name, grade
FROM GRADES g
WHERE grade = (
    SELECT MAX(grade)
    FROM GRADES
    WHERE subject = g.subject
);
```

**Output:**

<img width="917" height="350" alt="image" src="https://github.com/user-attachments/assets/c0646582-8a9a-4c9e-8ed4-2139c2361f96" />

---

## **Question 8**

Write a SQL query to find the order values greater than the average order value of 10th October 2012. Return ord_no, purch_amt, ord_date, customer_id and salesman_id.

Note: Date should be in yyyy-mm-dd format.

```sql
SELECT *
FROM ORDERS
WHERE purch_amt > (
    SELECT AVG(purch_amt)
    FROM ORDERS
    WHERE ord_date = '2012-10-10'
);
```

**Output:**

<img width="943" height="305" alt="image" src="https://github.com/user-attachments/assets/9b13cc99-f53d-4ef0-9d27-ac7ee97e31e9" />

---

## **Question 9**

Write a SQL query to identify customers whose city is different from the city of the customer with the highest ID.

```sql
SELECT *
FROM customer
WHERE city != (
    SELECT city
    FROM customer
    WHERE id = (SELECT MAX(id) FROM customer)
);
```

**Output:**

<img width="943" height="305" alt="image" src="https://github.com/user-attachments/assets/f6d93f9a-f498-4bcf-a19e-d7fc35f99872" />

---

## **Question 10**

Write a SQL query to retrieve all columns from the CUSTOMERS table for customers whose salary is equal to $1500.

```sql
SELECT *
FROM CUSTOMERS
WHERE SALARY = 1500;
```

**Output:**
<img width="947" height="338" alt="image" src="https://github.com/user-attachments/assets/455b9e3b-2903-4681-8a60-a0ac1a3a9069" />


---

## RESULT

Thus, the SQL queries to implement subqueries and views have been executed successfully.
