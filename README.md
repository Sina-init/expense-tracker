# Expense Tracker

A console-based expense tracking application built with Python and SQL Server. The application allows users to add, view, search, edit, and delete expenses while storing all data in a SQL Server database.

## Features

- Add expenses
- Show all expenses
- Calculate total expenses
- Delete expenses
- Show expenses grouped by category
- Search expenses by category or description
- Edit expense information
- Input validation
- SQL Server database integration

## Technologies

- Python
- SQL Server
- pyodbc

## Database

The application uses SQL Server to store expense data.

### Expenses Table

| Column | Description |
|---|---|
| `id` | Unique ID of the expense |
| `category` | Expense category |
| `description` | Description of the expense |
| `amount` | Expense amount |

## Project Structure

```text
expense-tracker/
│
├── database.py
├── expense_tracker.py
└── .gitignore
```

## Installation

1. Make sure Python is installed.

2. Install the required Python package:

```bash
pip install pyodbc
```

3. Make sure SQL Server and the required ODBC driver are installed.

4. Create a database named `expensetracker`.

5. Create the `expenses` table with the required columns.

6. Update the SQL Server connection settings in `database.py` if necessary.

## How to Run

Run the following command in the project directory:

```bash
python expense_tracker.py
```

The application will display a menu where you can choose the desired operation.

## Purpose

This project was created to practice Python programming, SQL Server database integration, CRUD operations, SQL queries and input validation.

## Author

Sina
