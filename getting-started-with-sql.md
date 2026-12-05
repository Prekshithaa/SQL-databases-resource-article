# Getting Started with SQL Databases: Tables, Keys, and Joins

## Introduction

A relational database is a structured way of storing and managing data in tables. It organizes information into rows and columns and allows different tables to be connected through relationships.

SQL (Structured Query Language) is used to create, retrieve, update, and manage data in relational databases. It is widely used in web development, banking, education, healthcare, and data analytics.

## 1. Understanding Database Tables

A table is a collection of related data arranged in rows and columns.

- **Rows:** Represent individual records.
- **Columns:** Represent attributes or properties.
- **Tables:** Store information about a particular entity.

For example, a college database may contain a `students` table:

| student_id | name | branch |
|---|---|---|
| 1 | Ananya | CSE |
| 2 | Rahul | ECE |
| 3 | Meera | CSE |

Each row represents a student, while each column stores a specific detail.

## 2. Primary Keys

A **Primary Key** is a column or combination of columns that uniquely identifies each record in a table.

Important properties:

- Each primary key value must be unique.
- A primary key cannot contain NULL values.
- A table can have one primary key constraint, which may contain multiple columns.

Example:

```sql
CREATE TABLE students (
    student_id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    branch TEXT
);
```

Here, `student_id` uniquely identifies every student.

## 3. Foreign Keys

A **Foreign Key** is a column or combination of columns that references a primary key or an eligible unique key in another table.

It establishes relationships between tables and helps maintain referential integrity.

Example:

```sql
CREATE TABLE projects (
    project_id INTEGER PRIMARY KEY,
    title TEXT NOT NULL,
    student_id INTEGER,
    FOREIGN KEY (student_id) REFERENCES students(student_id)
);
```

Here, `student_id` connects the projects table with the students table.

A foreign key can contain NULL unless a NOT NULL constraint is specified.

## 4. Types of Relationships in Databases

Relational databases support different types of relationships.

### One-to-One

One record in a table is associated with at most one record in another table.

Example: A student and their unique university identity card.

### One-to-Many

One record in a table can be associated with multiple records in another table.

Example: One student can work on multiple projects.

### Many-to-Many

Multiple records in one table can be associated with multiple records in another table.

Example: Students can enrol in multiple courses, and each course can have multiple students.

A junction table is used to implement this relationship.

Example:

```sql
CREATE TABLE courses (
    course_id INTEGER PRIMARY KEY,
    course_name TEXT NOT NULL
);

CREATE TABLE enrollments (
    student_id INTEGER,
    course_id INTEGER,
    PRIMARY KEY (student_id, course_id),
    FOREIGN KEY (student_id) REFERENCES students(student_id),
    FOREIGN KEY (course_id) REFERENCES courses(course_id)
);
```

The `enrollments` table connects students and courses.

## 5. Understanding SQL JOINs

A JOIN operation combines related records from two or more tables using a common column.

Consider the following tables.

**Students Table**

| student_id | name |
|---|---|
| 1 | Ananya |
| 2 | Rahul |
| 3 | Meera |

**Projects Table**

| project_id | title | student_id |
|---|---|---|
| 101 | Smart Attendance | 1 |
| 102 | Weather Dashboard | 2 |
| 103 | Portfolio Website | 1 |

### INNER JOIN

An INNER JOIN returns only records that have matching values in both tables.

```sql
SELECT students.name, projects.title
FROM students
INNER JOIN projects
ON students.student_id = projects.student_id;
```

**Result:**

| name | title |
|---|---|
| Ananya | Smart Attendance |
| Rahul | Weather Dashboard |
| Ananya | Portfolio Website |

Meera is not included because she does not have a matching project.

### LEFT JOIN

A LEFT JOIN returns all records from the left table and matching records from the right table. If there is no match, NULL is returned for the right table's columns.

```sql
SELECT students.name, projects.title
FROM students
LEFT JOIN projects
ON students.student_id = projects.student_id;
```

**Result:**

| name | title |
|---|---|
| Ananya | Smart Attendance |
| Ananya | Portfolio Website |
| Rahul | Weather Dashboard |
| Meera | NULL |

### RIGHT JOIN

A RIGHT JOIN returns all records from the right table and matching records from the left table.

If no matching record exists, the columns from the left table contain NULL.

Support for RIGHT JOIN varies between database systems.

### FULL OUTER JOIN

A FULL OUTER JOIN returns all records from both tables. Matching records are combined, while unmatched records are also included with NULL values.

Support for FULL OUTER JOIN depends on the database system and its version.

## 6. Essential SQL Commands

SQL provides several commands to manage records in a database.

### SELECT – Retrieve Data

```sql
SELECT * FROM students;
```

Retrieves all columns and records from the students table.

### INSERT – Add Records

```sql
INSERT INTO students (student_id, name, branch)
VALUES (4, 'Arjun', 'CSE');
```

Adds a new student record.

### UPDATE – Modify Records

```sql
UPDATE students
SET branch = 'ISE'
WHERE student_id = 4;
```

Updates the branch of the student whose ID is 4.

### DELETE – Remove Records

```sql
DELETE FROM students
WHERE student_id = 4;
```

Deletes the record of the student whose ID is 4.

**Note:** Always use an appropriate WHERE condition when updating or deleting specific records. Without it, the operation may affect every row in the table.

## 7. Applications of Relational Databases

Relational databases are used in several real-world applications:

- **Banking:** Managing customer accounts and transactions.
- **Education:** Maintaining student details, attendance, and examination records.
- **E-commerce:** Managing products, customers, and orders.
- **Healthcare:** Organizing patient records and appointments.
- **Data Analytics:** Retrieving and combining data for analysis.

## Conclusion

SQL databases provide an organized and reliable way to store and manage information. Tables help structure data, primary keys uniquely identify records, foreign keys establish relationships, and JOIN operations retrieve related information from multiple tables.

Understanding these concepts builds a strong foundation for database management, backend development, data science, and software engineering.

The best way to learn SQL is through practice: create tables, insert records, establish relationships, and experiment with different JOIN operations.

## References and Further Learning

1. [CS50's Introduction to Databases with SQL – Harvard University](https://cs50.harvard.edu/sql/)
2. [SQL Tutorial – W3Schools](https://www.w3schools.com/sql/)
3. [SQLite Documentation](https://www.sqlite.org/docs.html)
4. [PostgreSQL Documentation](https://www.postgresql.org/docs/)

---

**Happy Learning!**
