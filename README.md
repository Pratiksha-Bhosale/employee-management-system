# Employee Management System

A RESTful Employee Management System built using Java, Spring Boot, Spring Data JPA, and MySQL. This project provides APIs to manage employee records with validation, exception handling, searching, sorting, and pagination.

## Tech Stack

- Java
- Spring Boot
- Spring Data JPA (Hibernate)
- MySQL
- Maven
- Jakarta Bean Validation
- Postman

## Features

- Create a new employee
- Retrieve all employees
- Retrieve an employee by ID
- Update employee details
- Delete an employee
- Search employees by first name or last name
- Sort employees by fields such as salary and joining date
- Pagination support
- Request validation
- Global exception handling for invalid requests and missing employees
- DTO-based request and response handling

## Project Structure

```text
src/main/java/com/pratiksha/employee_management_system/
├── controller/
├── dto/
├── entity/
├── exception/
├── repository/
├── service/
└── EmployeeManagementSystemApplication.java
```

## Database Configuration

1. Create a MySQL database named `employee_management_db`.
2. Configure your database username and password using environment variables.
3. Update the database connection settings in `application.properties`.

## Run the Application

Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Navigate to the project directory:

```bash
cd employee-management-system
```

Run using Maven Wrapper:

**Windows:**
```powershell
.\mvnw.cmd spring-boot:run
```

The application runs at:

```text
http://localhost:8080
```

## REST API Endpoints

Base URL: `/api/employees`

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/employees` | Create employee |
| GET | `/api/employees` | Get all employees |
| GET | `/api/employees/{id}` | Get employee by ID |
| PUT | `/api/employees/{id}` | Update employee |
| DELETE | `/api/employees/{id}` | Delete employee |
| GET | `/api/employees/search` | Search, sort and paginate employees |

### Search Example

```http
GET /api/employees/search?keyword=Pratiksha
```

### Sorting Example

```http
GET /api/employees/search?sortBy=salary&direction=desc
```

### Pagination Example

```http
GET /api/employees/search?page=0&size=5
```

### Validation and Error Handling

- Returns HTTP 400 for invalid employee input.
- Returns HTTP 404 when an employee does not exist.
- Uses centralized exception handling.

## Testing

API endpoints were tested using Postman, including CRUD operations, validation, exception handling, searching, sorting, and pagination.

## Author

Pratiksha Bhosale