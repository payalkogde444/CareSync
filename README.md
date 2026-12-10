# \# SmartCivic - Real-Time Civic Complaint Management System

# 

# \## Project Overview

# 

# SmartCivic is a full-stack civic complaint management platform

# designed to bridge the communication gap between citizens and

# municipal authorities.

# 

# The system aims to enable citizens to report civic issues,

# track complaint progress and receive real-time notifications.

# 

# Municipal employees can manage assigned complaints and update

# their resolution status, while administrators manage departments,

# employees, complaint categories and assignments.

# 

# The application follows a microservices architecture to provide

# scalability, modularity, security and fault tolerance.

# 

# \## Problem Statement

# 

# Traditional civic complaint management systems face challenges

# such as:

# 

# \- Lack of transparency in complaint resolution.

# \- Delayed complaint assignment and resolution.

# \- Limited communication between citizens and authorities.

# \- Difficulty tracking complaint status.

# \- Lack of accountability and timely notifications.

# 

# SmartCivic aims to address these challenges through a centralized

# digital platform with distributed backend services.

# 

# \## Project Objectives

# 

# \- Simplify civic complaint registration.

# \- Provide real-time complaint status tracking.

# \- Enable department-based complaint routing.

# \- Support employee assignment and SLA escalation.

# \- Provide secure role-based access.

# \- Enable location-based complaint visualization.

# \- Deliver real-time notifications.

# \- Implement independently deployable microservices.

# 

# \## System Users

# 

# \### Citizen

# 

# \- Register and log in.

# \- Submit civic complaints.

# \- Upload complaint images.

# \- Select complaint location.

# \- Track complaint status and history.

# \- Receive real-time notifications.

# 

# \### Employee

# 

# \- View assigned complaints.

# \- Update complaint status.

# \- Add resolution remarks.

# \- Upload resolution proof.

# \- Receive assignment notifications.

# 

# \### Admin

# 

# \- Manage departments and employees.

# \- Manage complaint categories.

# \- Assign complaints to employees.

# \- Monitor complaint progress.

# \- Manage complaint priorities.

# \- Monitor overdue complaints.

# \- View complaint reports and maps.

# 

# \## Core Functionalities

# 

# \### 1. Real-Time Complaint Tracking

# 

# \- Unique complaint tracking ID.

# \- Current complaint status.

# \- Complaint status timeline.

# \- Historical updates and audit trail.

# \- Resolution remarks and proof.

# 

# \### 2. Smart Assignment and SLA Escalation

# 

# \- Department-based complaint routing.

# \- Employee assignment by administrators.

# \- Priority-based complaint management.

# \- Deadline monitoring using Spring Scheduler.

# \- Automatic overdue complaint notifications.

# 

# \### 3. Geo-Based Complaint Mapping

# 

# \- Complaint location using latitude and longitude.

# \- Interactive maps using React Leaflet and OpenStreetMap.

# \- Location-based complaint visualization.

# \- Filtering by category, department and status.

# 

# \### 4. Real-Time Notifications

# 

# \- Event-driven communication using Apache Kafka.

# \- Live browser notifications using WebSocket.

# \- Complaint registration notifications.

# \- Employee assignment notifications.

# \- Complaint status update notifications.

# \- SLA escalation notifications.

# \- Email notifications.

# 

# \## System Architecture

# 

# SmartCivic consists of four business microservices and

# two infrastructure applications.

# 

# &#x20;   React Frontend

# &#x20;         |

# &#x20;         v

# &#x20;   Spring Cloud API Gateway

# &#x20;         |

# &#x20;         +-- Auth \& User Service

# &#x20;         |       +-- user\_db

# &#x20;         |

# &#x20;         +-- Department Service

# &#x20;         |       +-- department\_db

# &#x20;         |

# &#x20;         +-- Complaint Service

# &#x20;         |       +-- complaint\_db

# &#x20;         |

# &#x20;         +-- Notification Service

# &#x20;                 +-- notification\_db

# 

# &#x20;   Eureka Discovery Server

# &#x20;         |

# &#x20;         +-- Service registration and discovery

# 

# &#x20;   Complaint Service

# &#x20;         |

# &#x20;         v

# &#x20;     Apache Kafka

# &#x20;         |

# &#x20;         v

# &#x20;   Notification Service

# &#x20;         |

