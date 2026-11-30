# PalateCAT Development Roadmap

## Overview

PalateCAT is an active development project.

The current priority is establishing a reliable backend foundation before expanding into mobile, cloud, AI-assisted, and operational capabilities.

This roadmap describes the intended technical direction of the project. Items listed here should not be interpreted as completed features unless they are specifically identified as implemented elsewhere in the showcase.

## Current Foundation

### Go Backend API

The current application includes a Go backend with REST API functionality across multiple application domains.

Implemented backend areas include:

- Wineries
- Wines
- Varietals
- Tasting sessions
- User preferences
- Pairing items
- Pairing experiences
- Staff authentication
- Protected administrative operations

### PostgreSQL & sqlc

PostgreSQL provides relational persistence for the backend.

The database layer currently includes:

- Versioned schema migrations
- Explicit SQL queries
- sqlc-generated Go data-access code
- Relational application domains
- Staff authentication and refresh-token persistence

### Authentication & Authorization

The current backend includes:

- JWT authentication middleware
- Staff authentication workflows
- Protected administrative routes
- Administrative role authorization
- Automated authentication and authorization tests

### API Testing

Postman collections provide repeatable API validation across multiple application modules.

Current testing includes:

- CRUD workflows
- Authentication
- Response validation
- Resource identifier capture
- Multi-request workflows
- Success and failure behavior

## Near-Term Backend Work

The next stage of development is focused on strengthening the existing backend before introducing substantial new infrastructure.

Priority areas include:

- Expand automated Go test coverage
- Strengthen tenant-aware authorization
- Improve request validation
- Standardize API error responses
- Expand database integration testing
- Continue refining API contracts
- Improve documentation around supported workflows

The goal is to make the existing backend foundation increasingly predictable and testable before adding deployment and client complexity.

## Containerization

A future milestone is packaging the backend into a reproducible containerized environment.

The goals of this stage include:

- Consistent development and deployment environments
- Reproducible backend builds
- Simplified application packaging
- Container-based integration testing
- A foundation for cloud deployment

Containerization remains a roadmap item in this public showcase.

## Cloud Deployment

The target architecture includes cloud-hosted infrastructure for the backend and PostgreSQL database.

AWS is the current target platform in the broader architecture design.

Potential cloud capabilities include:

- Managed application hosting
- Managed PostgreSQL
- Secure secrets and configuration management
- Object storage for application media
- TLS termination
- Centralized logging
- Application monitoring

The production cloud environment has not yet been presented as an implemented capability in this showcase.

## CI/CD

Continuous integration and deployment are planned as PalateCAT moves toward containerized and hosted environments.

The intended pipeline will eventually support areas such as:

- Automated tests
- Build validation
- Security checks
- Container builds
- Deployment automation

The exact pipeline will evolve alongside the infrastructure rather than being treated as complete before a deployment target exists.

## Observability

Longer-term operational work includes improving visibility into application behavior.

Planned areas include:

- Structured application logging
- Request correlation
- API metrics
- Error monitoring
- Latency monitoring
- Distributed tracing
- Database performance visibility

Observability will become increasingly important as PalateCAT moves from local development toward hosted services.

## Android Client

PalateCAT is ultimately intended to provide a mobile tasting experience.

The product roadmap includes an Android client for winery staff and tasting guests.

Potential mobile capabilities include:

- Staff authentication
- Guided tasting sessions
- Wine information
- Tasting progression
- Guest feedback
- Preference capture
- Pairing experiences
- AI-assisted interactions

My earlier Android development work provides a foundation for this stage, but the dedicated PalateCAT mobile client remains future development.

## AI Integration

AI-assisted tasting functionality is part of the longer-term product vision.

The intended architecture treats AI as a separate concern from the core Go backend so model-related functionality can evolve independently from the primary application API.

Potential AI-assisted features include:

- Tasting-note explanations
- Wine recommendations
- Pairing recommendations
- Tasting-session summaries
- Personalized guidance based on structured wine and preference data

A dedicated AI integration service remains a planned capability rather than a completed component of the current backend.

## Security Hardening

Security development will continue throughout the roadmap.

Planned and continuing areas include:

- Expanded authorization testing
- Tenant-isolation testing
- Broader input validation
- Secure hosted configuration
- Dependency and vulnerability scanning
- Cloud identity and access controls
- Secure network boundaries
- Deployment-level TLS
- Additional audit and observability controls

Security is treated as an ongoing engineering process rather than a final pre-release task.

## Multi-Tenant Hardening

Multi-tenancy is central to the intended platform architecture.

Continued work will strengthen the boundaries between winery-specific data and operations.

Areas of continued development include:

- Tenant context in authenticated requests
- Tenant-scoped data access
- Cross-tenant access prevention
- Automated tenant-boundary testing
- Additional database-level safeguards

Database-level row security remains a potential defense-in-depth mechanism within the architecture roadmap.

## Longer-Term Architecture

The longer-term direction brings several application components together:

Android Client  
↓  
Secure Cloud Entry Point  
↓  
Go Backend API  
↓  
PostgreSQL

The backend may also communicate with a separate internal AI integration service for specialized tasting and recommendation workflows.

This separation is intended to allow the core application and AI-related functionality to evolve independently.

## Why the Roadmap Is Incremental

The goal is not to add infrastructure simply for the sake of using more technologies.

Each stage should solve a concrete engineering problem introduced by the application's growth.

### Containers

Improve reproducibility and application packaging.

### CI/CD

Improves repeatability of testing, builds, and eventual deployment.

### Cloud Infrastructure

Provides the environment needed to host the application outside local development.

### Observability

Provides visibility into application behavior after deployment.

### Android

Provides the intended mobile interface for winery staff and tasting guests.

### AI Integration

Adds specialized personalization and tasting-assistance capabilities after the core application can reliably provide structured winery, wine, session, pairing, and preference data.

## Development Philosophy

PalateCAT is intentionally being built incrementally.

My general development approach is:

1. Define the capability.
2. Implement a small functional slice.
3. Verify successful behavior.
4. Exercise expected failure behavior.
5. Validate database and API interactions.
6. Refine the implementation.
7. Commit a stable milestone.
8. Move to the next capability.

The roadmap is expected to evolve as implementation reveals better architectural choices.

That evolution is part of the engineering process rather than a deviation from it.

## Current Roadmap Summary

### Implemented Foundation

- Go backend
- PostgreSQL
- sqlc data access
- Database migrations
- REST API domains
- JWT authentication
- Staff authentication
- Administrative authorization
- Go middleware tests
- Postman API workflows

### Active Backend Development

- Tenant-aware authorization
- Expanded automated testing
- Request validation
- API consistency
- Database integration testing
- Technical documentation

### Future Platform Development

- Containerization
- Cloud deployment
- CI/CD
- Observability
- Android client
- AI integration
- Broader security hardening

## Related Documentation

- [Architecture](architecture.md)
- [Backend Development](backend.md)
- [Security & Testing](security-and-testing.md)
- ../README.md
