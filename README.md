# Aviation Navigation Data Manager (AviationDB)

This repository is a **practice enterprise-style full-stack project** designed to mirror a professional aviation navigation data maintenance system.

---

## Mentoring Plan (Step-by-Step)

We will build this in phases so you learn how real teams structure and grow systems:

1. **System architecture** ✅ (this document)
2. **Backend project structure** ✅ (this document)
3. **Database schema design** ✅ (this document)
4. Backend scaffolding (Spring Boot + Maven + Flyway + JPA)
5. Frontend scaffolding (Angular 17 + feature modules)
6. First module end-to-end: **Airport CRUD**
7. Tracing, debugging, testing, and enterprise best practices

---

## 1) System Architecture (Enterprise-Oriented)

### High-level architecture

```text
[Angular 17 UI]
   |
   | HTTP/JSON (REST)
   v
[Spring Boot API]
   |
   | Service Layer + Business Rules
   v
[JPA/Hibernate Repositories]
   |
   | SQL
   v
[PostgreSQL 16]
```

### Why this shape is used in enterprise systems

- **Frontend (Angular)** handles user workflows, forms, validation feedback, and filtering/pagination UI behavior.
- **REST API (Spring Boot)** exposes stable contracts for internal/external consumers.
- **Service layer** centralizes business rules and orchestration (instead of scattering logic in controllers).
- **Repository layer** isolates persistence concerns and query definitions.
- **PostgreSQL** provides reliable transactional storage and relational integrity for aviation data.
- **Flyway** controls schema evolution through versioned migrations (critical for team collaboration and CI/CD reliability).

### Cross-cutting concerns from day one

- DTO boundaries between API and domain entities
- bean validation
- global exception handling
- structured logging
- test strategy (unit + integration)
- pagination/filtering conventions
- versioned API (`/api/v1/...`)

---

## 2) Backend Project Structure (Spring Boot 3, Java 21)

Use a layered and domain-oriented package structure so engineers can navigate quickly:

```text
backend/
  pom.xml
  src/
    main/
      java/com/aviationnav/
        AviationNavApplication.java

        config/
          OpenApiConfig.java
          JacksonConfig.java

        common/
          exception/
            GlobalExceptionHandler.java
            ResourceNotFoundException.java
            BusinessValidationException.java
          logging/
            RequestLoggingFilter.java
          dto/
            ApiErrorResponse.java
            PageResponse.java

        airport/
          controller/
            AirportController.java
          service/
            AirportService.java
            impl/
              AirportServiceImpl.java
          repository/
            AirportRepository.java
          entity/
            Airport.java
          dto/
            AirportRequest.java
            AirportResponse.java
            AirportFilterRequest.java
          mapper/
            AirportMapper.java

        runway/
          ... (same pattern)
        taxiway/
          ...
        navaid/
          ...
        waypoint/
          ...
        airspace/
          ...
        procedure/
          ...

    resources/
      application.yml
      db/migration/
        V1__init_schema.sql
        V2__seed_reference_data.sql

    test/
      java/com/aviationnav/
        airport/
          service/
            AirportServiceImplTest.java
          controller/
            AirportControllerTest.java
          repository/
            AirportRepositoryTest.java
```

### Package responsibilities

- **controller**: HTTP concerns only (request/response, status codes, auth annotations).
- **service**: business logic, validation orchestration, transaction boundaries.
- **repository**: database access and query methods.
- **entity**: persistence model mapped to database tables.
- **dto**: API contracts (never expose entity internals directly).
- **mapper**: entity ↔ DTO conversion logic.
- **common**: reusable infrastructure (exceptions, pagination response envelope, logging).

### Naming and conventions

- REST endpoints: plural nouns (`/api/v1/airports`).
- IDs: `UUID` preferred for distributed-safe identifiers.
- audit fields on major tables (`created_at`, `updated_at`, `created_by`, `updated_by`).
- soft delete when required by traceability constraints (`is_deleted`).

---

## 3) Database Schema Design (PostgreSQL + Flyway)

Below is a realistic initial schema for your domain. This is intentionally normalized enough for enterprise practice while still approachable.

### Core tables

#### `airport`
- `id UUID PK`
- `icao_code VARCHAR(4) UNIQUE NOT NULL`
- `iata_code VARCHAR(3)`
- `name VARCHAR(200) NOT NULL`
- `city VARCHAR(100)`
- `country_code CHAR(2) NOT NULL`
- `latitude DECIMAL(10,7) NOT NULL`
- `longitude DECIMAL(10,7) NOT NULL`
- `elevation_ft INTEGER`
- `status VARCHAR(20) NOT NULL` (ACTIVE, INACTIVE)
- `created_at TIMESTAMP NOT NULL`
- `updated_at TIMESTAMP NOT NULL`

