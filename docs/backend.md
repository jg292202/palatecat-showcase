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
