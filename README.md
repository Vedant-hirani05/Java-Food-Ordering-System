# 🍔 Swiggy Clone | Food & Grocery Ordering System

<p align="center">
  A Java-based console application inspired by Swiggy, designed to simulate food delivery and grocery ordering workflows using Core Java, JDBC, and MySQL.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-17-orange?logo=openjdk" />
  <img src="https://img.shields.io/badge/JDBC-Database%20Connectivity-blue" />
  <img src="https://img.shields.io/badge/MySQL-Database-4479A1?logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/IDE-IntelliJ%20IDEA-black?logo=intellijidea" />
  <img src="https://img.shields.io/badge/Project-Console%20Based-success" />
</p>

---

## 📌 Overview

**Swiggy Clone – Food & Grocery Ordering System** is a console-based Java backend project that replicates essential functionalities of an online food and grocery ordering platform.

The application allows users to register, authenticate, browse food and grocery products, manage shopping carts, place orders, complete demonstration payments, and view their previous order history.

The project focuses on implementing **Object-Oriented Programming, JDBC database connectivity, MySQL operations, custom data structures, and file handling** using Core Java.

It also demonstrates how different application modules interact with a relational database to manage user accounts, products, carts, orders, and payment workflows.

## ✨ Key Features

### 👤 User Authentication
- New user registration.
- Login using mobile number and password.
- User account management.
- Delivery address handling.

### 🍕 Food Delivery Module
- Browse available food items.
- Search for food products.
- Add food items to the shopping cart.
- Remove items and manage quantities.
- Place food orders.

### 🛒 InstaMart – Grocery Module
- Browse grocery products.
- Search and select grocery items.
- Add grocery products to the cart.
- Manage grocery orders.
- Separate food and grocery cart operations.

### 🧺 Shopping Cart Management
- Custom implementation of a **Doubly Linked List**.
- Add items to the cart.
- Remove items and update quantities.
- Check whether an item already exists.
- Prevent mixing Food Delivery and InstaMart items in the same active cart.

### 💳 Payment Module
- UPI-style payment with 6-digit OTP verification.
- Cash on Delivery (COD).
- Object-oriented payment implementation.
- Inheritance and polymorphism through payment classes.

### 📦 Order Management
- Display previous orders.
- Retrieve order history from the database.
- Export order details into a local text file.

---

## 🛠️ Technology Stack

| Technology | Usage |
|---|---|
| Java 17+ | Application development |
| JDBC | Database connectivity |
| MySQL | Relational database |
| MySQL Connector/J 8.1.0 | JDBC driver |
| XAMPP | Local MySQL server environment |
| IntelliJ IDEA | Development environment |
| Maven | Dependency management, if configured |

## 🧠 Technical Concepts Implemented

This project demonstrates practical implementation of the following concepts:

| Concept | Implementation |
|---|---|
| Object-Oriented Programming | Modular application design |
| Encapsulation | Data and functionality within classes |
| Inheritance | Payment implementation hierarchy |
| Polymorphism | Different payment methods |
| JDBC | Java and MySQL communication |
| SQL | Database operations |
| Doubly Linked List | Custom cart data structure |
| File Handling | Order history and OTP file operations |
| Exception Handling | Handling application and database errors |

---

## 🏗️ Application Architecture

The application is divided into three main packages:

**1. Main Package (`Swiggy.Main`)**
- `Main.java` – Application entry point and navigation.
- `User.java` – Registration and login functionality.
- `Orders.java` – Order history management.

**2. Order Package (`Swiggy.Order`)**
- `FoodOrder.java` – Food delivery functionality.
- `InstaMart.java` – Grocery ordering functionality.

**3. Billing Package (`Swiggy.Billing`)**
- `Cart.java` – Shopping cart management.
- `DLL.java` – Custom Doubly Linked List implementation.
- `Payment.java` – Payment processing and payment method hierarchy.

## 📂 Project Structure