#### `runway`
- `id UUID PK`
- `airport_id UUID FK -> airport(id)`
- `designation VARCHAR(10) NOT NULL` (e.g., 09/27)
- `length_m INTEGER NOT NULL`
- `width_m INTEGER NOT NULL`
- `surface_type VARCHAR(30) NOT NULL` (ASPHALT, CONCRETE, GRASS)
- `lighting_available BOOLEAN NOT NULL`
- `created_at TIMESTAMP NOT NULL`
- `updated_at TIMESTAMP NOT NULL`

#### `taxiway`
- `id UUID PK`
- `airport_id UUID FK -> airport(id)`
- `code VARCHAR(20) NOT NULL`
- `name VARCHAR(120)`
- `surface_type VARCHAR(30)`
- `is_active BOOLEAN NOT NULL DEFAULT TRUE`
- `created_at TIMESTAMP NOT NULL`
- `updated_at TIMESTAMP NOT NULL`

#### `navigation_aid`
- `id UUID PK`
- `airport_id UUID NULL FK -> airport(id)`
- `identifier VARCHAR(10) NOT NULL`
- `name VARCHAR(200) NOT NULL`
- `type VARCHAR(20) NOT NULL` (VOR, NDB, ILS, DME)
- `frequency VARCHAR(20)`
- `latitude DECIMAL(10,7) NOT NULL`
- `longitude DECIMAL(10,7) NOT NULL`
- `elevation_ft INTEGER`
- `service_volume VARCHAR(20)`
- `status VARCHAR(20) NOT NULL`
- `created_at TIMESTAMP NOT NULL`
- `updated_at TIMESTAMP NOT NULL`

#### `waypoint`
- `id UUID PK`
- `identifier VARCHAR(10) UNIQUE NOT NULL`
- `name VARCHAR(200)`
- `type VARCHAR(20) NOT NULL` (ENROUTE, TERMINAL)
- `latitude DECIMAL(10,7) NOT NULL`
- `longitude DECIMAL(10,7) NOT NULL`
- `created_at TIMESTAMP NOT NULL`
- `updated_at TIMESTAMP NOT NULL`

#### `airspace`
- `id UUID PK`
- `name VARCHAR(200) NOT NULL`
- `classification VARCHAR(5) NOT NULL` (A, B, C, D, E, F, G)
- `lower_limit_ft INTEGER NOT NULL`
- `upper_limit_ft INTEGER NOT NULL`
- `controlling_authority VARCHAR(120)`
- `country_code CHAR(2) NOT NULL`
- `created_at TIMESTAMP NOT NULL`
- `updated_at TIMESTAMP NOT NULL`

#### `procedure`
- `id UUID PK`
- `airport_id UUID FK -> airport(id)`
- `name VARCHAR(120) NOT NULL`
- `procedure_type VARCHAR(30) NOT NULL` (SID, STAR, APPROACH)
- `runway_designation VARCHAR(10)`
- `transition_name VARCHAR(120)`
- `version INTEGER NOT NULL DEFAULT 1`
- `status VARCHAR(20) NOT NULL`
- `effective_from DATE NOT NULL`
- `effective_to DATE`
- `created_at TIMESTAMP NOT NULL`
- `updated_at TIMESTAMP NOT NULL`

### Relationship overview

- One **airport** has many **runways**.
- One **airport** has many **taxiways**.
- One **airport** has many **procedures**.
- One **airport** may have many localized **navigation aids**.
- **waypoints** and **airspaces** are typically shared global references, not always airport-bound.

### Suggested indexes for realistic performance

- `airport(icao_code)` unique index
- `airport(country_code, status)` composite index
- `runway(airport_id)` index
- `taxiway(airport_id, is_active)` composite index
- `navigation_aid(identifier, type)` composite index
- `waypoint(identifier)` unique index
- `procedure(airport_id, procedure_type, status)` composite index

### Suggested Flyway migration plan

- `V1__init_schema.sql`: create all base tables + keys + indexes.
- `V2__seed_reference_data.sql`: insert sample airports, runways, navaids, waypoints.
- `V3__add_audit_columns.sql`: if you choose to introduce `created_by`/`updated_by` later.

---

## What comes next (next mentoring step)

In the next step we will scaffold the **backend Spring Boot project** with:
- Maven dependencies
- baseline `application.yml`
- first Flyway migration
- Airport entity/repository/service/controller skeleton

