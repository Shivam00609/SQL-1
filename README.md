# SQL-1
📄 students_person.sql — README
📌 Overview

This SQL file contains a MySQL dump for a sample database named students.
It includes the structure and data for a single table: person.

The dump was generated using MySQL 8.0.44.

🗂️ Table: person
Column	Type	Description
name	varchar(30)	Name of the student
BDATE	int	Birth date (stored as an integer)
📥 Inserted Sample Data

The file includes 8 rows of sample data:

Name	BDATE
Kartik	0
Shivam	0
Sujal	0
Prince	0
Kartik	0
Shivam	0
Sujal	0
Prince	0

Note: The BDATE column currently stores 0 for all rows, indicating a placeholder value rather than actual birth dates.

🛠️ How to Use This SQL File
1. Import into MySQL

You can import the dump into your MySQL server using the command line:

mysql -u root -p students < students_person.sql

2. Create Database Manually (if not present)
CREATE DATABASE students;
USE students;


Then import the SQL file into this database.

📌 Important Notes

The table does not contain a primary key.

Duplicate rows exist intentionally (or from the original dump).

BDATE should ideally be stored as DATE instead of INT for real-world usage.
