# Employee Management – Spring Boot + Thymeleaf CRUD

A small web app to add, list, update and delete employee records, built as a 2022 coding assignment.

## Tech stack

Java 8 · Spring Boot 2.7 (Web, Data JPA) · Thymeleaf · MySQL · Lombok · Maven

## Features

- List all employees on the home page
- Add a new employee (first name, last name, email, salary)
- Update or delete an existing employee
- JSON endpoint `GET /getall` that returns all employees

## Run locally

1. Install Java 8+ and MySQL, and make sure MySQL is running on `localhost:3306`.
2. Set your database password as an environment variable:
   ```bash
   export DB_PASSWORD=your_mysql_password   # Windows: set DB_PASSWORD=your_mysql_password
   ```
3. Start the app:
   ```bash
   cd idzlAssignment
   ./mvnw spring-boot:run
   ```
4. Open http://localhost:8080. The `thymeleafProject` database is created automatically.

## Project structure

```
idzlAssignment/src/main/java/idzassignment/
├── controller/   # web routes
├── entity/       # Employee JPA entity
├── repository/   # Spring Data repository
├── response/     # API response wrapper
└── service/      # business logic
```
