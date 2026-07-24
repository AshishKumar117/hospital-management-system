# 🏥 Hospital Management System (Java & MySQL)

## 📖 Overview

The Hospital Management System is a console-based Java application that uses MySQL as its backend database to manage hospital-related records. The project demonstrates how Java applications interact with relational databases using JDBC while implementing essential database operations.

It allows users to maintain patient information, view doctor records, and schedule appointments through an interactive command-line interface. The primary goal of this project is to strengthen Java programming, object-oriented design, and database connectivity concepts.

---

## ✨ Features

- 👤 Register new patients
- 📋 Display all patient records
- 👨‍⚕️ View available doctors and their specialties
- 📅 Schedule appointments between patients and doctors
- ✅ Check doctor availability before confirming appointments
- 🔒 Close the database connection safely before exiting

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| Java | Application Development |
| MySQL | Database Management |
| JDBC | Java-MySQL Connectivity |
| Visual Studio Code | Development Environment |

---

## 📂 Project Structure

```text
HospitalManagementSystem/
│
├── src/
│   ├── HospitalManagement.java
│   ├── Patient.java
│   ├── Doctor.java
│   └── ...
│
├── lib/
│   └── mysql-connector-j-9.1.0.jar
│
└── README.md
```

---

## ⚙️ Requirements

Before running the project, ensure the following software is installed:

- Java Development Kit (JDK 17 or later recommended)
- MySQL Server
- MySQL Workbench (optional)
- MySQL Connector/J (JDBC Driver)

---

## 🗄️ Database Configuration

### Create the database

```sql
CREATE DATABASE hospital;
USE hospital;
```

### Patients Table

```sql
CREATE TABLE patients (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    age INT NOT NULL,
    gender VARCHAR(10) NOT NULL
);
```

### Doctors Table

```sql
CREATE TABLE doctors (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    specialty VARCHAR(100) NOT NULL
);
```

### Appointments Table

```sql
CREATE TABLE appointments (
    id INT AUTO_INCREMENT PRIMARY KEY,
    patient_id INT NOT NULL,
    doctor_id INT NOT NULL,
    appointment_date DATE NOT NULL,
    FOREIGN KEY (patient_id) REFERENCES patients(id),
    FOREIGN KEY (doctor_id) REFERENCES doctors(id)
);
```

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone <repository-url>
cd HospitalManagementSystem
```

### 2. Add the JDBC Driver

Download **MySQL Connector/J** and place the `.jar` file inside the project's **lib** folder.

Example:

```text
lib/
└── mysql-connector-j-9.1.0.jar
```

---

### 3. Configure Database Credentials

Open `HospitalManagement.java` and update the following values according to your MySQL configuration.

```java
private static final String url = "jdbc:mysql://localhost:3306/hospital";
private static final String username = "root";
private static final String password = "your_password";
```

---

### 4. Compile the Project

**Windows**

```bash
javac -cp ".;lib/mysql-connector-j-9.1.0.jar" src/*.java
```

**Linux / macOS**

```bash
javac -cp ".:lib/mysql-connector-j-9.1.0.jar" src/*.java
```

---

### 5. Run the Application

**Windows**

```bash
java -cp ".;lib/mysql-connector-j-9.1.0.jar;src" HospitalManagement
```

**Linux / macOS**

```bash
java -cp ".:lib/mysql-connector-j-9.1.0.jar:src" HospitalManagement
```

---

## 💻 Application Menu

After launching the application, choose one of the available options:

1. Add Patient
2. View Patients
3. View Doctors
4. Book Appointment
5. Exit

---

## 📚 Concepts Demonstrated

This project helped reinforce several important Java concepts, including:

- JDBC API
- Database Connectivity
- CRUD Operations
- Prepared Statements
- Object-Oriented Programming
- Exception Handling
- Menu-driven Console Applications

---

## 🚧 Current Limitations

- Console-based interface only
- Limited input validation
- No authentication system
- Appointment editing and cancellation are not available

---

## 👨‍💻 Author

If you found this project helpful, feel free to ⭐ the repository.
