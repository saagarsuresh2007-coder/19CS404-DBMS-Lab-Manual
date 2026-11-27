just leave the output part empty ill put screen shots there
# Experiment 4: Aggregate Functions, Group By and Having Clause

## AIM
To study and implement aggregate functions, GROUP BY, and HAVING clause with suitable examples.

## THEORY

### Aggregate Functions
These perform calculations on a set of values and return a single value.

- **MIN()** – Smallest value
- **MAX()** – Largest value
- **COUNT()** – Number of rows
- **SUM()** – Total of values
- **AVG()** – Average of values

**Syntax:**
```sql
SELECT AGG_FUNC(column_name) FROM table_name WHERE condition;
```

### GROUP BY
Groups records with the same values in specified columns.

**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name;
```

### HAVING
Filters the grouped records based on aggregate conditions.

**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

---

**Question 1**

Create an Employee table with EmployeeID, EmployeeName, Department, Salary, and City. Insert eight records into the table and display all the records.

```sql
CREATE TABLE Employee (
EmployeeID INT PRIMARY KEY,
EmployeeName VARCHAR(50),
Department VARCHAR(30),
Salary INT,
City VARCHAR(30)
);

INSERT INTO Employee VALUES
(1, 'Arun', 'IT', 50000, 'Chennai'),
(2, 'Priya', 'HR', 40000, 'Chennai'),
(3, 'Rahul', 'IT', 60000, 'Bangalore'),
(4, 'Divya', 'HR', 45000, 'Chennai'),
(5, 'Karthik', 'Sales', 35000, 'Bangalore'),
(6, 'Meena', 'Sales', 55000, 'Chennai'),
(7, 'Sanjay', 'IT', 70000, 'Hyderabad'),
(8, 'Anu', 'HR', 50000, 'Bangalore');

SELECT * FROM Employee;
```

**Output:**

<img width="1190" height="722" alt="image" src="https://github.com/user-attachments/assets/18a3e42c-ad85-41d3-85d0-150f3f095162" />


---

**Question 2**

Write an SQL query to display the minimum salary of employees using the MIN() aggregate function.

```sql
SELECT MIN(Salary) AS Minimum_Salary
FROM Employee;
```

**Output:**

<img width="1190" height="722" alt="image" src="https://github.com/user-attachments/assets/114357cb-faf7-4847-b5f7-b5934ced9b6e" />


---

**Question 3**

Write an SQL query to display the maximum salary of employees using the MAX() aggregate function.

```sql
SELECT MAX(Salary) AS Maximum_Salary
FROM Employee;
```

**Output:**

<img width="882" height="612" alt="image" src="https://github.com/user-attachments/assets/766acf50-99a9-46c5-8734-66b11b53df3e" />


---

**Question 4**

Write an SQL query to count the total number of employees using the COUNT() aggregate function.

```sql
SELECT COUNT(*) AS Total_Employees
FROM Employee;
```

**Output:**

<img width="882" height="612" alt="image" src="https://github.com/user-attachments/assets/6e7f1486-85d5-4627-b0da-2a6ed22c9395" />


---

**Question 5**

Write an SQL query to calculate the total salary of all employees using the SUM() aggregate function.

```sql
SELECT SUM(Salary) AS Total_Salary
FROM Employee;
```

**Output:**

<img width="747" height="653" alt="image" src="https://github.com/user-attachments/assets/29153c8b-b1f5-4462-90ff-a1b41e96e487" />


---

**Question 6**

Write an SQL query to calculate the average salary of all employees using the AVG() aggregate function.

```sql
SELECT AVG(Salary) AS Average_Salary
FROM Employee;
```

**Output:**

<img width="675" height="342" alt="image" src="https://github.com/user-attachments/assets/99bde7a9-6346-4536-8be9-1e30f894ef42" />


---

**Question 7**

Write an SQL query to display the number of employees working in each department using the GROUP BY clause.

```sql
SELECT Department, COUNT(*) AS Total_Employees
FROM Employee
GROUP BY Department;
```

**Output:**

<img width="808" height="415" alt="image" src="https://github.com/user-attachments/assets/40a01027-5600-4e6b-8911-47683cad315a" />


---

**Question 8**

Write an SQL query to display the average salary of employees in each department using the GROUP BY clause.

```sql
SELECT Department, AVG(Salary) AS Average_Salary
FROM Employee
GROUP BY Department;
```

**Output:**

<img width="796" height="398" alt="image" src="https://github.com/user-attachments/assets/a3343f23-4214-42c1-a531-3043a242f8a2" />


---

**Question 9**

Write an SQL query to display departments having more than two employees using the GROUP BY and HAVING clauses.

```sql
SELECT Department, COUNT(*) AS Total_Employees
FROM Employee
GROUP BY Department
HAVING COUNT(*) > 2;
```

**Output:**
<img width="847" height="513" alt="image" src="https://github.com/user-attachments/assets/98b35511-bdff-4269-ba15-a8c047652898" />


---

**Question 10**

Write an SQL query to display departments whose average salary is greater than 45000 using the GROUP BY and HAVING clauses.

```sql
SELECT Department, AVG(Salary) AS Average_Salary
FROM Employee
GROUP BY Department
HAVING AVG(Salary) > 45000;
```

**Output:**

<img width="777" height="435" alt="image" src="https://github.com/user-attachments/assets/deeb076e-df7f-4017-907b-b04d48be53ad" />


---

## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
