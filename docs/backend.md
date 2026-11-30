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

Conceptually, the private development repository organizes the backend around the following responsibilities:

```text
cmd/
  palatecat-api/
    Application entry point

internal/
  auth/
    Authentication functionality

  config/
    Runtime configuration

  db/
    Database migrations
    SQL queries
    sqlc-generated data-access code

  handlers/
    Application REST handlers
    Administrative handlers
    Staff authentication

  http/
    Server-related functionality

  middleware/
    JWT authentication
    Administrative authorization
