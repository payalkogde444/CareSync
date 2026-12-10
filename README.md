# SmartCivic

### Real-Time Civic Complaint Management System

SmartCivic is a full-stack, microservices-based civic complaint
management platform designed to bridge the communication gap
between citizens and municipal authorities.

## Project Overview

SmartCivic enables citizens to register civic complaints,
track their resolution status and receive real-time notifications.

The system is designed to help municipal authorities manage
departments, assign complaints to employees, monitor resolution
deadlines and improve accountability.

## Project Objectives

- Simplify civic complaint registration and tracking.
- Improve communication between citizens and municipal authorities.
- Provide secure role-based access.
- Enable real-time complaint status notifications.
- Support department-based complaint assignment.
- Implement a scalable microservices architecture.

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React.js, Bootstrap, Axios |
| Backend | Java 21, Spring Boot |
| Microservices | Spring Cloud |
| Database | MySQL |
| ORM | Spring Data JPA, Hibernate |
| Authentication | Spring Security, JWT |
| Password Hashing | BCrypt |
| Service Discovery | Netflix Eureka |
| API Gateway | Spring Cloud Gateway |
| Communication | REST APIs, OpenFeign |
| Messaging | Apache Kafka |
| Real-Time Notifications | WebSocket |
| Fault Tolerance | Resilience4j |
| Load Balancing | Spring Cloud LoadBalancer |
| Maps | Leaflet, OpenStreetMap |
| Build Tool | Maven |
| API Testing | Postman |
| API Documentation | Swagger / OpenAPI |
| Testing | JUnit, Mockito |
| Version Control | Git, GitHub |
| Containerization | Docker, Docker Compose |
| CI/CD | GitHub Actions |

The technology stack includes planned implementations.

## System Architecture

SmartCivic follows a microservices architecture consisting of
four business microservices and two infrastructure applications.

```mermaid
flowchart TD
    UI[React Frontend] --> GW[API Gateway :8080]

    GW --> A[Auth Service :8081]
    GW --> N[Notification Service :8082]
    GW --> C[Complaint Service :8083]
    GW --> D[Department Service :8084]

    E[Eureka Discovery Server :8761]

    GW -. Service Discovery .-> E
    A -. Registration .-> E
    N -. Registration .-> E
    C -. Registration .-> E
    D -. Registration .-> E

    A --> UDB[(user_db)]
    N --> NDB[(notification_db)]
    C --> CDB[(complaint_db)]
    D --> DDB[(department_db)]

    C --> K[Apache Kafka]
    K --> N
    N --> W[WebSocket Notifications]
    W --> UI
```

The diagram represents the target system architecture.

## Microservices

| Service | Port | Responsibility |
|---|---|---|
| Discovery Server | 8761 | Service registration and discovery |
| API Gateway | 8080 | Request routing and gateway security |
| Auth Service | 8081 | Authentication and user management |
| Notification Service | 8082 | Real-time and email notifications |
| Complaint Service | 8083 | Complaint registration and tracking |
| Department Service | 8084 | Department and employee management |

## Core Features

### Citizen

- User registration and login.
- Submit civic complaints.
- Upload complaint images.
- Provide complaint location.
- Track complaint status.
- Receive real-time notifications.
- View complaint history.

### Employee

- View assigned complaints.
- Update complaint status.
- Add resolution details.
- Upload resolution evidence.
- Monitor complaint deadlines.

### Administrator

- Manage departments and employees.
- Manage complaint categories.
- Assign complaints to employees.
- Monitor complaint resolution.
- Manage overdue complaints.
- View administrative dashboards.

## Complaint Lifecycle

```mermaid
flowchart LR
    A[Submitted] --> B[Under Review]
    B --> C[Assigned]
    C --> D[In Progress]
    D --> E[Resolved]
    E --> F[Closed]
```

## Database Architecture

SmartCivic follows the Database per Service pattern.

Each business microservice independently manages its own data.

| Database | Core Entities |
|---|---|
| user_db | User |
| department_db | Department, Employee, Category |
| complaint_db | Complaint, ComplaintUpdate |
| notification_db | Notification |

## Security Architecture

The planned security implementation includes:

