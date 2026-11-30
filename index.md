# PalateCAT

**Go • PostgreSQL • sqlc • REST APIs • JWT Authentication • Automated Testing**

PalateCAT is a multi-tenant software platform in active development for winery tasting experiences.

The project combines my background in winery operations with my current focus in backend software engineering. Its core backend is being developed in Go with PostgreSQL and sqlc, with an emphasis on API design, authentication and authorization, tenant-aware data access, automated testing, and maintainable application architecture.

> **Development status:** Active  
> **Source code:** Private  
> **Repository purpose:** Public technical showcase

This repository documents the system architecture, implemented backend capabilities, testing approach, security design, and development roadmap without publishing the private application source.

---

## Why PalateCAT?

Winery tasting experiences combine several interesting software problems:

- Structured product and varietal data
- Winery-specific content
- Tasting sessions and experiences
- Guest preferences
- Food and wine pairings
- Authentication and administrative access
- Multi-tenant data boundaries
- Future personalization and AI-assisted experiences

PalateCAT is an independent project that allows me to explore those problems while building a backend system using technologies and engineering practices aligned with my professional software-development goals.

---

# Current Backend

The backend is implemented in **Go** and uses **PostgreSQL** as its relational data store.

`sqlc` generates type-safe Go data-access code from SQL queries, keeping database behavior explicit while reducing manual mapping between SQL results and application types.

Current backend development includes:

- REST API routing and handlers
- PostgreSQL persistence
- SQL-first data access with sqlc
- Schema migrations
- JWT-based authentication
- Role-based authorization
- Administrative and application routes
- Automated middleware testing
- Automated API validation with Postman

---

# Implemented Application Areas

Current backend work includes API and data-access functionality for application areas including:

### Wineries

Winery records form a central domain in the application and provide the organizational context for winery-specific data.

### Wines

Wine APIs support creation, retrieval, updates, deletion, filtering, and administrative workflows.

### Varietals

Varietal data provides structured grape and wine-category information used throughout the application's wine domain.

### Tasting Sessions

Session functionality provides the foundation for interactive tasting experiences and associated user activity.

### User Preferences

Preference data supports storing information used to personalize the tasting experience.

### Pairing Items & Experiences

Pairing functionality represents food-and-wine relationships and curated tasting experiences.

---

# Authentication & Authorization

PalateCAT includes JWT-based authentication and authorization middleware for protected backend functionality.

Automated tests cover authentication and authorization scenarios including:

- Missing authorization headers
- Malformed authorization headers
- Invalid tokens
- Valid authenticated requests
- Missing authorization claims
- Restricted access for insufficient roles
- Successful administrative access

The project treats authentication failure paths as first-class behavior rather than testing only successful requests.

---

# Database Engineering

PalateCAT uses PostgreSQL with a SQL-first data-access strategy.

The data layer includes:

- Versioned database migrations
- Relational domain modeling
- Foreign-key relationships
- sqlc-generated Go code
- Explicit SQL queries
- Type-safe application/database interaction

This approach keeps database behavior visible in SQL while providing compile-time integration with the Go application.

---

# Automated API Testing

Postman collections are used to validate API behavior across application modules.

Testing includes areas such as:

- CRUD workflows
- Bearer authentication
- Token handling
- Response validation
- HTTP status validation
- Multi-step API workflows
- Automatic identifier capture for dependent requests

This provides a repeatable way to verify API behavior as the backend evolves.

---

# Engineering Priorities

PalateCAT is being developed with several priorities in mind:

### Maintainability

The backend is organized around clear application modules and separation between routing, application logic, middleware, and persistence.

### Testability

Authentication, authorization, API behavior, and data workflows are developed with repeatable validation in mind.

### Security

Credentials and configuration are separated from application logic, protected routes require authentication, and authorization rules restrict privileged operations.

### Data Integrity

PostgreSQL relationships and explicit SQL queries provide predictable behavior and enforce relationships between application entities.

### Incremental Development

The project is developed in small, testable milestones. Features are implemented, exercised through automated or manual validation, and verified before development moves to the next major area.

---

# Architecture

At a high level, the current backend follows this flow:

**Client**  
↓  
**REST API**  
↓  
**Authentication / Authorization Middleware**  
↓  
**Application Handlers & Domain Logic**  
↓  
**sqlc Data Access**  
↓  
**PostgreSQL**

More detailed architecture notes are available here:

[Backend Architecture](docs/architecture.md)

A visual diagram of the architecture can be found here:

[PalateCAT Architecture Diagram](assets/PalateCAT_Architecture_Diagram.png)

---

# Roadmap

Several capabilities remain intentionally classified as **roadmap items rather than implemented features**.

Future development areas include:

- Containerized deployment
- Cloud infrastructure
- CI/CD automation
- Observability
- Mobile client development
- AI-assisted tasting and recommendation functionality

Separating current implementation from planned architecture is intentional so this showcase accurately represents the project's present state.

[View the Development Roadmap](docs/roadmap.md)

---

# What This Project Demonstrates

PalateCAT is my primary independent software-engineering project and currently demonstrates practical experience with:

- Go backend development
- PostgreSQL
- SQL
- sqlc
- REST API design
- JWT authentication
- Role-based authorization
- Database migrations
- Multi-domain backend architecture
- Automated API testing
- Middleware testing
- Secure configuration practices
- Git-based incremental development

The project continues to evolve as I deepen my experience with backend engineering, secure software delivery, cloud deployment, and AI-assisted application design.

---

# Documentation

- [Architecture Overview](docs/architecture.md)
- [Backend Engineering](docs/backend.md)
- [Security & Testing](docs/security-and-testing.md)
- [Development Roadmap](docs/roadmap.md)

---

## About the Source Code

The primary PalateCAT development repository remains private while the system continues active development.

This public repository intentionally focuses on **architecture, engineering decisions, implemented capabilities, testing strategy, and project evolution** rather than publishing the full application source.

---

## About Me

I'm a Computer Science graduate with a Software Engineering focus and an established background in engineering, operations, and winery production.

My current technical focus is backend software development, particularly APIs, relational databases, authentication and authorization, automated testing, and secure application design.

- [GitHub Profile](https://github.com/jg292202)
- [Computer Science ePortfolio](https://jg292202.github.io/CS499_ePortfolio)
- [LinkedIn](https://www.linkedin.com/in/joseph-glista-218a87165/)

