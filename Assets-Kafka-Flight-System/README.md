I'll help you create a comprehensive technical design for your **KafkaSystemDesignProject** - a flight booking system that combines microservices, Kafka, and GraphQL. Let me create a high-level architecture diagram and Technical Requirements Document (TRD) for you.

## High-Level Architecture Diagram

```
flowchart TB
    subgraph "Client Layer"
        WebApp[Web Application]
        MobileApp[Mobile App]
        AdminPortal[Admin Portal]
    end

    subgraph "API Gateway Layer"
        APIGateway[API Gateway<br/>Port 8080<br/>REST + GraphQL]
    end

    subgraph "Microservices Layer"
        AuthService[Authentication Service<br/>Port 8083<br/>JWT Token Management]
        FlightService[Flight Service<br/>Port 8084<br/>Flight Inventory & Search]
        BookingService[Booking Service<br/>Port 8085<br/>Reservation Management]
        PaymentService[Payment Service<br/>Port 8086<br/>GraphQL Payment Processing]
        NotificationService[Notification Service<br/>Port 8087<br/>Email/SMS Alerts]
        CustomerService[Customer Service<br/>Port 8088<br/>User Profile Management]
    end

    subgraph "Event Streaming Layer"
        Kafka[Apache Kafka<br/>Port 9092]
        
        subgraph "Kafka Topics"
            BookingEvents[booking-events]
            PaymentEvents[payment-events]
            NotificationEvents[notification-events]
            FlightEvents[flight-events]
        end
    end

    subgraph "Data Layer"
        AuthDB[(Auth DB<br/>PostgreSQL)]
        FlightDB[(Flight DB<br/>PostgreSQL)]
        BookingDB[(Booking DB<br/>PostgreSQL)]
        PaymentDB[(Payment DB<br/>PostgreSQL)]
        CustomerDB[(Customer DB<br/>PostgreSQL)]
    end

    subgraph "External Services"
        EmailProvider[Email Service Provider]
        SMSProvider[SMS Gateway]
        PaymentGateway[Payment Gateway<br/>Stripe/PayPal]
    end

    WebApp --> APIGateway
    MobileApp --> APIGateway
    AdminPortal --> APIGateway

    APIGateway --> AuthService
    APIGateway --> FlightService
    APIGateway --> BookingService
    APIGateway --> PaymentService
    APIGateway --> CustomerService

    AuthService --> AuthDB
    FlightService --> FlightDB
    BookingService --> BookingDB
    PaymentService --> PaymentDB
    CustomerService --> CustomerDB

    BookingService -.->|Publish| BookingEvents
    PaymentService -.->|Publish| PaymentEvents
    FlightService -.->|Publish| FlightEvents
    
    BookingEvents -.->|Subscribe| NotificationService
    PaymentEvents -.->|Subscribe| BookingService
    PaymentEvents -.->|Subscribe| NotificationService
    FlightEvents -.->|Subscribe| BookingService

    NotificationService -.->|Publish| NotificationEvents
    NotificationService --> EmailProvider
    NotificationService --> SMSProvider
    PaymentService --> PaymentGateway

    Kafka --- BookingEvents
    Kafka --- PaymentEvents
    Kafka --- NotificationEvents
    Kafka --- FlightEvents
```


---

## Technical Requirements Document (TRD)

### **KafkaSystemDesignProject - Flight Booking System**

**Version:** 1.0  
**Date:** November 10, 2026  
**Project Type:** Learning & Development

---

### 1. Executive Summary

**KafkaSystemDesignProject** is a comprehensive flight booking system designed as a learning platform to master modern distributed systems architecture. The system integrates microservices, event-driven architecture using Apache Kafka, GraphQL APIs, and multiple database technologies to simulate a real-world travel agency application.

**Core Functionality:**
- Search and browse available flights
- Book flight tickets
- Process payments via GraphQL
- Manage bookings (view, modify, cancel, refund)
- Real-time notifications
- User authentication and profile management

---

### 2. System Architecture Overview

#### 2.1 Architecture Style
- **Microservices Architecture:** Independent, loosely coupled services
- **Event-Driven Architecture:** Asynchronous communication via Kafka
- **CQRS Pattern:** Separation of read and write operations where applicable
- **API Gateway Pattern:** Single entry point for all client requests

