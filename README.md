# Employee Management System

A desktop Employee Management System built with **Java Swing** (GUI) and **MySQL** (database), supporting full CRUD operations for employee records.

## Features
- Login screen with authentication
- Add new employee records
- View / search employee records
- Update existing employee details
- Remove employee records
- Splash screen on startup

## Tech Stack
- **Language:** Java
- **GUI:** Java Swing
- **Database:** MySQL (via JDBC)
- **Build/IDE:** IntelliJ IDEA (originally), works with VS Code + Java Extension Pack

## Project Structure
```
src/
└── employee/management/system/
    ├── Main_class.java      # Entry point
    ├── Splash.java          # Splash screen
    ├── Login.java           # Login window
    ├── AddEmployee.java     # Add employee form
    ├── UpdateEmployee.java  # Update employee form
    ├── RemoveEmployee.java  # Remove employee form
    ├── View_Employee.java   # View/search employees
    └── conn.java            # Database connection handler
└── icons/                   # UI images/icons
```

## Setup & Installation

### Prerequisites
- Java JDK 8 or higher
- MySQL Server
- MySQL Connector/J (JDBC driver)

### Database Setup
1. Create a MySQL database named `employeemanagement`.
2. Create the required employee table(s) matching the fields used in the forms (name, id, salary, etc.).

### Configuration
The app reads database credentials from environment variables instead of hardcoding them:

| Variable      | Description                              | Default                                             |
|---------------|-------------------------------------------|------------------------------------------------------|
| `DB_URL`      | JDBC connection URL                       | `jdbc:mysql://localhost:3306/employeemanagement`     |
| `DB_USER`     | MySQL username                            | `root`                                                |
| `DB_PASSWORD` | MySQL password                            | *(required, no default)*                              |

Set these before running the app, e.g. on Windows (cmd):
```
set DB_PASSWORD=your_password_here
```
or on macOS/Linux:
```
export DB_PASSWORD=your_password_here
```

### Running
1. Add the MySQL Connector/J `.jar` to your classpath.
2. Compile and run `Main_class.java` as the entry point.

## Author
Built as a Java/MySQL desktop application project.
