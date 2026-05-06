# Online Bookstore Database

## Project Overview

This project demonstrates the use of SQL relationships in SQLite by designing and implementing an Online Bookstore database. It includes table creation, data insertion, query execution, and database visualization.

## Objectives

* Understand database relationships
* Implement primary and foreign keys
* Create and manage tables using SQLite
* Write SQL queries to retrieve and analyze data
* Design a database diagram using DrawSQL

## Project Structure

online-bookstore-db/

├── sql/
│   ├── schema.sql
│   ├── inserts.sql
│   └── queries.sql

├── Part1.md
├── README.md

└── diagram/
    ├── bookstore-diagram.png

## Database Tables

The database consists of the following tables:

* Customers
* Orders
* Books
* Order_Items

## Relationships

* One-to-Many: A customer can have multiple orders
* Many-to-Many: Orders and books are related through the Order_Items table

## Database Diagram

DrawSQL link:
https://drawsql.app/your-diagram-link-here

## Instructions to Run

1. Execute schema.sql to create the tables
2. Execute inserts.sql to populate the tables
3. Execute queries.sql to run the required queries

## Author

Robert Maina
