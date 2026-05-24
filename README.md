# Employee Management System

A Java Swing-based desktop application developed for managing employee records efficiently using MySQL database integration.

The system allows administrators to add, update, view, and manage employee details through a graphical user interface.

---

## Features

- Employee Registration
- View Employee Records
- Update Employee Details
- Remove Employee Records
- MySQL Database Integration
- Java Swing GUI
- JDBC Connectivity

---

## Technologies Used

### Frontend
- Java Swing
- AWT

### Backend
- Java
- JDBC

### Database
- MySQL

### IDE
- Apache NetBeans

---

## Project Structure

```text
src/
 └── employee.management.system/
      ├── Splash.java
      ├── Login.java
      ├── Home.java
      ├── AddEmployee.java
      ├── ViewEmployee.java
      ├── UpdateEmployee.java
      ├── RemoveEmployee.java
      └── Conn.java
```

---

## Database Setup

Create database:

```sql
create database employeemanagementsystem;
```

Use employee table:

```sql
create table employee(
    name varchar(20),
    fname varchar(20),
    dob varchar(20),
    salary varchar(20),
    address varchar(50),
    phone varchar(20),
    email varchar(40),
    education varchar(20),
    designation varchar(30),
    aadhar varchar(25),
    empId varchar(15)
);
```

---

## How to Run

1. Install MySQL
2. Configure JDBC Driver
3. Open project in NetBeans
4. Run Splash.java
5. Start managing employees

---

## Learning Outcomes

This project helped in understanding:

- Java Swing GUI Development
- Event Handling
- JDBC Connectivity
- CRUD Operations
- MySQL Integration
- Object-Oriented Programming
- Desktop Application Development

---

## Author

### Yashodip Vishwas Patil

MCA Student | Java Developer

GitHub:
https://github.com/Yashodip10
