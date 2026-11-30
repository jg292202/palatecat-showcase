# PalateCAT Architecture

## Overview

PalateCAT is a multi-tenant software platform in active development for winery tasting experiences.

The current application centers on a Go backend API with PostgreSQL persistence and SQL-first, type-safe data access through sqlc.

The system is being developed incrementally. This document distinguishes between capabilities implemented in the current backend and infrastructure or services that remain part of the project's technical roadmap.

## Current Backend Architecture

The implemented backend follows this general request flow:

Client  
↓  
REST API  
↓  
Authentication / Authorization Middleware  
↓  
HTTP Handlers  
↓  
sqlc-Generated Data Access  
↓  
PostgreSQL

The Go application separates major responsibilities across packages for:

- Authentication
- Configuration
- Database access
- HTTP handlers
- Server functionality
- Authentication and authorization middleware

Current domain-specific handlers and database queries support application areas including:

- Wineries
- Wines
- Varietals
- Tasting sessions
- User preferences
- Pairing items
- Pairing experiences
- Staff authentication
- Administrative operations

## Application Entry Point

The Go API initializes application configuration, establishes the PostgreSQL connection, creates the sqlc query layer, configures middleware, registers routes, and starts the HTTP server.

The current route structure contains both general application functionality and protected administrative routes.

Administrative routes pass through JWT authentication and administrative authorization middleware before reaching the corresponding handlers.

## Data Layer

PostgreSQL serves as the relational database for the backend.

Database development follows a SQL-first workflow:

SQL Migrations  
↓  
PostgreSQL Schema

SQL Queries  
↓  
sqlc  
↓  
Generated Go Data-Access Code  
↓  
Application Handlers

This approach keeps database behavior explicit in SQL while reducing manual mapping between query results and Go application types.

The project currently contains versioned migrations for core entities including:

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

## Authentication Architecture

Protected administrative functionality is separated from general application routes through middleware.

At a high level:

Incoming Request  
↓  
JWT Middleware  
↓  
Invalid or Missing Token → Request Rejected  
↓  
Authenticated Request Context  
↓  
Administrative Authorization  
↓  
Insufficient Role → Request Rejected  
↓  
Protected Handler

This structure keeps authentication and privileged-access checks outside individual administrative handlers and provides a reusable authorization boundary around protected functionality.

## Current Application Domains

### Wineries

Winery functionality provides one of the central organizational domains within the platform.

The backend currently includes winery handlers, SQL queries, persistence, and protected administrative operations.

### Wines

Wine functionality includes general application routes and separate administrative operations.

The API supports create, retrieve, update, delete, and listing workflows.

### Varietals

Varietal functionality provides structured wine and grape information used throughout the application's wine domain.

General and administrative operations are represented separately within the backend.

### Tasting Sessions

Session functionality provides the foundation for interactive tasting workflows.

The current backend includes session creation, retrieval, updates, deletion, and workflow-oriented operations.

### User Preferences

Preference functionality stores information associated with users and tasting experiences.

### Pairing Items

Pairing-item functionality represents individual pairing relationships associated with wines.

### Pairing Experiences

Pairing experiences provide the foundation for curated or guided food-and-wine pairing workflows.

### Staff Authentication

Staff authentication currently includes:

- Signup
- Login
- Token refresh
- Logout

## Multi-Tenant Direction

PalateCAT is being designed as a multi-tenant platform in which winery-specific data is scoped to the winery that owns it.

Tenant-aware architecture is a core design goal of the project.

The broader architecture design includes tenant identifiers within authenticated context and tenant-scoped data operations.

Additional defense-in-depth mechanisms, including database-level row security, remain part of the architecture roadmap and should not be interpreted as fully implemented production controls in the current development version.

## Architectural Principles

### Explicit Data Access

SQL remains visible and intentional rather than being hidden behind a large ORM abstraction.

The combination of PostgreSQL, explicit SQL queries, and sqlc provides direct control over database behavior while retaining type-safe integration with the Go application.

### Separation of Concerns

Authentication, middleware, HTTP handling, configuration, and database access are treated as separate application responsibilities.

This helps keep domain behavior understandable and reduces unnecessary coupling between system components.

### Testability

Authentication, authorization, and API behavior are designed so successful and failure paths can be exercised independently.

### Incremental Development

The system is being built in testable milestones rather than attempting to implement the entire target architecture at once.

Individual capabilities are implemented, validated, and stabilized before development moves into subsequent areas.

### Security by Design

Authentication, authorization, configuration, validation, and tenant isolation are treated as architectural concerns rather than features to be added only after development is complete.

## Target Architecture

The longer-term architecture extends beyond the current backend implementation.

The intended direction is:

Android Client  
↓  
Secure Cloud Entry Point  
↓  
Go Backend API  
↓  
PostgreSQL

with additional internal services supporting specialized functionality as the platform evolves.

Planned infrastructure and platform capabilities include:

- Containerized deployment
- Cloud-hosted application infrastructure
- Managed PostgreSQL
- Centralized logging and metrics
- Distributed tracing
- CI/CD automation
- AI-assisted tasting workflows
- Android client integration

These remain roadmap items unless specifically identified elsewhere in this showcase as implemented.

## Current vs. Planned

### Implemented

- Go backend API
- PostgreSQL persistence
- SQL-first data access
- sqlc-generated Go data-access code
- Database migrations
- REST API handlers
- JWT authentication middleware
- Administrative authorization
- Staff authentication workflows
- Multiple application domains
- Automated middleware tests
- Postman API validation

### Planned or Evolving

- Full tenant-isolation hardening
- Containerized deployment
- Cloud infrastructure
- CI/CD pipeline
- Centralized observability
- Android client
- Dedicated AI integration service
- Production deployment architecture

Maintaining this distinction is intentional so the public showcase accurately represents the project's current engineering state while still documenting its intended direction.

## Related Documentation

- [Backend Development](backend.md)
- [Security & Testing](security-and-testing.md)
- [Development Roadmap](roadmap.md)
- [PalateCAT Showcase](../README.md)
