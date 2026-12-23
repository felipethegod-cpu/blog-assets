
docker pull mysql:latest
docker run --name mysql-local -e MYSQL_ROOT_PASSWORD=1234 -e MYSQL_DATABASE=study_db -p 3306:3306 -d mysql:latest
docker exec -it mysql-local mysql -uroot -p
1234








```sql
-- Drop tables if they already exist

DROP TABLE IF EXISTS Sales;
DROP TABLE IF EXISTS Employees;
-- Create the Sales table

CREATE TABLE Sales (
SaleID INT PRIMARY KEY AUTO_INCREMENT,
SalesPersonID INT,
SalesAmount DECIMAL(10, 2)
);

-- Create the Employees table (for the recursive CTE example)

CREATE TABLE Employees (
EmployeeID INT PRIMARY KEY AUTO_INCREMENT,
ManagerID INT,
EmployeeName VARCHAR(100)
);

-- Insert synthetic data into the Sales table

INSERT INTO Sales (SalesPersonID, SalesAmount) VALUES
(1, 12000.50),
(1, 1500.75),
(2, 7000.00),
(2, 3000.00),
(3, 8000.00),
(3, 2500.00),
(4, 2000.00);

-- Insert synthetic data into the Employees table

INSERT INTO Employees (EmployeeID, ManagerID, EmployeeName) VALUES

(1, NULL, 'Alice'),

(2, 1, 'Bob'),

(3, 1, 'Charlie'),

(4, 2, 'David'),

(5, 3, 'Eva'),

(6, 3, 'Frank');
```


#### 1. Improved Readability


```sql
-- Query 1: Using CTE for readability

WITH SalesData AS (

SELECT SalesPersonID, SUM(SalesAmount) AS TotalSales

FROM Sales

GROUP BY SalesPersonID

),

HighSales AS (

SELECT SalesPersonID, TotalSales

FROM SalesData

WHERE TotalSales > 10000

)

SELECT SalesPersonID, TotalSales

FROM HighSales;
```



```sql
-- Query 2: Equivalent query using nested subqueries for readability

SELECT SalesPersonID, TotalSales

FROM (

SELECT SalesPersonID, SUM(SalesAmount) AS TotalSales

FROM Sales

GROUP BY SalesPersonID

) AS SalesData

WHERE TotalSales > 10000;

```


#### 2. Reusability and Maintainability

```sql
-- Query 3: Using CTE for reusability and maintainability

WITH SalesData AS (

SELECT SalesPersonID, SUM(SalesAmount) AS TotalSales

FROM Sales

GROUP BY SalesPersonID

)

SELECT SalesPersonID, TotalSales

FROM SalesData

WHERE TotalSales > 10000

UNION ALL

SELECT SalesPersonID, TotalSales

FROM SalesData

WHERE TotalSales BETWEEN 5000 AND 10000;

```


```sql
-- Query 4: Equivalent query using nested subqueries for reusability and maintainability

SELECT SalesPersonID, TotalSales

FROM (

SELECT SalesPersonID, SUM(SalesAmount) AS TotalSales

FROM Sales

GROUP BY SalesPersonID

) AS SalesData

WHERE TotalSales > 10000

UNION ALL

SELECT SalesPersonID, TotalSales

FROM (

SELECT SalesPersonID, SUM(SalesAmount) AS TotalSales

FROM Sales

GROUP BY SalesPersonID

) AS SalesData

WHERE TotalSales BETWEEN 5000 AND 10000;

```

#### 4. Recursion



```sql

-- Query 5: Recursive CTE for hierarchical data

WITH RECURSIVE EmployeeHierarchy AS (

SELECT EmployeeID, ManagerID, EmployeeName

FROM Employees

WHERE ManagerID IS NULL

UNION ALL

SELECT e.EmployeeID, e.ManagerID, e.EmployeeName

FROM Employees e

INNER JOIN EmployeeHierarchy eh ON eh.EmployeeID = e.ManagerID

)

SELECT * FROM EmployeeHierarchy;