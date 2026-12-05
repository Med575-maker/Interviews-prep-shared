---
type: dashboard
tags: [interview, roadmap, software-engineering, system-design]
---

# 🧭 Software Engineer Interview Roadmap

> A focused path from coding fundamentals to designing and explaining production systems.

## The six pillars

1. **Java & OOP** — Core Java, collections, concurrency and object-oriented design.
2. **Clean Code & Design** — SOLID, design patterns, refactoring and architecture.
3. **System Design** — HLD, LLD, distributed systems, reliability and trade-offs.
4. **Backend Engineering** — Spring Boot, JPA, REST, security and testing.
5. **Data Engineering** — SQL, ACID, isolation, indexes and query performance.
6. **Delivery & Frontend** — Angular, RabbitMQ, Docker, Kubernetes, CI/CD and observability.

## Study map

### Java and clean design
- [[Java/Java Core]]
- [[Java/Collections & Functional Programming]]
- [[Java/Multithreading & Concurrency]]
- [[Architecture/SOLID Principles & OOP Design]]
- [[Java/Design Patterns]]
- [[Java/Clean Code & Refactoring]]

### Architecture and system design
- [[Architecture/System Design Fundamentals]]
- [[Architecture/System Design Deep Dive]]
- [[Architecture/System Design Case Studies]]
- [[Architecture/Low-Level Design & UML]]
- [[Architecture/Clean Architecture & DDD]]
- [[Architecture/Microservices]]

### Backend and testing
- [[Spring/Spring Boot]]
- [[Spring/Spring Boot Interview Bank]]
- [[Spring/Spring Data JPA]]
- [[Spring/Spring Security]]
- [[Spring/Keycloak Integration]]
- [[Testing/JUnit & Mockito]]
- [[Messaging/RabbitMQ]]

### Databases
- [[Databases/SQL & Relational Databases]]
- [[Databases/Database Internals & Indexes]]
- [[Databases/ACID Transactions & Concurrency]]

### Frontend and infrastructure
- [[Frontend/Angular/Angular Fundamentals]]
- [[Frontend/Angular/Angular Advanced & RxJS]]
- [[Frontend/Angular/Angular Interview Bank]]
- [[DevOps/Docker & Kubernetes]]
- [[DevOps/CI-CD & DevOps]]

## Suggested 8-week path

| Week | Focus | Practical output |
|---|---|---|
| 1 | Java, OOP, collections and concurrency | Explain and code core concepts |
| 2 | SOLID, clean code and design patterns | Refactor a messy Java service |
| 3 | Spring Boot, REST, JPA and testing | Build a tested API |
| 4 | SQL, ACID, isolation and indexes | Solve SQL tasks and inspect query plans |
| 5 | Security, Keycloak and Angular | Secure and connect a frontend feature |
| 6 | RabbitMQ and microservices | Build an async workflow with retry and DLQ |
| 7 | System design, HLD and LLD | Design two systems and defend trade-offs |
| 8 | Docker, Kubernetes, CI/CD and mock interviews | Deploy and explain the full project |

Adjust the pace to your available time. Understanding matters more than finishing fast.

## System design practice order

1. Order Management System
2. Notification Platform
3. URL Shortener
4. Real-Time Data Processing Platform
5. File Processing / Batch Platform

For every design: requirements → estimates → APIs/data → architecture → failure cases → trade-offs.

## Main portfolio project

Build an Order Management System:
- Spring Boot REST API and clear domain boundaries.
- Relational database with migrations, constraints and indexes.
- ACID transactions for local business operations.
- Keycloak for authentication and authorization.
- RabbitMQ for asynchronous events.
- Outbox and idempotent consumers where needed.
- Angular frontend.
- JUnit, Mockito and integration tests.
- Docker Compose, Kubernetes manifests and CI/CD.
- Logs, metrics and traces.

## Weekly routine

- [ ] Study one topic in small blocks.
- [ ] Explain it without reading.
- [ ] Reproduce one code example or diagram.
- [ ] Answer five interview questions aloud.
- [ ] Apply the concept to the portfolio project.
- [ ] Review mistakes after 1–2 days.

## Interview answer formula

**What it is → How it works → When to use → Trade-off → Example from a real system.**

## Readiness checklist

- [ ] Explain Java and OOP clearly.
- [ ] Apply SOLID and recognize violations.
- [ ] Choose patterns based on the problem.
- [ ] Explain clean / hexagonal architecture and DDD basics.
- [ ] Design a system from requirements.
- [ ] Explain scalability, consistency and failure handling.
- [ ] Explain ACID, isolation, locking and indexes.
- [ ] Build and test Spring Boot APIs.
- [ ] Explain RabbitMQ delivery and idempotency.
- [ ] Explain Docker, Kubernetes and CI/CD.
- [ ] Defend trade-offs without memorized answers.