# &#x20;         +-- WebSocket --> React Frontend

# &#x20;         +-- Email Notifications

# 

# \## Microservices and Port Configuration

# 

# | Application | Responsibility | Port |

# |---|---|---|

# | Discovery Server | Service registration and discovery | 8761 |

# | API Gateway | Centralized routing and JWT validation | 8080 |

# | Auth \& User Service | Authentication and authorization | 8081 |

# | Notification Service | Kafka and real-time notifications | 8082 |

# | Complaint Service | Complaint management and tracking | 8083 |

# | Department Service | Department and employee management | 8084 |

# 

# \## Business Microservices

# 

# \### 1. Auth \& User Service

# 

# \- Citizen registration and login.

# \- Spring Security integration.

# \- JWT generation and validation.

# \- RS256 asymmetric token signing.

# \- BCrypt password hashing.

# \- Role-based access control.

# \- Resource-level authorization.

# \- User profile management.

# \- Account management.

# 

# \### 2. Department Service

# 

# \- Department management.

# \- Employee management.

# \- Complaint category management.

# \- Department and employee mapping.

# \- Category and department mapping.

# \- Employee validation for complaint assignments.

# \- Admin-based authorization.

# 

# \### 3. Complaint Service

# 

# \- Complaint registration.

# \- Complaint image and location management.

# \- Department routing.

# \- Employee assignment.

# \- Priority and status management.

# \- Complaint tracking and history.

# \- SLA deadline monitoring.

# \- Kafka event publishing.

# \- Optimistic locking.

# \- Resolution proof management.

# 

# \### 4. Notification Service

# 

# \- Kafka event consumption.

# \- Real-time WebSocket notifications.

# \- Persistent notification history.

# \- Unread notification count.

# \- Mark-as-read functionality.

# \- Email notifications.

# \- Duplicate event handling.

# \- Retry and failure handling.

# 

# \## Infrastructure Applications

# 

# \### Eureka Discovery Server

# 

# \- Centralized service registry.

# \- Dynamic service discovery.

# \- Service instance registration.

# \- Heartbeat monitoring.

# 

# \### API Gateway

# 

# \- Centralized API entry point.

# \- Request routing.

# \- JWT validation.

# \- CORS configuration.

# \- Request correlation IDs.

# \- Integration with Eureka and LoadBalancer.

# 

# \## Technology Stack

# 

# | Category | Technology |

# |---|---|

# | Language | Java 21 LTS, JavaScript |

# | Backend | Spring Boot 4.0.10 |

# | Microservices | Spring Cloud 2025.1.5 |

# | Frontend | React.js, HTML, CSS |

# | UI and Routing | Bootstrap or Material UI, React Router |

# | API Communication | Axios |

# | ORM | Spring Data JPA, Hibernate |

# | Database | MySQL |

# | Authentication | Spring Security, JWT (RS256) |

# | Password Security | BCrypt |

# | Authorization | RBAC and resource-level authorization |

# | Service Discovery | Netflix Eureka |

# | API Gateway | Spring Cloud Gateway |

# | Inter-Service Communication | OpenFeign |

# | Load Balancing | Spring Cloud LoadBalancer |

# | Fault Tolerance | Resilience4j |

# | Messaging | Apache Kafka |

# | Live Notifications | Spring WebSocket |

# | Email | JavaMailSender |

# | Scheduling | Spring Scheduler |

# | Maps | React Leaflet, OpenStreetMap |

# | Monitoring | Spring Boot Actuator |

# | API Documentation | Swagger / OpenAPI |

# | Build Tool | Maven |

# | Testing | JUnit, Mockito, Postman |

# | IDE | Spring Tool Suite, VS Code |

# | Version Control | Git and GitHub |

# | Deployment | Docker, Docker Compose |

# 

# \## Database Architecture

# 

# SmartCivic follows the Database per Service design pattern.

# 

# Each business microservice owns its database and is responsible

# for its data management.

# 

# | Microservice | Database | Entities |

# |---|---|---|

# | Auth \& User | user\_db | User |

# | Department | department\_db | Department, Employee, Category |

# | Complaint | complaint\_db | Complaint, ComplaintUpdate |

# | Notification | notification\_db | Notification |

# 

# \## Core Database Entities

# 

# The initial system consists of seven main entities.

# 

# 1\. User

# 2\. Department

# 3\. Employee

