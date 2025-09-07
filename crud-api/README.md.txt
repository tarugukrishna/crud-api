# Spring Boot CRUD REST API

A complete Spring Boot REST API with CRUD operations for User management.

## Features
- ✅ Create, Read, Update, Delete (CRUD) operations
- ✅ Input validation
- ✅ Global exception handling
- ✅ H2 in-memory database

## Technologies Used
- Java 17
- Spring Boot 3.1.0
- Spring Data JPA
- H2 Database
- Maven

## API Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/users` | Create user |
| GET | `/api/users` | Get all users |
| GET | `/api/users/{id}` | Get user by ID |
| PUT | `/api/users/{id}` | Update user |
| DELETE | `/api/users/{id}` | Delete user |

## How to Run
1. Clone this repository
2. Run: `mvn spring-boot:run`
3. Access: http://localhost:8080/api/users

## Sample JSON
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "phone": "123-456-7890",
  "address": "123 Main St"
}