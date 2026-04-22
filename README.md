# Smart City Management System

A Java-based desktop application developed using **Java Swing**, **JDBC**, and **MySQL** to manage city complaints and public service requests efficiently.

This project simulates a real-world smart city complaint portal where:

- Citizens can register complaints.
- Workers can resolve complaints.
- Admin can monitor all complaint records.

It demonstrates practical implementation of:

- Java GUI Development
- Database Connectivity
- Object-Oriented Programming
- Role-Based Access System
- Real-world Workflow Design

---

# Table of Contents

1. Project Overview  
2. Features  
3. Technologies Used  
4. Project Structure  
5. System Modules  
6. Database Design  
7. Installation Guide  
8. How to Run Project  
9. Login Credentials  
10. Workflow  
11. OOP Concepts Used  
12. Future Improvements  
13. Screenshots  
14. Conclusion

---

# 1. Project Overview

Smart City Management System is a complaint management software designed to improve city service handling through digital complaint registration and tracking.

Citizens often face issues such as:

- Garbage not collected
- Water supply problems
- Electricity faults
- Road damage
- Street light failures
- Emergency issues

This system helps record, manage, and resolve such complaints in an organized digital format.

---

# 2. Features

## Citizen Module

- Register complaints
- Select complaint category
- Set severity level
- Add location
- Add description
- Complaint stored in MySQL database

## Worker Module

- Worker login system
- View complaint records
- Mark complaint as completed

## Admin Module

- Secure admin login
- View all complaints in table format
- Track pending complaints
- Track completed complaints
- Monitor city complaint data

## General Features

- Splash Screen
- Dark Modern UI
- Role Based Access
- Date & Time Tracking
- Database Storage
- Real-world Workflow

---

# 3. Technologies Used

## Java

Main programming language used to build application logic.

## Java Swing

Used for GUI development.

Components used:

- JFrame
- JPanel
- JButton
- JTable
- JTextField
- JTextArea
- JComboBox
- JLabel
- JScrollPane

## JDBC

Used to connect Java application with MySQL database.

## MySQL

Used to permanently store complaint records.

## SQL

Used for:

- INSERT
- SELECT
- UPDATE
- DELETE

## OOP Concepts

Used for modular and structured coding.

---

# 4. Project Structure

```text
Smart City Management/
│
├── src/
│   ├── gui/
│   │   ├── SplashScreen.java
│   │   ├── LoginPage.java
│   │   ├── CitizenPage.java
│   │   ├── WorkerPage.java
│   │   └── AdminPage.java
│   │
│   └── management/
│       └── DBConnection.java
│
├── lib/
│   └── mysql-connector-j.jar
│
└── bin/