# 4\. Category

# 5\. Complaint

# 6\. ComplaintUpdate

# 7\. Notification

# 

# Cross-service entity references are stored as IDs rather than

# cross-database foreign keys.

# 

# \## Complaint Lifecycle

# 

# &#x20;   SUBMITTED

# &#x20;       |

# &#x20;       v

# &#x20;   UNDER\_REVIEW

# &#x20;       |

# &#x20;       v

# &#x20;   ASSIGNED

# &#x20;       |

# &#x20;       v

# &#x20;   IN\_PROGRESS

# &#x20;       |

# &#x20;       v

# &#x20;   RESOLVED

# &#x20;       |

# &#x20;       v

# &#x20;   CLOSED

# 

# Complaint status transitions are validated by the backend.

# 

# Status changes and complaint history are stored within the

# same local database transaction.

# 

# \## Complaint Priorities

# 

# \- LOW

# \- MEDIUM

# \- HIGH

# \- URGENT

# 

# \## Inter-Service Communication

# 

# \### Synchronous Communication

# 

# OpenFeign is used for REST-based communication between

# microservices.

# 

# Spring Cloud LoadBalancer and Resilience4j provide service

# instance selection and fault tolerance.

# 

# \### Asynchronous Communication

# 

# Apache Kafka is used for event-driven communication between

# Complaint Service and Notification Service.

# 

# | Kafka Topic | Producer | Consumer |

# |---|---|---|

# | complaint.created | Complaint Service | Notification Service |

# | complaint.assigned | Complaint Service | Notification Service |

# | complaint.status.updated | Complaint Service | Notification Service |

# | complaint.overdue | Complaint Service | Notification Service |

# 

# Notification processing will use unique event IDs and

# idempotent consumers to prevent duplicate notifications.

# 

# \## Security Architecture

# 

# \- Spring Security and JWT authentication.

# \- RS256 asymmetric token signing.

# \- BCrypt password encryption through hashing.

# \- Role-based access control.

# \- Resource-level authorization.

# \- JWT validation at API Gateway and protected services.

# \- Request validation using Jakarta Bean Validation.

# \- Global exception handling.

# \- Secure internal service endpoints.

# \- Authenticated WebSocket connections.

# \- Environment-based secret management.

# 

# Public registration will only create CITIZEN accounts.

# 

# Employee and administrator accounts must be provisioned

# through authorized workflows.

# 

# \## Authorization Matrix

# 

# | Operation | Citizen | Employee | Admin |

# |---|---|---|---|

# | Submit complaint | Yes | No | No |

# | View complaints | Own only | Assigned only | All |

# | Update complaint status | No | Assigned only | Authorized |

# | Assign employee | No | No | Yes |

# | Manage departments | No | No | Yes |

# | View notifications | Own only | Own only | Own only |

# 

# \## Application Workflow

# 

# 1\. Citizen registers and logs in.

# 2\. Citizen submits a complaint with an image and location.

# 3\. System generates a unique complaint ID.

# 4\. Complaint is routed to the relevant department.

# 5\. Administrator assigns an employee.

# 6\. Kafka publishes a complaint assignment event.

# 7\. Notification Service notifies the employee.

# 8\. Employee updates complaint progress.

# 9\. Citizen receives real-time updates through WebSocket.

# 10\. Employee resolves the complaint.

# 11\. Citizen views the final complaint status and history.

# 

# \## API Overview

# 

# | Service | Base API Path |

# |---|---|

# | Auth \& User Service | /api/users |

# | Department Service | /api/departments |

# | Category Management | /api/categories |

# | Employee Management | /api/employees |

# | Complaint Service | /api/complaints |

# | Notification Service | /api/notifications |

# 

# WebSocket endpoint: /ws/notifications

# 

# All public API requests will be routed through the API Gateway.

# 

# \## Repository Structure

# 

# &#x20;   SmartCivic/

# &#x20;   |-- backend/

# &#x20;   |   |-- discovery-server/

# &#x20;   |   |-- api-gateway/

# &#x20;   |   |-- auth-service/

# &#x20;   |   |-- department-service/

# &#x20;   |   |-- complaint-service/

# &#x20;   |   |-- notification-service/

# &#x20;   |-- frontend/

# &#x20;   |-- database/

# &#x20;   |-- docs/

# &#x20;   |-- docker-compose.yml

