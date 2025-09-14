# final-sql

# Library Management System Database

## Overview

This project contains a complete **relational database schema** for a Library Management System, designed and implemented using **MySQL**. It demonstrates core database concepts such as table creation, relationships, and constraints, suitable for managing books, authors, members, and loan records in a library.

---

## Database Design

The database is named `LibraryDB` and includes the following tables:

- **Members**: Stores library users with personal information.
- **Addresses**: One-to-one related address details for each member.
- **Authors**: Author details for books.
- **Books**: Contains book information including title, ISBN, and availability.
- **BookAuthors**: Junction table for the many-to-many relationship between books and authors.
- **Loans**: Tracks books borrowed by members with loan and return dates.

---

## Relationships and Constraints

- **One-to-One**: Each member is linked to exactly one address (`Members` ↔ `Addresses`).
- **One-to-Many**: Members can borrow many books (`Members` ↔ `Loans`).
- **Many-to-Many**: Books can have multiple authors and vice versa (`Books` ↔ `BookAuthors` ↔ `Authors`).

Key constraints used include:

- `PRIMARY KEY` for unique identification.
- `FOREIGN KEY` to enforce referential integrity.
- `NOT NULL` for mandatory fields.
- `UNIQUE` constraints on emails and ISBNs to prevent duplicates.

---

## Usage Instructions

1. Open your MySQL client (e.g., MySQL Workbench, command line).
2. Execute the SQL commands in the provided `library_db.sql` file to create the database and tables.
3. Use the database with:

   ```sql
   USE LibraryDB;
