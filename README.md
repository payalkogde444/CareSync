# \# CareSync - Smart Healthcare Appointment \& Consultation Management System

# 

# \## Project Overview

# 

# CareSync is a full-stack healthcare appointment and consultation

# management system designed to connect patients with doctors through

# a centralized digital platform.

# 

# The application aims to provide secure user authentication,

# doctor discovery, appointment scheduling, online consultation

# payments and consultation management using a microservices

# architecture.

# 

# \## Project Objectives

# 

# \- Simplify healthcare appointment booking.

# \- Provide secure authentication and authorization.

# \- Manage doctor profiles and availability.

# \- Prevent duplicate appointment bookings.

# \- Enable secure online payments using Razorpay Test Mode.

# \- Implement independently deployable microservices.

# \- Provide role-based dashboards.

# 

# \## System Users

# 

# \- Patient

# \- Doctor

# \- Admin

# 

# \## System Architecture

# 

# CareSync follows a microservices architecture consisting of

# four business microservices and two infrastructure applications.

# 

# | Service | Responsibility | Port |

# |---|---|---|

# | Discovery Server | Service registration and discovery | 8761 |

# | API Gateway | Request routing and security | 8080 |

# | Auth Service | Authentication and authorization | 8081 |

# | Payment Service | Payment gateway integration | 8082 |

# | Doctor Service | Doctor profiles and availability | 8083 |

# | Appointment Service | Appointment and consultation management | 8084 |

# 

# \## Core Microservices

# 

# \### 1. Auth Service

# 

# \- User registration and login

# \- Spring Security integration

# \- JWT generation and validation

# \- BCrypt password hashing

# \- Role-based authorization

# \- User management

# 

# \### 2. Payment Service

# 

# \- Razorpay Payment Gateway integration

# \- Payment order creation

# \- Payment signature verification

# \- Payment status management

# \- Transaction history

# \- Webhook handling

# \- Duplicate payment prevention

# 

# \### 3. Doctor Service

# 

# \- Doctor profile management

# \- Specialization management

# \- Doctor search and filtering

# \- Consultation fee management

# \- Doctor availability

# \- Doctor profile approval

# 

# \### 4. Appointment Service

# 

# \- Appointment booking

# \- Appointment slot reservation

# \- Double-booking prevention

# \- Appointment confirmation

# \- Cancellation and rescheduling

# \- Consultation status management

# \- Appointment history

# 

# \## Technology Stack

# 

# \### Frontend

# 

# \- React.js

# \- Bootstrap

# \- Axios

# 

# \### Backend

# 

# \- Java

# \- Spring Boot

# \- Spring Data JPA

# \- Hibernate

# 

# \### Security

# 

# \- Spring Security

# \- JWT

# \- BCrypt

# \- Role-Based Access Control (RBAC)

# \- Resource-level authorization

# 

# \### Microservices Technologies

# 

# \- Netflix Eureka

# \- Spring Cloud Gateway

# \- Spring HTTP Service Client

# \- Resilience4j Circuit Breaker

# 

# \### Database

# 

# \- MySQL

# \- Database per Service Pattern

# 

# \### Payment Gateway

# 

# \- Razorpay Test Mode

# 

# \### Development and Testing Tools

# 

# \- Spring Tool Suite (STS)

# \- Visual Studio Code

# \- Postman

# \- JUnit

# \- Mockito

# \- Git and GitHub

# \- Docker and Docker Compose

# 

# \## Application Workflow

# 

# 1\. Patient registration and login.

# 2\. Search doctors by specialization.

# 3\. Check available appointment slots.

# 4\. Temporarily reserve an appointment slot.

# 5\. Pay consultation fees using Razorpay.

# 6\. Verify payment on the backend.

# 7\. Confirm appointment.

# 8\. Doctor completes consultation.

# 9\. Patient views appointment and payment history.

# 

# \## Database Architecture

# 

# Each business microservice manages its own database.

# 

# | Microservice | Database |

# |---|---|

# | Auth Service | auth\_db |

# | Payment Service | payment\_db |

# | Doctor Service | doctor\_db |

# | Appointment Service | appointment\_db |

# 

# \## Repository Structure

# 

# &#x20;   CareSync/

# &#x20;   ├── backend/

# &#x20;   │   ├── discovery-server/

# &#x20;   │   ├── api-gateway/

# &#x20;   │   ├── auth-service/

# &#x20;   │   ├── payment-service/

# &#x20;   │   ├── doctor-service/

# &#x20;   │   └── appointment-service/

# &#x20;   ├── frontend/

# &#x20;   ├── database/

# &#x20;   ├── docs/

# &#x20;   ├── .gitignore

# &#x20;   └── README.md

# 

# \## Development Responsibilities

# 

# \### Payal Kogde

# 

# \- Auth Service

# \- Authentication and authorization

# \- Spring Security and JWT

# \- Payment Service

# \- Razorpay integration

# \- Eureka Discovery Server

# \- API Gateway

# \- Resilience4j

# \- Authentication and payment UI

# 

# \### Akshada Kakade

# 

# \- Doctor Service

# \- Appointment Service

# \- Doctor availability management

# \- Appointment scheduling

# \- Consultation management

# \- Patient and doctor dashboards

# 

# \### Shared Responsibilities

# 

# \- System architecture

# \- Database design

# \- Inter-service communication

# \- GitHub collaboration

# \- Frontend and backend integration

# \- Testing and debugging

# \- Docker and deployment

# \- Project documentation

# 

# \## Development Strategy

# 

# \- Shared GitHub repository (Monorepo).

# \- Independent Spring Boot applications.

# \- Feature-based development branches.

# \- Pull requests and code reviews.

# \- Independent database ownership.

# \- REST-based inter-service communication.

# 

# \## Security and Privacy

# 

# \- Passwords will be securely hashed.

# \- Sensitive credentials will not be committed to GitHub.

# \- Protected APIs will enforce authentication and authorization.

# \- Only fictional patient data will be used for development.

# \- Payments will be processed in Razorpay Test Mode.

# 

# \## Project Status

# 

# Under Development

# 

# \## Development Team

# 

# \- Payal Kogde

# \- Akshada Kakade

# 

# Developed as a CDAC project.



