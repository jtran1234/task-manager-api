# Task Manager REST API

A RESTful API built with Spring Boot featuring JWT authentication and PostgreSQL.

## Tech Stack
- Java 17
- Spring Boot 3.5
- Spring Security + JWT
- Spring Data JPA / Hibernate
- PostgreSQL
- Maven

## Features
- JWT token-based authentication
- Full CRUD operations for task management
- Secure endpoints — all routes except login require a valid token
- Automatic database table generation via Hibernate

## Endpoints

### Auth
| Method | Endpoint        | Description                 | Auth Required |
|--------|-----------------|-----------------------------|---------------|
| POST   | /api/auth/login | Login and receive JWT token | No            |

### Tasks
| Method | Endpoint        | Description    | Auth Required |
|--------|-----------------|----------------|---------------|
| GET    | /api/tasks      | Get all tasks  | Yes           |
| GET    | /api/tasks/{id} | Get task by ID | Yes           |
| POST   | /api/tasks      | Create a task  | Yes           |
| PUT    | /api/tasks/{id} | Update a task  | Yes           |
| DELETE | /api/tasks/{id} | Delete a task  | Yes           |

## Running Locally

1. Install PostgreSQL and create a database called `taskdb`
2. Set environment variable `DB_PASSWORD` to your PostgreSQL password
3. Run the application:
