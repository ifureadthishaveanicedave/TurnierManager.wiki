# Martial Arts Tournament Manager

A CLI-based Java application for managing martial arts tournaments. This repository contains a university project designed with a strict focus on software architecture, applying Clean Architecture, Domain-Driven Design (DDD), and SOLID principles.

## Core Features

* **Tournament Bracketing:** Automatic generation and state updating of Single Elimination and Round-Robin tournament structures.
* **Multi-Level Tie-Breaker Logic:** Resolution of score ties in Round-Robin formats via sequential validation (1. Head-to-head, 2. Submission count, 3. Shortest match time) utilizing the Strategy Pattern.
* **Hierarchical Team Scoring:** Real-time aggregation of individual match results into a global club/dojo ranking, weighted by victory type, implemented via the Composite Pattern.

## Technical Specifications

* **Language:** Java
* **Build System:** Gradle
* **Architecture:** Clean Architecture (stricly separated Domain, Use Cases, Interface Adapters, and Infrastructure layers)
* **Domain Modeling:** Domain-Driven Design (Aggregates, Entities, Value Objects)
* **Design Patterns:** Strategy Pattern, Composite Pattern
* **Testing:** JUnit, JAssert (including custom Fake/Mock object implementations)
* **Data Persistence:** Local JSON storage (Jackson/GSON)
* **User Interface:** Text-based Command Line Interface (CLI) without GUI components