#### 2.2 Key Architectural Principles
- **Database per Service:** Each microservice owns its database
- **Event Sourcing:** Critical state changes published as events
- **Eventual Consistency:** Services sync via event streams
- **Saga Pattern:** Distributed transactions for booking flow

---

### 3. Microservices Breakdown

#### 3.1 Authentication Service (Port 8083)
**Responsibilities:**
- User registration and login
- JWT token generation and validation
- Role-based access control (Customer, Admin, Agent)
- Password management

**Technology Stack:**
- Spring Boot 3.5+
- Spring Security
- JWT (JSON Web Tokens)
- PostgreSQL
- BCrypt for password hashing

**Database Schema:**
- Users (id, username, email, password_hash, role, created_at)
- Tokens (id, user_id, token, expiry, revoked)

---

#### 3.2 Flight Service (Port 8084)
**Responsibilities:**
- Flight inventory management
- Flight search and filtering
- Seat availability tracking
- Pricing management
- Flight schedule updates

**Technology Stack:**
- Spring Boot 3.5+
- Spring Data JPA
- PostgreSQL
- Redis (caching for search results)

**Database Schema:**
- Flights (id, flight_number, origin, destination, departure_time, arrival_time, aircraft_type)
- Seats (id, flight_id, seat_number, class, availability, price)
- Airlines (id, name, code)

**Kafka Integration:**
- **Publishes:** `flight-events` (FlightCreated, FlightUpdated, SeatsUpdated)

---

#### 3.3 Booking Service (Port 8085)
**Responsibilities:**
- Create flight reservations
- Hold seats temporarily (15-minute timeout)
- Booking lifecycle management
- Cancellation and refund requests
- Booking status tracking

**Technology Stack:**
- Spring Boot 3.5+
- Spring Data JPA
- PostgreSQL
- Kafka Producer & Consumer

**Database Schema:**
- Bookings (id, user_id, flight_id, status, booking_reference, created_at, expires_at)
- BookingPassengers (id, booking_id, passenger_name, seat_number, price)
- BookingHistory (id, booking_id, status_change, timestamp)

**Booking States:**
- PENDING → CONFIRMED → PAID → COMPLETED
- PENDING → EXPIRED
- PAID → CANCELLED → REFUNDED

**Kafka Integration:**
- **Publishes:** `booking-events` (BookingCreated, BookingConfirmed, BookingCancelled)
- **Consumes:** `payment-events` (PaymentCompleted, PaymentFailed)

---

#### 3.4 Payment Service (Port 8086) - GraphQL
**Responsibilities:**
- Process payments via GraphQL mutations
- Payment method management
- Refund processing
- Payment status queries
- Integration with external payment gateways

**Technology Stack:**
- Spring Boot 3.5+
- Spring for GraphQL
- PostgreSQL
- Stripe/PayPal SDK

**GraphQL Schema:**
```graphql
type Payment {
  id: ID!
  orderId: String!
  amount: Float!
  currency: String!
  status: PaymentStatus!
  paymentMethod: String!
  transactionId: String
  createdAt: String!
}

enum PaymentStatus {
  PENDING
  COMPLETED
  FAILED
  REFUNDED
}

type Mutation {
  processPayment(input: PaymentInput!): Payment!
  refundPayment(paymentId: ID!): Payment!
}

type Query {
  getPayment(id: ID!): Payment
  getPaymentByBooking(bookingId: String!): Payment
}
```


**Kafka Integration:**
- **Publishes:** `payment-events` (PaymentCompleted, PaymentFailed, RefundProcessed)

---

#### 3.5 Notification Service (Port 8087)
**Responsibilities:**
- Send booking confirmations
- Payment receipts
- Flight updates and delays
- Cancellation notifications
- Pre-flight reminders

**Technology Stack:**
- Spring Boot 3.5+
- Kafka Consumer
- SendGrid/AWS SES (Email)
- Twilio (SMS)

**Kafka Integration:**
- **Consumes:** `booking-events`, `payment-events`, `flight-events`
- **Publishes:** `notification-events` (NotificationSent, NotificationFailed)

---

#### 3.6 Customer Service (Port 8088)
**Responsibilities:**
- Customer profile management
- Travel preferences
- Loyalty program integration
- Booking history
- Frequent flyer miles

**Technology Stack:**
- Spring Boot 3.5+
- Spring Data JPA
- PostgreSQL

---

### 4. Event-Driven Architecture

#### 4.1 Kafka Topics

