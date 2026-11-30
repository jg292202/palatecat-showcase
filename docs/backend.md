# PalateCAT Backend Development

## Overview

The PalateCAT backend is being developed in **Go** with **PostgreSQL** and **sqlc**.

The current backend foundation includes REST API routing, relational persistence, SQL-first data access, database migrations, authentication and authorization middleware, administrative routes, and automated API validation.

My primary focus during this stage of development has been building the core application domains and establishing predictable patterns for database access, HTTP handling, authentication, testing, and incremental development.

## Technology Stack

### Go

Go is used for the backend API and application logic.

The backend separates major responsibilities into packages for:

- Authentication
- Configuration
- Database access
- HTTP handlers
- Server functionality
- Middleware

This structure keeps infrastructure, request handling, authentication, and persistence concerns separated rather than concentrating them in a single application layer.

### PostgreSQL

PostgreSQL provides persistent relational storage for the application.

The database schema is developed through versioned migrations so changes remain explicit as the project evolves.

### sqlc

PalateCAT uses sqlc to generate Go data-access code directly from SQL queries.

The development flow is:

SQL Schema & Migrations  
↓  
SQL Queries  
↓  
sqlc Generation  
↓  
Type-Safe Go Data Access  
↓  
Application Handlers

This approach allows database behavior to remain visible in SQL while reducing manual mapping between PostgreSQL results and Go application types.

### pgx

The backend uses the PostgreSQL pgx driver through Go database interfaces.

### HTTP Routing

The current API uses Gorilla Mux for HTTP route registration and request routing.

## Backend Structure

Conceptually, the private development repository separates the backend into the following responsibilities:

- **Application entry point** - starts and configures the API
- **Authentication** - JWT and staff authentication functionality
- **Configuration** - runtime and environment configuration
- **Database layer** - migrations, SQL queries, and sqlc-generated code
- **Handlers** - domain-specific API and administrative handlers
- **HTTP/server layer** - server-related functionality
- **Middleware** - JWT authentication and administrative authorization

The public showcase intentionally documents this structure without reproducing the private source repository.

## Database Migrations

The backend currently contains versioned migrations for application areas including:

- Users
- Wineries
- Wines
- Tasting sessions
- Varietals
- Pairing items
- Pairing experiences
- User preferences
- Staff users
- Staff refresh tokens

Maintaining schema changes as migrations provides an explicit history of database evolution rather than relying on manually recreated development databases.

## SQL-First Data Access

Database operations are defined in SQL source files and used by sqlc to generate corresponding Go code.

The current SQL query layer includes application domains such as:

- Wineries
- Wines
- Varietals
- Tasting sessions
- User preferences
- Pairing items
- Pairing experiences
- Staff users
- Staff refresh tokens

Working directly with SQL makes database behavior easier to inspect and reason about while sqlc provides compile-time integration with the Go application.

It has also made schema and type alignment an important part of development. Changes to database structures or queries must remain consistent with the generated Go types and the handlers that consume them.

## REST API Development

Current API development spans several application domains.

### Wineries

Winery functionality includes operations for:

- Creating wineries
- Listing wineries
- Retrieving individual wineries
- Updating wineries
- Deleting wineries

Separate protected administrative routes provide privileged winery-management functionality.

### Wines

Wine functionality includes operations for:

- Listing wines
- Retrieving individual wines
- Creating wines
- Updating wines
- Deleting wines

The backend also contains separate administrative wine routes protected by authentication and administrative authorization.

### Varietals

Varietal functionality supports create, list, retrieve, update, and delete operations.

Protected administrative equivalents are maintained separately.

### Tasting Sessions

Session functionality includes:

- Session creation
- Session retrieval
- Session updates
- Session deletion

The backend also contains additional session-oriented operations supporting the broader tasting workflow.

### User Preferences

User-preference functionality supports:

- Preference creation
- Preference retrieval
- Preference updates
- Preference deletion

### Pairing Items

Pairing-item functionality includes:

- Creating pairing items
- Retrieving individual pairing items
- Updating pairing items
- Deleting pairing items
- Listing pairing items associated with wines

### Pairing Experiences

Pairing-experience functionality supports:

- Creating experiences
- Listing experiences
- Retrieving individual experiences
- Updating experiences
- Deleting experiences

### Staff Authentication

