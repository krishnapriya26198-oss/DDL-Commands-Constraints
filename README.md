 DDL-Commands-Constraints
 MySQL Assignment 1 – DDL Commands & Constraints

This assignment focuses on practising Data Definition Language (DDL) commands and implementing constraints in MySQL.

The project uses an Employee Database to understand how to create, modify, rename, truncate, and delete databases and tables, as well as how to apply constraints to maintain data integrity.
 Database Name

`employee`
 Database Tables

The database contains three main tables:
 1. Departments
| Column Name | Data Type | Constraint |
| department_id | INT | PRIMARY KEY |
| department_name | VARCHAR(100) | UNIQUE, NOT NULL |
 2. Locations
    | Column Name | Data Type | Constraint |
| location_id | INT | PRIMARY KEY, AUTO_INCREMENT |
| location | VARCHAR(30) | UNIQUE, NOT NULL |
3. Employees
 | Column Name | Data Type | Constraint |
| employee_id | INT | PRIMARY KEY |
| employee_name | VARCHAR(50) | NOT NULL |
| gender | ENUM('M','F') | Only M or F |
| age | INT | CHECK (age >= 18) |
| hire_date | DATE | DEFAULT CURRENT_DATE |
| designation | VARCHAR(100) | — |
| department_id | INT | FOREIGN KEY |
| location_id | INT | FOREIGN KEY |
| salary | DECIMAL(10,2) | 

 Database and Table Creation
- Created the `employee` database.
- Created Departments, Location, and Employees tables.
- Defined primary keys and foreign key relationships.
  
 Q2. Table Alteration (ALTER)
- Added an email column to Employees.
- Modified the designation column datatype.
- Dropped the age column.
- Renamed hire_date to date_of_joining.

Q3. Table Renaming
- Renamed Departments to Departments_Info.
- Renamed Location to Locations.

 Q4. Table Truncation
- Used TRUNCATE to remove all records from Employees while keeping the table structure.

Q5. Database and Table Dropping
- Dropped the Employees table.
- Dropped the employee database.

 Constraints Section
Recreated the employee database and tables with appropriate constraints:
- PRIMARY KEY
- UNIQUE
- NOT NULL
- AUTO_INCREMENT
- ENUM
- CHECK
- DEFAULT
- FOREIGN KEY

 Key Learnings
 
- Creating and managing databases.
- Creating tables with different data types.
- Using ALTER TABLE to modify table structures.
- Renaming tables and columns.
- Understanding TRUNCATE and DROP commands.
- Implementing SQL constraints.
- Maintaining relationships between tables using foreign keys.



⭐ Thank you for visiting my project!
