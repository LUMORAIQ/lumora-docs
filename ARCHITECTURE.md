# LUMORA Architecture

LUMORA is designed to be extended and adapted to different business scenarios.

You can customize:

- Business domains
- Data sources
- Dashboard modules
- AI capabilities
- Security rules
- Integrations

The architecture has been designed to allow new features without affecting existing components.


## High-Level Architecture

![High Level Architecture](diagrams/high-level-architecture.png)

### Architecture Flow

```text
                    Users
                      │
                      ▼
              Angular Frontend
                      │
                  HTTPS / REST
                      │
                      ▼
             Spring Boot Backend
                      │
        ┌─────────────┼─────────────┐
        ▼             ▼             ▼
 Authentication   Business Logic   Reporting
        │             │             │
        └─────────────┼─────────────┘
                      │
               Spring Data JPA
                      │
                  Hibernate ORM
                      │
                      ▼
                 PostgreSQL
```

---

## Backend Architecture

![Backend Architecture](diagrams/backend-architecture.png)

### Backend Layers

```text
Controller
    │
    ▼
Service
    │
    ▼
Repository
    │
    ▼
Database
```

### Controller

- Receives HTTP requests
- Validates input
- Returns HTTP responses

### Service

- Implements business rules
- Coordinates application logic
- Calls repositories

### Repository

- Database access
- CRUD operations
- JPA Queries

### Database

- PostgreSQL
- Relational model
- Persistent storage

---

## Frontend

- Angular 22 standalone
- TypeScript 6
- Responsive Design
- REST API Consumer
- JWT Authentication

---

## Backend

- Java 21
- Spring Boot
- Spring Security
- Spring Data JPA
- Hibernate
- Bean Validation
- OpenAPI / Swagger

---

## Database

- PostgreSQL
- Relational Database
- Normalized Schema

---

## Security

- JWT Authentication
- Role-Based Access Control (RBAC)
- Password hashing (BCrypt)
- Authenticated tenant scoping in service and repository queries
- ADMIN, MANAGER and VIEWER role policies
- Environment-variable JWT secret and optional demo/bootstrap profiles

---

## API

- REST Architecture
- JSON
- HTTP Status Codes
- OpenAPI Documentation

---

## Multi-Tenant Architecture

Each company has:

- Own users
- Own stores
- Own products
- Own inventory
- Own sales
- Own dashboards
- Own KPIs

Business data is logically isolated.

---

## Future Integrations

- Python Analytics Engine
- Artificial Intelligence Assistant
- Power BI
- SAP Integration
- Microsoft Dynamics
- Oracle ERP
- Excel Import
- External ETL (CSV is already in MVP)

---

## Future Infrastructure

- Docker
- Docker Compose
- GitHub Actions
- AWS
- Monitoring
- Logging
- CI/CD Pipeline

---

## Design Principles

- Layered Architecture
- SOLID Principles
- Clean Code
- RESTful APIs
- Separation of Concerns
- Modular Design
---

## Backend Package Structure

The backend follows a layered package organization:

```text
com.lumora

├── controller
│   Handles REST API endpoints

├── service
│   Contains business logic

├── repository
│   Handles database access

├── model
│   Contains domain entities

├── dto
│   Defines data transfer objects

├── config
│   Application configuration

└── exception
    Global error handling

This structure ensures separation of responsibilities, maintainability and scalability.

```



## Runtime layout

The existing API repository hosts the Angular workspace in frontend/ and backend in src/. Local Angular dev proxy and Nginx route the same-origin /api path to Spring Boot; the backend persists to PostgreSQL (or explicit H2 demo). Monthly targets and a deterministic rules summary support decision-making without any paid AI service.