Staff authentication currently includes endpoints for:

- Signup
- Login
- Token refresh
- Logout

## Administrative API

Privileged functionality is separated under protected administrative routes.

Administrative requests pass through:

JWT Authentication  
↓  
Administrative Authorization  
↓  
Administrative Handler

The backend currently applies this pattern to administrative functionality for:

- Wineries
- Wines
- Varietals
- Pairing items
- Pairing experiences

This keeps privileged operations explicitly separated from general application routes.

## Configuration

Runtime configuration is kept separate from application logic.

The backend expects sensitive configuration such as the JWT secret and PostgreSQL connection information to be provided through the runtime environment.

The public showcase intentionally excludes:

- `.env` files
- JWT secrets
- Database credentials
- Private development configuration
- Production configuration

## API Validation

Postman collections are used alongside backend development to validate API behavior across application modules.

The collections exercise areas including:

- CRUD workflows
- Expected HTTP status codes
- Response structures
- Required response fields
- Bearer authentication
- Token handling
- Generated resource identifiers
- Multi-step request workflows

Some collections automatically capture identifiers returned by create operations and reuse them in subsequent requests.

This allows a workflow such as:

Create Resource  
↓  
Capture Generated ID  
↓  
Retrieve Resource  
↓  
Update Resource  
↓  
Delete Resource

to be exercised repeatedly rather than treating every API request as an isolated test.

## Development Workflow

The backend has been developed incrementally.

A typical feature workflow follows this pattern:

1. Define or update the database schema.
2. Add or revise SQL queries.
3. Generate Go data-access code with sqlc.
4. Align handlers with the generated database types.
5. Register API routes.
6. Exercise successful request behavior.
7. Exercise expected failure behavior.
8. Validate the workflow with Postman.
9. Add or refine automated tests where appropriate.
10. Commit a stable milestone before moving to the next application area.

This workflow has been particularly useful for identifying mismatches between database schema, SQL queries, sqlc-generated code, handler types, API contracts, and authentication behavior.

## Engineering Priorities

Several priorities guide the backend development.

### Explicitness

Database behavior remains visible in SQL, while application behavior remains separated across domain handlers, middleware, configuration, and persistence code.

### Type Safety

sqlc connects SQL queries to generated Go types while keeping the underlying database behavior explicit.

This provides compiler-assisted feedback when database operations and application code fall out of alignment.

### Testability

Authentication, authorization, and API workflows are developed with repeatable validation in mind.

The project combines Go-level tests for middleware behavior with broader API workflow validation through Postman.

### Maintainability

Application responsibilities are separated so authentication, persistence, HTTP handling, and domain behavior can evolve without unnecessary coupling.

### Security

Authentication and privileged authorization are implemented as reusable middleware rather than being duplicated independently across administrative handlers.

Sensitive runtime configuration is expected to come from the environment rather than being embedded directly into application logic.

### Incremental Delivery

The project is developed in small functional milestones that can be tested and stabilized before additional complexity is introduced.

This keeps changes easier to reason about and makes regressions easier to isolate when they occur.

## Current Focus

Current backend work is focused on strengthening the existing application foundation before moving farther into deployment infrastructure and client development.

Areas of continued development include:

- Tenant-aware authorization
- Broader automated Go testing
- Request validation
- Consistent API error handling
- Database integration testing
- API contract refinement
- Technical documentation

Infrastructure such as containerized deployment, cloud hosting, CI/CD, centralized observability, AI integration, and the dedicated mobile client remains part of the broader development roadmap rather than the current implemented backend.

## What the Backend Currently Demonstrates

The current PalateCAT backend provides practical experience across several areas of backend software engineering:

- Go application development
- PostgreSQL
- SQL
- sqlc
- REST API design
- Relational data modeling
- Database migrations
- JWT authentication
- Role-based administrative authorization
- Middleware design
- Environment-based configuration
- Automated middleware testing
- Postman API testing
- CRUD workflow validation
- Incremental Git-based development

PalateCAT continues to evolve as I deepen my experience with secure backend development, relational databases, testing, deployment, and application architecture.

## Related Documentation

- [Architecture](architecture.md)
- [Security & Testing](security-and-testing.md)
- [Development Roadmap](roadmap.md)
- [PalateCAT Showcase](../README.md)