| Topic Name | Partitions | Producers | Consumers | Event Types |
|------------|-----------|-----------|-----------|-------------|
| `booking-events` | 3 | Booking Service | Notification, Analytics | BookingCreated, BookingConfirmed, BookingCancelled |
| `payment-events` | 3 | Payment Service | Booking, Notification | PaymentCompleted, PaymentFailed, RefundProcessed |
| `flight-events` | 3 | Flight Service | Booking, Notification | FlightUpdated, FlightCancelled, DelayNotification |
| `notification-events` | 2 | Notification Service | Analytics | NotificationSent, NotificationFailed |

#### 4.2 Event Flow Example: Complete Booking Saga

1. **User initiates booking** → Booking Service creates PENDING booking
2. **Booking Service** publishes `BookingCreated` event
3. **User processes payment** → GraphQL mutation to Payment Service
4. **Payment Service** charges card, publishes `PaymentCompleted` event
5. **Booking Service** consumes event, updates booking to PAID
6. **Notification Service** consumes both events, sends confirmation email
7. **Flight Service** updates seat availability

---

### 5. Technology Stack Summary

| Component | Technology | Version |
|-----------|-----------|---------|
| Language | Java | 17+ |
| Framework | Spring Boot | 3.5+ |
| Message Broker | Apache Kafka | 3.6+ |
| Databases | PostgreSQL | 15+ |
| Caching | Redis | 7+ |
| API Gateway | Spring Cloud Gateway | 4.1+ |
| GraphQL | Spring for GraphQL | 1.3+ |
| Containerization | Docker | 24+ |
| Orchestration | Docker Compose / Kubernetes | - |
| API Testing | Postman | Latest |
| Build Tool | Maven | 3.9+ |

---

### 6. Data Flow Patterns

#### 6.1 Synchronous Communication (REST/GraphQL)
- Client → API Gateway → Services
- Authentication validation
- Real-time queries

#### 6.2 Asynchronous Communication (Kafka)
- Service-to-service event propagation
- Notification delivery
- Audit logging
- Analytics data streaming

---

### 7. Non-Functional Requirements

#### 7.1 Performance
- API response time: < 200ms (95th percentile)
- Kafka event processing: < 100ms
- Search results: < 500ms

#### 7.2 Scalability
- Horizontal scaling for all services
- Kafka partitioning for load distribution

#### 7.3 Reliability
- At-least-once delivery for critical events
- Idempotent event consumers
- Circuit breakers for external services

#### 7.4 Security
- JWT-based authentication
- HTTPS/TLS for all communications
- Encrypted sensitive data at rest
- Input validation and sanitization

---

### 8. Learning Objectives

✅ **Spring Boot:** Service development, auto-configuration, profiles  
✅ **Apache Kafka:** Producer/consumer APIs, topic management, event streaming  
✅ **GraphQL:** Schema design, mutations, queries, subscriptions  
✅ **Microservices:** Service decomposition, inter-service communication  
✅ **Databases:** JPA, PostgreSQL, schema design, migrations  
✅ **Docker:** Containerization, multi-service orchestration  
✅ **Security:** JWT, OAuth2, Spring Security  
✅ **Testing:** Unit, integration, end-to-end testing

---

### 9. Development Phases

**Phase 1 - Foundation (Weeks 1-2)**
- Set up project structure
- Implement Authentication Service
- Configure Kafka infrastructure

**Phase 2 - Core Services (Weeks 3-5)**
- Develop Flight Service
- Develop Booking Service
- Implement basic Kafka events

**Phase 3 - Payment Integration (Week 6)**
- GraphQL Payment Service
- Payment-Booking saga implementation

**Phase 4 - Notifications (Week 7)**
- Notification Service
- Email/SMS integration

**Phase 5 - Enhancement (Week 8+)**
- Customer Service
- API Gateway
- Admin portal features

---

### 10. Success Criteria

- [ ] Complete end-to-end flight booking flow
- [ ] All services containerized and orchestrated
- [ ] Event-driven communication working across services
- [ ] GraphQL payment processing functional
- [ ] Automated test coverage > 70%
- [ ] API documentation complete (Swagger/GraphiQL)

---

This TRD provides your roadmap. Would you like me to help you with:
1. **Detailed database schemas** for each service?
2. **Kafka event schemas** (JSON structure)?
3. **API endpoint specifications** for each service?
4. **Project setup guide** (folder structure, dependencies)?

Let me know what you'd like to tackle next! 🚀