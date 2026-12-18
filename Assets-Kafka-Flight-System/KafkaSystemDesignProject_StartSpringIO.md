# KafkaSystemDesignProject – Start.Spring.io Setup

This document describes how to generate the **parent/root project** for `KafkaSystemDesignProject` using [start.spring.io](https://start.spring.io/).

> The goal: create a **minimal parent project** that will later host multiple microservice modules (auth, booking, flight, payment, notification, etc.).  
> All “real” features (Web, Kafka, GraphQL, DB, Security) will be added to those modules, not here.

---

## 1. Project configuration (root / parent project)

On https://start.spring.io:

- **Project:** Maven
- **Language:** Java
- **Spring Boot:** Latest stable
- **Group:** `com.yourname.kafkaflight`
- **Artifact:** `kafka-system-design-project`
- **Name:** `KafkaSystemDesignProject`
- **Description:** `Kafka-based flight booking system – parent project`
- **Packaging:** `Jar`  
  *(will be changed to `pom` later in the generated `pom.xml` so it acts as an aggregator)*
- **Java:** use your installed JDK (e.g. 21 or 17; higher if supported by Spring Boot)

---

## 2. Dependencies to select for the parent project

Add **only** these dependencies on start.spring.io:

1. **Spring Boot Actuator**
    - Reason: shared health checks and basic observability baseline.

2. **Spring Boot DevTools**
    - Reason: better local dev experience (auto‑restart, live reload support).

3. **Spring Configuration Processor**
    - Reason: metadata for configuration properties, IDE autocompletion for `application.yml` / `application.properties`.

4. *(Optional)* **Lombok**
    - Reason: if you want to use Lombok for DTOs/entities later.
    - Safe to skip if you prefer explicit getters/setters.

> Intentionally **do not** add:
> - Spring Web
> - Spring Data JPA
> - Spring Security
> - Spring for Kafka
> - Spring for GraphQL
> - Any database drivers
>
> Those belong in the individual microservice modules you’ll create under this parent project.

---

## 3. After downloading the project

After you generate and import the project into IntelliJ:

1. Open the root `pom.xml` and:
    - Change `<packaging>` to `pom` so this becomes a parent/aggregator project.
    - Later you will add `<modules>` entries for each microservice (e.g. `auth-service`, `booking-service`, etc.).

2. Create a `docs/` folder at the project root and store:
    - `KAFKA-FLIGHT-SYSTEM.md` (architecture + TRD)
    - Any additional guides (e.g. checklists, service design docs).

3. Commit this clean parent project to version control as your starting point.

---

## 4. What you’ll add later in each microservice (for quick reference)

When you create individual services (either as separate modules via IntelliJ or separate start.spring.io projects to be turned into modules), you’ll typically use:

- **Auth Service**
    - Spring Web, Spring Security, Spring Data JPA, DB driver (H2/PostgreSQL), Actuator, Kafka (optional).

- **Flight + Booking Services**
    - Spring Web, Spring Data JPA, DB driver, Spring for Kafka, Actuator, Validation.

- **Payment Service (GraphQL)**
    - Spring Web, Spring for GraphQL, Spring Data JPA, DB driver, Spring for Kafka, Actuator.

- **Notification Service**
    - Spring for Kafka, Actuator, optionally Spring Web for REST endpoints.

- **API Gateway (later)**
    - Spring Cloud Gateway, Actuator, possibly Spring Security.

This document is only about the **very first step**: generating the minimal parent project from start.spring.io so the rest can be built cleanly on top.