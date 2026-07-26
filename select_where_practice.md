# SQL SELECT, WHERE, ORDER BY Practice

## SELECT

```sql
SELECT * FROM Employees;
```

```sql
SELECT name FROM Employees;
```

```sql
SELECT id, salary FROM Employees;
```

## WHERE

```sql
SELECT * FROM Employees
WHERE salary > 50000;
```

```sql
SELECT * FROM Employees
WHERE department = 'IT';
```

## ORDER BY

```sql
SELECT * FROM Employees
ORDER BY salary ASC;
```

```sql
SELECT * FROM Employees
ORDER BY salary DESC;
```

## LeetCode #175 - Combine Two Tables

```sql
SELECT
    p.firstName,
    p.lastName,
    a.city,
    a.state
FROM Person p
LEFT JOIN Address a
ON p.personId = a.personId;
```

## LeetCode #181 - Employees Earning More Than Managers

```sql
SELECT
    e.name AS Employee
FROM Employee e
JOIN Employee m
ON e.managerId = m.id
WHERE e.salary > m.salary;
```
