# Swiggy Clone — Food & Grocery Ordering System

A console-based Java application simulating core Swiggy workflows, including user registration and login, food delivery ordering, InstaMart grocery ordering, cart management using a custom Doubly Linked List, order history export, and multiple payment options backed by a MySQL database.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Architecture & Diagrams](#architecture--diagrams)
- [Prerequisites](#prerequisites)
- [Setup & Configuration](#setup--configuration)
- [Running the Application](#running-the-application)
- [Before Pushing to GitHub](#before-pushing-to-github)

---

## Features

- **User Authentication**:
  - Register a new user account.
  - Log in using a registered mobile number and password.
  - Capture delivery address after login.
- **Food Delivery & InstaMart (Groceries)**:
  - Browse and order from **Food Delivery** or **InstaMart**.
  - Enforces single-source cart integrity (prevents mixing Food Delivery and InstaMart items in the same active cart).
- **Custom Cart Data Structure**:
  - Implements a custom Doubly Linked List (`Swiggy.Billing.DLL`) to add items, remove/decrement quantities, and check item presence in the cart.
- **Payment Processing**:
  - **UPI Payment (`PaymentWithUPI`)**: Generates a 6-digit OTP, writes it to a local OTP file, and verifies the user-entered OTP.
  - **Cash on Delivery (`PaymentWithCashOnDelivery`)**: Confirms COD orders with the payable amount.
- **Order History**:
  - Displays past orders and saves order history to a local text file.

---

## Tech Stack

- **Language**: Java (IntelliJ IDEA module)
- **Database**: MySQL (`jdbc:mysql://localhost:3306/Swiggy`)
- **Database Driver**: MySQL Connector/J (`mysql-connector-j-8.1.0.jar`)
- **Core Concepts Used**:
  - JDBC (`java.sql.*`)
  - Object-Oriented Programming (Inheritance & Polymorphism via `Payment` subclasses)
  - Custom Doubly Linked List (`DLL`)
  - File I/O (`FileWriter`)

---

## Project Structure

```text
food_ordering_system_swiggy/
├── Diagram/
│   ├── class_diagramfianl.png
│   └── usecasefianl.png
├── src/
│   └── Swiggy/
│       ├── Billing/
│       │   ├── Cart.java
│       │   ├── DLL.java
│       │   └── Payment.java
│       ├── Main/
│       │   ├── Main.java
│       │   ├── Orders.java
│       │   └── User.java
│       └── Order/
│           ├── FoodOrder.java
│           └── InstaMart.java
├── .gitignore
└── food_ordering_system_swiggy.iml
```

---

## Architecture & Diagrams

### Use Case Diagram
![Use Case Diagram](Diagram/usecasefianl.png)

### Class Diagram
![Class Diagram](Diagram/class_diagramfianl.png)

---

## Prerequisites

- **Java Development Kit (JDK)** (Java 17+ recommended, as `Random.nextInt(int, int)` is used in `Payment.java`)
- **MySQL Server** running on `localhost:3306`
- **MySQL Connector/J** (`mysql-connector-j-8.1.0.jar`)
- **IntelliJ IDEA** (or any Java IDE / `javac` + `java` CLI)

---

## Setup & Configuration

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/food_ordering_system_swiggy.git
   cd food_ordering_system_swiggy
   ```

2. **Create the MySQL Database**
   - Ensure MySQL is running on port `3306` and create the `Swiggy` database:
     ```sql
     CREATE DATABASE Swiggy;
     ```
   - Set up the required tables used by `User`, `Orders`, `FoodOrder`, `InstaMart`, and `Cart`.

3. **Configure Database Credentials**
   Update the connection settings in `src/Swiggy/Main/Main.java` if your MySQL credentials differ from the defaults:
   ```java
   private static final String url = "jdbc:mysql://localhost:3306/Swiggy";
   private static final String username = "root";
   private static final String password = "";
   ```

4. **Configure the MySQL Connector JAR**
   In `food_ordering_system_swiggy.iml`, the library path currently points to `$USER_HOME$/Downloads/mysql-connector-j-8.1.0.jar`. Place `mysql-connector-j-8.1.0.jar` there or update the module dependency in IntelliJ IDEA (`Project Structure -> Modules -> Dependencies`).

5. **Configure OTP Output Path**
   `PaymentWithUPI` in `src/Swiggy/Billing/Payment.java` currently writes the OTP to:
   ```java
   private final String OTP_FILE = "C:\\Users\\Vedant\\Downloads\\payment_otp.txt";
   ```
   Update this path to a valid directory on your machine (or a relative path) before running UPI payments.

---

## Running the Application

1. Open the project in **IntelliJ IDEA**.
2. Verify that the JDK and `mysql-connector-j-8.1.0.jar` are configured.
3. Run `Swiggy.Main.Main`.
4. Follow the console prompts:
   - `1` — Register New Account
   - `2` — Login to Existing Account
     - `1` — Food Delivery
     - `2` — InstaMart (Groceries)
     - `3` — Order History
     - `0` — Return to Login menu
   - `0` — Exit Application

---

## Before Pushing to GitHub

- Check and remove or `.gitignore` local generated text files (e.g., `new1.txt`, `vedanthirani_bill.txt`, `*.txt` bill/OTP outputs) if you do not want personal test outputs committed.
- Replace hardcoded local paths (such as `C:\Users\Vedant\Downloads\payment_otp.txt` in `Payment.java`) with relative or configurable paths so other contributors can run the project out of the box.
- Consider adding a `schema.sql` file to the repository so anyone cloning it can recreate the `Swiggy` database tables easily.