```text
food_ordering_system_swiggy/
│
├── src/
│   └── Swiggy/
│       │
│       ├── Main/
│       │   ├── Main.java
│       │   ├── User.java
│       │   └── Orders.java
│       │
│       ├── Order/
│       │   ├── FoodOrder.java
│       │   └── InstaMart.java
│       │
│       └── Billing/
│           ├── Cart.java
│           ├── DLL.java
│           └── Payment.java
│
├── database/
│   └── Swiggy.sql
│
├── Diagram/
│   ├── class_diagramfianl.png
│   └── usecasefianl.png
│
├── screenshots/
│
├── README.md
├── .gitignore
└── pom.xml
```

---

## 📊 UML Diagrams

The following UML diagrams illustrate the application's design and interactions.

### Use Case Diagram

![Use Case Diagram](Diagram/usecasefianl.png)

### Class Diagram

![Class Diagram](Diagram/class_diagramfianl.png)

---

## ⚙️ Prerequisites

Install the following before running the application:

- Java Development Kit (JDK) 17 or later.
- IntelliJ IDEA.
- MySQL Server or XAMPP.
- MySQL Connector/J 8.1.0.
- Maven, if using the Maven configuration.

## 🚀 Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Vedant-hirani05/Java-Food-Ordering-System.git
```

Navigate to the project directory:

```bash
cd Java-Food-Ordering-System
```

### 2. Start MySQL Server

1. Open XAMPP Control Panel.
2. Start MySQL.
3. Open phpMyAdmin:

```text
http://localhost/phpmyadmin
```

### 3. Create the Database

Create a database named:

```sql
CREATE DATABASE Swiggy;
```

If the repository contains the database export, import `database/Swiggy.sql` through phpMyAdmin to create the required tables and sample data.

### 4. Configure JDBC Connection

Update the database connection settings in:

`src/Swiggy/Main/Main.java`

Example:

```java
String url = "jdbc:mysql://localhost:3306/Swiggy";
String username = "root";
String password = "";
```

Use the credentials configured on your local MySQL server.

**Security Note:** Do not commit real database passwords or private credentials to GitHub.

### 5. Configure MySQL Connector

Ensure MySQL Connector/J is added to the project classpath.

If Maven is configured, reload the Maven project and allow IntelliJ IDEA to download the dependency.

### 6. Run the Application

1. Open the project in IntelliJ IDEA.
2. Configure JDK 17 or later.
3. Verify MySQL is running.
4. Verify JDBC connectivity.
5. Open `src/Swiggy/Main/Main.java`.
6. Run the `Main` class.

---

## 🖥️ Application Workflow

The application follows this general workflow:

```text
          START APPLICATION
                  |
                  v
          USER AUTHENTICATION
                  |
           +------+------+
           |             |
        REGISTER       LOGIN
                         |
                         v
                   MAIN MENU
                         |
             +-----------+-----------+
             |           |           |
             v           v           v
         FOOD       INSTAMART    ORDER HISTORY
        DELIVERY     GROCERY
             |           |
             v           v
          ADD ITEMS TO CART
                  |
                  v
             MANAGE CART
                  |
                  v
             PAYMENT
                  |
          +-------+-------+
          |               |
         UPI             COD
          |               |
          v               v
       OTP VERIFY     ORDER CONFIRM
          |               |
          +-------+-------+
                  |
                  v
             ORDER HISTORY
                  |
                  v
                 END
```

---

## 🔮 Future Enhancements

The following improvements can extend this project into a more complete backend application:

- Develop REST APIs using Spring Boot.
- Integrate a graphical interface using Java Swing or JavaFX.
- Implement secure password hashing.
- Add an admin dashboard for product and order management.
- Integrate a real payment gateway.
- Implement real-time order tracking.
- Add input validation and improved error handling.
- Introduce automated unit and integration testing.

## 👨‍💻 About the Developer

**Vedant Hirani**

Aspiring Java Developer | Backend Development Enthusiast

Interested in building backend applications using Java, databases, and software engineering concepts.

- GitHub: [@Vedant-hirani05](https://github.com/Vedant-hirani05)

---

## ⭐ Support

If you find this project interesting or useful, consider giving the repository a ⭐ on GitHub.

**Note:** This is an educational console-based project. The UPI-style OTP workflow is a local demonstration and is not connected to a real payment gateway.