# &#x20;   |-- .gitignore

# &#x20;   |-- README.md

# 

# Docker Compose and other deployment files will be added

# during the deployment phase.

# 

# \## Standard Backend Package Structure

# 

# &#x20;   com.smartcivic.servicename/

# &#x20;   |-- config/

# &#x20;   |-- controller/

# &#x20;   |-- dto/

# &#x20;   |-- entity/

# &#x20;   |-- repository/

# &#x20;   |-- service/

# &#x20;   |-- exception/

# &#x20;   |-- client/

# &#x20;   |-- messaging/

# 

# Packages will be created according to each service's

# responsibilities.

# 

# \## Development Responsibilities

# 

# \### Payal Kogde

# 

# \- Auth \& User Service.

# \- Authentication and authorization.

# \- Spring Security, JWT and BCrypt.

# \- Eureka Discovery Server.

# \- Spring Cloud API Gateway.

# \- Spring Cloud LoadBalancer.

# \- Resilience4j.

# \- Kafka infrastructure and consumers.

# \- Notification Service.

# \- WebSocket and email notifications.

# \- Authentication and notification frontend.

# 

# \### Akshada Kakade

# 

# \- Department Service.

# \- Department, employee and category management.

# \- Complaint Service.

# \- Complaint submission and assignment.

# \- Complaint tracking and audit history.

# \- SLA escalation.

# \- Kafka event producers.

# \- Complaint status management.

# \- Citizen, employee and admin dashboards.

# \- Complaint mapping and image uploads.

# 

# \### Shared Responsibilities

# 

# \- System architecture and API contracts.

# \- Database design.

# \- Security enforcement.

# \- Integration testing.

# \- GitHub collaboration and code reviews.

# \- Docker and Docker Compose.

# \- Project documentation.

# 

# \## Git Branching Strategy

# 

# \- main: Stable release branch.

# \- develop: Integrated development branch.

# \- feature/\*: Individual feature development.

# 

# All features will be developed in separate branches,

# reviewed through pull requests and merged into develop.

# 

# \## Local Development

# 

# \### Prerequisites

# 

# \- Java 21 JDK

# \- Node.js LTS and npm

# \- MySQL

# \- Git

# \- Docker and Docker Compose

# \- Spring Tool Suite or another Java IDE

# 

# \### Run Discovery Server

# 

# From the repository root on Windows:

# 

# &#x20;   cd backend\\discovery-server

# &#x20;   mvnw.cmd spring-boot:run

# 

# Eureka Dashboard:

# 

# &#x20;   http://localhost:8761

# 

# Additional service setup instructions will be added as

# development progresses.

# 

# \## Testing Strategy

# 

# \- Unit testing using JUnit and Mockito.

# \- Spring Boot integration testing.

# \- REST API testing using Postman.

# \- Authentication and authorization testing.

# \- Inter-service communication testing.

# \- Kafka event processing testing.

# \- Duplicate notification testing.

# \- Circuit breaker and service failure testing.

# \- End-to-end application workflow testing.

# 

# \## Deployment Strategy

# 

# \- Docker container for each Spring Boot application.

# \- Docker Compose for local deployment.

# \- Service-specific database configuration.

# \- Kafka infrastructure.

# \- Environment variables for sensitive configuration.

# \- Persistent volumes for databases and broker data.

# \- Service health checks.

# \- Optional cloud deployment.

# 

# \## Development Roadmap

# 

# \- \[x] GitHub repository initialization

# \- \[x] Initial project structure

# \- \[x] Eureka Discovery Server implementation

# \- \[ ] SmartCivic migration verification

# \- \[ ] Spring Cloud API Gateway

# \- \[ ] Auth \& User Service

# \- \[ ] Department Service

# \- \[ ] Complaint Service

# \- \[ ] Notification Service

# \- \[ ] Apache Kafka integration

# \- \[ ] WebSocket integration

# \- \[ ] SLA escalation

# \- \[ ] Geo-based complaint mapping

# \- \[ ] React frontend

# \- \[ ] Integration and security testing

# \- \[ ] Docker deployment

# \- \[ ] Final documentation

# 

# \## Project Status

# 

# Under Active Development

# 

# \## Development Team

# 

# \- Payal Kogde

# \- Akshada Kakade

# 

# Developed as a C-DAC academic project.

# 

