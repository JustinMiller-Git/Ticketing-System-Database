# Help Desk Ticketing System Database

My goal was to create a MySQL database designed in phpMyAdmin to simulate a real-world IT help desk ticketing system. This project demonstrates my understanding of database design, data integrity, and SQL reporting for IT support operations.

## Overview

I created a system that system tracks employees who submit support requests, IT technicians who resolve them, ticket categories, priority and status tracking, and comment threads for each ticket.

IT technicians (users 3 and 4 in the sample data) manage tickets submitted by requesters across departments including HR, Sales, and Admin.

## Database Schema

**Database:** `ticketing_system_db`

| Table | Purpose |
|---|---|
| `users` | Employees, technicians, and admins distinguished by role |
| `categories` | Ticket types such as Hardware, Software, Network, Password Reset, and Email |
| `tickets` | Support requests with status, priority, requester, assignee, and category |
| `comments` | Conversation thread for each ticket between requester and technician |

## Key Design Decisions

- **Primary keys with AUTO_INCREMENT** on every table for unique record identification. This is key in making every flow together smoothly. 
- **Foreign keys** By using Foreign keys we are able to link tickets to users and categories, and comments to tickets and users, to enforce data integrity.
- **ENUM types** for `role`, `status`, and `priority` to restrict values to valid choices only
- **UNIQUE constraint** on user email and category name to prevent duplicates
- **Nullable `assigned_to`** to support an unassigned ticket queue before a technician picks up a ticket
- **TIMESTAMP defaults** for `created_at` and `updated_at` to automatically track ticket activity
- **Separate categories and comments tables** to support one-to-many relationships and future expansion

## Sample Data

The database includes sample users, 5 ticket categories, 8 tickets in various states (open, in progress, resolved, closed), and comment threads showing requester/technician communication.

## SQL Queries

Reporting queries include:
- Open tickets queue
- Unassigned tickets
- Tickets by status and priority
- Technician work overview
- Ticket volume by category and department
- Ticket details with requester and technician names using JOINs

## Tools Used

- MySQL
- phpMyAdmin
- Command line + command code for phpMyAdmin local server hosting.
- GitHub

## Skills Demonstrated

Relational database design, primary and foreign keys, data types (INT, VARCHAR, TEXT, ENUM, TIMESTAMP), indexes and constraints, NULL handling, and SQL querying with SELECT, WHERE, JOIN, and GROUP BY.

## Screenshots

Screenshots of my findings from the database schema, tables, sample data, and query results are available in the `/screenshots` folder.
