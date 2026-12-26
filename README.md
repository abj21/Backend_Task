# Spring Boot Employee Management System

**Developed by:** Abhinav Jassi  
**Roll No.:** 24100110002

A learning project demonstrating REST API development using Spring Boot, Spring Data JPA, custom JPQL queries and H2 Database.

## Tech Stack
- Java 21
- Spring Boot 3.5.6
- Spring Web
- Spring Data JPA
- Hibernate
- H2 Database
- Maven

## Project Structure

```text
Backend_Task/
├── src/
│   └── main/
│       ├── java/com/example/ems/
│       │   ├── EmployeeManagementApplication.java
│       │   ├── controller/
│       │   │   └── EmployeeController.java
│       │   ├── entity/
│       │   │   └── Employee.java
│       │   ├── repository/
│       │   │   └── EmployeeRepository.java
│       │   └── service/
│       │       └── EmployeeService.java
│       └── resources/
│           └── application.properties
├── Screenshots/
├── .gitignore
├── pom.xml
└── README.md
```

## How to Run

**Requirements:**
- JDK 21
- Maven 3.9+

Run the application:

```bash
mvn spring-boot:run
```

Application URL: `http://localhost:8080`

H2 Console: `http://localhost:8080/h2-console`

Database URL: `jdbc:h2:mem:employeedb`

Username: `sa`  
Password: Leave blank.

## API Endpoints

### JPA CRUD Operations

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/employees` | Add employee |
| GET | `/api/employees` | Get all employees |
| GET | `/api/employees/{id}` | Get employee by ID |
| PUT | `/api/employees/{id}` | Update employee |
| DELETE | `/api/employees/{id}` | Delete employee |

### Custom JPA Queries

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/employees/department/{dept}` | Get employees by department |
| GET | `/api/employees/above-salary/{amount}` | Get employees above salary |
| GET | `/api/employees/search?name=Abhinav` | Search employees by name |
| GET | `/api/employees/salary-between?min=30000&max=70000` | Search employees within salary range |
| GET | `/api/employees/highest-salary` | Get highest salary |
| GET | `/api/employees/lowest-salary` | Get lowest salary |
| GET | `/api/employees/total-salary` | Calculate total salary |

## Sample JSON Request

```json
{
  "name": "Abhinav Jassi",
  "email": "abhinav@example.com",
  "dept": "IT",
  "salary": 50000
}
```

## Screenshots

API request and response screenshots are available in the `Screenshots` folder.

## Author

**Abhinav Jassi**  
**Roll Number:** 24100110002

## Note

This project is developed for academic learning and practical implementation of Spring Boot, Spring Data JPA, REST APIs and database operations.
