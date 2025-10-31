# Employee Management System (Java JDBC)

##  Overview
This project is a **Java console-based Employee Management System** built using **JDBC (Java Database Connectivity)** to interact with a **MySQL database**.  
It allows users to perform all CRUD operations — **Create**, **Read**, **Update**, and **Delete** — on employee records directly from the terminal.

The project demonstrates real-world database handling using JDBC, **PreparedStatements**, and **exception handling** in Java.

---

##  Objective
> To master Java database connectivity (JDBC) by implementing a real-world Employee Management System that connects to MySQL and performs CRUD operations.

---

##  Key Concepts
- JDBC (Java Database Connectivity)  
- PreparedStatement and ResultSet  
- CRUD Operations  
- Exception Handling  
- SQL Injection Prevention  
- Auto-commit and Transaction Management  

---

##  Technologies Used
| Tool / Technology | Description |
|--------------------|-------------|
| **Java (JDK 8+)** | Core programming language |
| **JDBC API** | For connecting and executing SQL statements |
| **MySQL Database** | Backend database |
| **MySQL Connector/J** | JDBC driver for MySQL |
| **VS Code / IntelliJ IDEA** | Development IDE |

---

##  How It Works
The program provides a simple menu-driven interface that allows users to:
1. **Add a new employee**
2. **View all employees**
3. **Update employee salary**
4. **Delete an employee**
5. **Exit the program**

---

##  Database Setup

Before running the program, create the following database and table in MySQL:

```sql
CREATE DATABASE employee_db;

USE employee_db;

CREATE TABLE employees (
  employee_id VARCHAR(20) PRIMARY KEY,
  name VARCHAR(100),
  position VARCHAR(100),
  salary DOUBLE
);
```

---

##  How to Run

### 1️⃣ Clone or Download
Clone the repository or download the source code:
```bash
git clone https://github.com/your-username/EmployeeApp.git
```

### 2️⃣ Configure Database Credentials
Inside `EmployeeApp.java`, update your database credentials:
```java
private static final String DB_URL = "jdbc:mysql://localhost:3306/employee_db";
private static final String DB_USER = "root";
private static final String DB_PASSWORD = "your_password";
```

### 3️⃣ Compile the Program
Make sure you have the **MySQL Connector/J** in your classpath, then compile:
```bash
javac -cp .;mysql-connector-j.jar EmployeeApp.java
```

### 4️⃣ Run the Program
```bash
java -cp .;mysql-connector-j.jar EmployeeApp
```

---

## 🧮 Features
✅ Add Employee (Insert)  
✅ View All Employees (Select)  
✅ Update Employee Salary (Update)  
✅ Delete Employee (Delete)  
✅ SQL Injection Protection using PreparedStatement  
✅ Graceful error handling for database issues  

---

## 💻 Sample Output
```
--- Employee Management System ---
1. Add Employee (Create)
2. View All Employees (Read)
3. Update Employee Salary (Update)
4. Delete Employee (Delete)
5. Exit
Enter choice: 1
Enter Employee ID (e.g., EMP001): EMP101
Enter Name: John Doe
Enter Position: Developer
Enter Salary: 55000
Employee added successfully!
```
