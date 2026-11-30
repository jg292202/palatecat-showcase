# PalateCAT Security & Testing

## Overview

Security and testing are treated as core parts of PalateCAT backend development rather than tasks reserved for the end of the project.

The current implementation includes:

- JWT authentication middleware
- Protected administrative routes
- Role-based administrative authorization
- Environment-based sensitive configuration
- Automated Go middleware tests
- Postman-based API validation
- Success-path and failure-path testing

The security model will continue to evolve as tenant isolation, deployment infrastructure, and additional application components are developed.

## JWT Authentication

Protected administrative requests pass through JWT authentication middleware before reaching downstream handlers.

The middleware validates authentication information and makes authenticated staff claims available through the request context.

Current automated Go tests validate scenarios including:

- Missing `Authorization` header
- Invalid authorization-header format
- Invalid JWT
- Valid JWT
- Authenticated claims being available to downstream handlers

The valid-token test verifies that authenticated staff information including the staff ID, email, and role can be retrieved from the request context after authentication succeeds.

## Administrative Authorization

Authentication establishes whether a request has valid identity information.

Authorization determines whether that authenticated caller has sufficient permission to access a privileged route.

Administrative middleware tests currently exercise:

- Missing authentication claims
- A `staff` role attempting to access an administrative route
- An `admin` role successfully reaching the protected handler

The insufficient-role test verifies that:

- The request receives a forbidden response
- The protected downstream handler is not executed

The administrative-role test verifies that an authorized request is permitted to continue to the protected handler.

## Protected Route Flow

Administrative requests conceptually follow this path:

Incoming Request  
↓  
JWT Authentication  
↓  
Invalid or Missing Authentication → Reject Request  
↓  
Authenticated Request Context  
↓  
Administrative Authorization  
↓  
Insufficient Permission → Reject Request  
↓  
Administrative Handler

This separates authentication and privileged authorization from the application-domain handlers.

## Secure Configuration

Sensitive runtime values are expected to come from environment-based configuration rather than being embedded directly into application logic.

Current examples include:

- JWT secret
- PostgreSQL connection information

The public PalateCAT showcase intentionally excludes:

- `.env` files
- JWT secrets
- Database passwords
- Access tokens
- Refresh tokens
- Private development configuration
- Production configuration

The public repository documents the engineering approach without exposing the credentials or configuration used by the private development repository.

## Automated Go Testing

Go's testing tools and `httptest` are used to exercise middleware behavior without requiring the complete application server to be started.

Current authentication and authorization tests verify behavior such as:

- Missing authentication is rejected
- Malformed authentication is rejected
- Invalid tokens do not pass authentication
- Valid tokens allow the downstream handler to execute
- Expected claims are available after successful authentication
- Missing authorization claims are rejected
- Non-admin roles cannot execute administrative handlers
- Admin roles can execute administrative handlers

Testing middleware independently provides fast feedback around security boundaries while keeping the behavior isolated from unrelated API functionality.

## Testing Failure Paths

A successful API request demonstrates only one path through a system.

Authentication and authorization depend equally on correct failure behavior.

For that reason, PalateCAT testing deliberately exercises scenarios in which:

- Authentication information is missing
- Authentication data is malformed
- Tokens are invalid
- Required authentication claims are unavailable
- An authenticated role lacks sufficient permission

Expected failure behavior is treated as part of the API contract rather than as an exceptional case that does not need verification.

## Postman API Validation

Postman collections are used to validate API behavior across multiple application domains.

Current collections exercise areas including:

- Wineries
- Wines
- Varietals
- Tasting sessions
- User preferences
- Pairing items
- Pairing experiences
- Authentication-related workflows
- Administrative operations

The collections use variables for values such as:

- Base URL
- Access token
- Refresh token
- Resource identifiers

This allows workflows to execute across multiple dependent requests.

## Response Validation

Postman tests validate API behavior beyond whether a request simply returned a response.

Depending on the workflow, checks include:

- Expected HTTP status
- JSON content type
- Required response fields
- Response-object structure
- Returned identifier consistency
- Empty response bodies for `204 No Content`
- Selected response-time thresholds

These checks help detect contract regressions while API handlers continue to evolve.

## Multi-Step API Workflows

Several Postman workflows automatically capture identifiers returned by earlier requests and reuse them later.

A typical CRUD validation flow is:

Create Resource  
↓  
Capture Generated Identifier  
↓  
Retrieve Resource  
↓  
Update Resource  
↓  
Verify Updated State  
↓  
Delete Resource  
↓  
Verify Expected Delete Response

This allows the API to be exercised as a connected workflow rather than as a collection of unrelated requests.

## Bearer Authentication

Protected API requests use Bearer authentication.

Postman collection variables allow access tokens to be reused across authenticated requests without embedding token values directly into every request definition.

Administrative API testing also includes refresh-token handling for workflows that require renewed access credentials.

## Testing Philosophy

My approach to testing PalateCAT is based on a few principles.

### Test Behavior, Not Just Execution

A request returning without crashing is not enough.

Tests should verify that:

- The expected status code was returned
- The expected response structure is present
- Important values match the requested operation
- Invalid requests are rejected appropriately

### Test Failure Cases Deliberately

Authentication failures, invalid roles, missing values, conflicts, malformed requests, and nonexistent resources are part of real API behavior.

These conditions should be exercised deliberately rather than discovered unexpectedly later.

### Keep Tests Repeatable

Where practical, test workflows use generated or captured identifiers so the same sequence can be exercised repeatedly without requiring extensive manual setup.

### Validate Incrementally

Testing happens alongside feature development.

When an endpoint or module begins working, its behavior is validated before development moves to the next major capability.

This makes regressions easier to isolate and keeps debugging focused on smaller changes.

## Security Direction

The current security implementation provides a foundation around authentication, privileged authorization, configuration, and testing.

Additional security work remains part of active development and the project roadmap.

Areas intended for continued development include:

- Stronger tenant-aware authorization
- Tenant-isolation testing
- Broader request validation
- Expanded handler tests
- Database integration testing
- Consistent error responses
- Hosted secrets management
- Deployment-level TLS
- Dependency and vulnerability scanning
- Cloud identity and access controls
- Additional audit and observability capabilities

These areas are intentionally described as continuing or planned work rather than completed production controls.

## Testing Direction

Future testing work is expected to expand beyond the current middleware and Postman coverage.

Planned areas include:

- Broader Go handler tests
- Database integration tests
- Tenant-boundary tests
- Invalid request-body testing
- Conflict scenarios
- Error-response contract testing
- Authentication lifecycle testing
- End-to-end application workflows
- Automated test execution through CI

Testing will continue to evolve alongside the system rather than being deferred until the application is feature-complete.

## What This Work Demonstrates

The current security and testing work provides practical experience with:

- JWT authentication
- Role-based authorization
- Go middleware
- `httptest`
- Request-context claims
- Protected REST API routes
- Environment-based configuration
- Bearer authentication
- Postman automation
- CRUD workflow testing
- API contract validation
- Failure-path testing
- Incremental verification

The goal is not simply to make successful requests work.

The goal is to make application behavior predictable, testable, and increasingly secure as PalateCAT evolves.

## Related Documentation

- [Architecture](architecture.md)
- [Backend Development](backend.md)
- roadmap.md
- ../README.md