- Spring Security.
- JWT-based stateless authentication.
- RS256 asymmetric JWT signing.
- BCrypt password hashing.
- Role-based access control.
- Resource-level authorization.
- Gateway and service-level token validation.
- Secure REST API endpoints.
- Cross-Origin Resource Sharing configuration.

### User Roles

- CITIZEN
- EMPLOYEE
- ADMIN

## Inter-Service Communication

### Synchronous Communication

REST APIs and OpenFeign will be used when one service
requires an immediate response from another service.

### Asynchronous Communication

Apache Kafka will be used for event-driven communication
between Complaint Service and Notification Service.

### Fault Tolerance

Resilience4j will be used for circuit breakers and other
appropriate resilience mechanisms.

Spring Cloud LoadBalancer will support service-instance
selection.

## Real-Time Notification Architecture

```mermaid
flowchart LR
    A[Complaint Service] --> B[Kafka Producer]
    B --> C[Kafka Topic]
    C --> D[Kafka Consumer]
    D --> E[Notification Service]
    E --> F[WebSocket]
    F --> G[React Frontend]
```

## Project Structure

```text
SmartCivic/
|
|-- backend/
|   |-- discovery-server/
|   |-- api-gateway/
|   |-- auth-service/
|   |-- notification-service/
|   |-- complaint-service/
|   |-- department-service/
|
|-- frontend/
|-- database/
|-- docs/
|-- .gitignore
|-- README.md
```

## Team Members and Responsibilities

### Payal Kogde

- Project initialization and GitHub management.
- Eureka Discovery Server.
- Spring Cloud API Gateway.
- Auth and User Service.
- Spring Security and JWT.
- Notification Service.
- Kafka consumer implementation.
- WebSocket integration.
- Authentication and notification frontend.

GitHub: [payalkogde444](https://github.com/payalkogde444)

### Akshada Kakade

- Complaint Service.
- Department Service.
- Employee and category management.
- Complaint assignment and tracking.
- SLA escalation.
- Kafka producer implementation.
- Geo-based complaint mapping.
- Citizen, employee and admin dashboards.

GitHub: [akshada3112](https://github.com/akshada3112)

### Shared Responsibilities

- Database design.
- API contracts.
- Microservices integration.
- Application testing.
- Project documentation.
- Docker and deployment.

## Git Branching Strategy

| Branch | Purpose |
|---|---|
| main | Stable, tested project milestones |
| develop | Integration and development |
| feature/* | Individual feature development |
| fix/* | Bug fixes |
| docs/* | Documentation updates |
| refactor/* | Code refactoring |

### Development Workflow

1. Synchronize the develop branch.
2. Create a feature branch.
3. Implement the functionality.
4. Test the implementation.
5. Commit the changes.
6. Push the feature branch.
7. Create a Pull Request.
8. Review the proposed changes.
9. Merge into develop.
10. Merge tested milestones into main.

## Development Roadmap

- [x] Project and GitHub initialization
- [x] Microservices project structure
- [x] Eureka Discovery Server implementation
- [ ] Post-migration build verification
- [ ] Spring Cloud API Gateway
- [ ] Database design and API contracts
- [ ] Auth and User Service
- [ ] Department Service
- [ ] Complaint Service
- [ ] Notification Service
- [ ] Apache Kafka integration
- [ ] WebSocket integration
- [ ] Inter-service communication
- [ ] Fault tolerance and load balancing
- [ ] React frontend development
- [ ] Integration and security testing
- [ ] Docker containerization
- [ ] CI/CD pipeline
- [ ] Application deployment
- [ ] Final project documentation

## Prerequisites

- Java Development Kit 21
- Git
- Spring Tool Suite or IntelliJ IDEA
- Visual Studio Code
- Node.js and npm
- MySQL Server
- Docker Desktop

## Getting Started

Clone the repository:

```bash
git clone https://github.com/payalkogde444/SmartCivic.git
cd SmartCivic
git checkout develop
```

Build the Discovery Server on Windows:

```cmd
cd backend\discovery-server
mvnw.cmd clean verify
```

Run the Discovery Server:

```cmd
mvnw.cmd spring-boot:run
```

Open the Eureka dashboard:

http://localhost:8761

Instructions for running other services will be added as their
implementations are completed.

## Project Status

Currently under active development.

Developed as part of the C-DAC academic project.

---

**SmartCivic — Connecting Citizens with Municipal Authorities**