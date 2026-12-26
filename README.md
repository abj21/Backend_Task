# Spring Boot Employee Management System

**Developed by:** Abhinav Jassi  
**Roll No.:** 24100110002

A learning project demonstrating REST API development with Spring Boot, Spring Data JPA, custom JPQL queries, JdbcTemplate, and H2 database.

## Tech stack
- Java 21
- Spring Boot 3.5.6
- Spring Web
- Spring Data JPA / Hibernate
- Spring JDBC (JdbcTemplate)
- H2 in-memory database
- Maven

## Project structure
```text
Backend_Task/
├── src/main/java/com/example/ems/
│   ├── EmployeeManagementApplication.java
│   ├── controller/EmployeeController.java
│   ├── entity/Employee.java
│   ├── jdbc/EmployeeJdbcDao.java
│   ├── repository/EmployeeRepository.java
│   └── service/EmployeeService.java
├── src/main/resources/application.properties
├── Screenshots/
├── .gitignore
├── pom.xml
└── README.md
```

## Run
Requirements: JDK 21 and Maven 3.9+.

Run from the repository root:
```bash
mvn spring-boot:run
```
The application runs at `http://localhost:8080`.

H2 console: `http://localhost:8080/h2-console`  
JDBC URL: `jdbc:h2:mem:employeedb`  
Username: `sa`  
Password: leave blank.

## API endpoints

### JPA CRUD
| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/employees` | Add employee |
| GET | `/api/employees` | Get all employees |
| GET | `/api/employees/{id}` | Get employee by ID |
| PUT | `/api/employees/{id}` | Update employee |
| DELETE | `/api/employees/{id}` | Delete employee |

### Custom JPA queries
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/employees/department/{dept}` | Employees by department |
| GET | `/api/employees/above-salary/{amount}` | Employees earning at least the amount |
| GET | `/api/employees/search?name=Abhinav` | Search employees by name |
| GET | `/api/employees/salary-between?min=30000&max=70000` | Employees within salary range |
| GET | `/api/employees/highest-salary` | Highest salary |
| GET | `/api/employees/lowest-salary` | Lowest salary |
| GET | `/api/employees/total-salary` | Total salary |

### JdbcTemplate CRUD
| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/employees/jdbc` | Add employee using JDBC |
| GET | `/api/employees/jdbc` | Get all employees using JDBC |
| GET | `/api/employees/jdbc/{id}` | Get employee by ID using JDBC |
| PUT | `/api/employees/jdbc/{id}` | Update employee using JDBC |
| DELETE | `/api/employees/jdbc/{id}` | Delete employee using JDBC |

## Sample request body
```json
{
  "name": "Aman Sharma",
  "email": "aman@example.com",
  "dept": "IT",
  "salary": 45000
}
```

## Screenshots
API request and response screenshots are available in the [Screenshots](Screenshots/) folder.

## Notes
- JPA and JdbcTemplate use the same `employees` table.
- H2 is an in-memory database, so data resets when the application restarts.
- This is an academic practice project and does not include production-grade validation or exception handling.
