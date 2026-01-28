# Warehouse Information System (Mini Project)

This exercise will focus on using Psycopg2 to create some CRUD operations for a Postgres database in a Python application.

## Context

The application will be called "Warehouse Information System", and the database is supposed to have two tables `Warehouse` and `Employees`.

There are 3 exercise questions, which simulate real-time queries, and each question contains a specific skill you need to learn. When you complete the exercise, you get more familiar with database operations in Python.

## SQL Queries for Data Prep

You can find the SQL queries (for Postgres) to prepare the required data for our exercise below.

1. Create Database

2. Create Warehouse Table

3. Create Employee Table

The tables should look like:

**Warehouse Table**

![Warehouse Table](/assets/warehouse.png)

**Employee Table**
![Employee Table](/assets/employee.png)

## Database Model

Here is the relational model for the database:

![DB Model](/assets/db_model.png)

**My favorite tool for creating neat DB documentation: https://dbdocs.io**

## Tasks

### 1. Connect to your Postgres database server and print its version.

**HINT**

- Write SQL query to get the database server version.
- Connect to the database and use cursor.execute() to execute this query.
- Next, use cursor.fetchone() to fetch the record.

### 2. Get Warehouse and Employee Information using warehouse Id and employee Id

Implement the functionality to read the details of a given employee from the employee table and Warehouse from the warehouse table. i.e., read records from Warehouse and Employee Tables as per given warehouse Id and Employee Id.

**HINT**

- Connect to python_db and use cursor.execute() to execute the parameterized query.
- Next, use cursor.fetchall() to fetch the record.

### 3. Update Employee experience in years

The value of the experience column for each employee is null. Implement the functionality to update the experience of a given employee in years.

**HINT**

- The employee table has the joining date for each employee.
- Get a given employee's joining date.
- To get a difference in a year, we can calculate the difference between today’s date and joining-date in years.
- After calculating the difference in a year, you can execute the update table query to update the experience of a given employee.

**BEFORE**

**AFTER**

### 4. Get the list Of employees as per specialty and salary

Write a function (as below) to fetch all employees whose salary is higher than or equal to the input amount and specialty is the same as the input specialty.

**HINT**

- Define the parameterized select query to fetch data from the table as per the given specialty and salary.
- Next, use the cursor.execute() to execute the query.
- Next, get all records using cursor.fetchall()
- Iterate those records and print each row.

### 5. Insert a record for a new Employee

Lastly, write a function that adds new employees to your database. A new employee has the following details:

This function should look like:

# Test

Please use the ```test.py``` as a base test file for this exercise. You will have to update the ```test.py``` file with your own tests in order to test solutions.
