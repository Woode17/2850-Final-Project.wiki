# Security Testing and Configuration

## Overview
Security was an important consideration during the development of the flight booking project, even though the system was built for a university coursework setting rather than for production use. Because the application includes authentication, bookings, payments, admin functionality, and database access, it was important to avoid insecure defaults where possible and to test how the system behaved when given invalid, malformed, or unauthorized input.

This page explains:
- how security was considered in the project
- how configuration and secrets were handled
- what security-related testing was performed
- where the current implementation is still simplified
- what could be improved in future

## Security Approach
The project was not intended to be a fully production-ready airline platform, but it still applies a number of sensible security practices to reduce risk and demonstrate secure development awareness.

Key security-related decisions included:
- not hard-coding database connection details directly into source code
- hashing passwords instead of storing them in plain text
- separating customer and admin authentication flows
- using bearer tokens for protected requests
- validating booking and admin requests on the server side
- preventing invalid booking actions such as modifying cancelled bookings
- avoiding storage of full reusable card details in the frontend saved-card flow

## Configuration and Secrets

### Database credentials were not hard-coded
One important security decision was that database configuration was read from application configuration or environment variables rather than being embedded directly in the source code.

In the backend database setup, values such as:
- JDBC URL
- database username
- database password
- driver class name

are loaded from:
- `application.yaml`
- or environment variables such as:
  - `DB_JDBC_URL`
  - `DB_DRIVER_CLASS_NAME`
  - `DB_USER`
  - `DB_PASSWORD`

This is safer than hard-coding credentials because:
- sensitive values can be changed without editing source files
- secrets do not need to be committed to version control
- different environments can use different configuration values

### Admin credentials can be overridden
The admin login also supports environment-based configuration. Although default development credentials exist for demonstration purposes, they can be replaced using environment variables.

This is more secure than relying only on one permanently fixed credential pair.

## Authentication Security

### Password hashing
Passwords are not stored in plain text.

The backend uses **bcrypt** for password hashing, which is significantly stronger than basic unsalted hashing. This means:
- raw passwords are not directly visible in the database
- password verification happens by comparing hashes rather than storing original passwords

The project also includes support for legacy SHA-256 hashes, with upgrade-to-bcrypt behaviour on successful login. This improves security while maintaining compatibility with older seeded or historical account data.

### Token-based authentication
The system uses bearer tokens for authentication.

There are two main token types:
- customer token
- admin token

These are stored separately in the frontend as:
- `token`
- `adminToken`

This separation helps prevent customer and admin access from being mixed together.

### Limitations of the token model
The project uses a lightweight custom bearer token rather than a signed JWT or session-based authentication model.

This means:
- the implementation is suitable for coursework demonstration
- it is not as strong as a production authentication design
- token expiry and refresh behaviour are not implemented

This is a known limitation, but the current implementation still demonstrates protected routes and role separation.

## Payment and Card Handling

### Saved card behaviour
A saved-card feature was added to improve the booking experience, but it was designed in a deliberately limited way for this project.

The frontend:
- stores only masked card information for local reuse
- does not store the CVV
- does not keep the full raw card number in reusable saved form

This means the saved-card feature is only a local UI convenience and not a real payment vault.

### No real payment gateway
The project does not connect to a live payment provider, so:
- no real payment authorization occurs
- no real financial transaction is processed
- the payment flow is for simulation and demonstration only

This keeps the system safe for coursework use, although it also means payment security is simplified compared with a real commercial platform.

## Server-Side Validation
A major security principle followed in the project was that the backend is responsible for enforcing important rules.

Examples include:
- rejecting invalid login payloads
- rejecting empty request bodies
- validating booking payload structure
- rejecting invalid or unauthorized admin requests
- preventing check-in or cancellation when the booking state makes the action invalid
- validating loyalty redemption rules on the server side

This is important because frontend validation alone is never sufficient. A user can bypass UI checks, so the backend must still validate requests before performing actions.

## Security Testing Performed
The project includes both automated and manual security-related testing. A dedicated checklist was also added to document current coverage and future security test priorities.

### 1. Authentication testing
Security-focused authentication testing included checking that:
- login works with valid credentials
- invalid credentials are rejected
- malformed authorization headers are rejected
- valid customer bearer tokens resolve to the correct user ID
- invalid admin tokens are rejected
- customer tokens are rejected when used on admin routes
- non-`Bearer` authorization schemes are rejected on protected admin routes

These tests help confirm that protected behaviour is not accidentally accessible without the correct authentication data.

### 2. Request validation testing
The backend was also tested to ensure invalid requests are rejected cleanly.

Examples include:
- empty auth request bodies
- empty booking request bodies
- malformed booking payloads
- missing booking reference or surname
- missing or invalid booking IDs
- invalid admin modification request IDs

This reduces unexpected behaviour and helps ensure the backend does not silently accept bad input.

### 3. Booking rule testing
Security and reliability overlap in booking logic because unsafe or invalid state changes should not be allowed.

Examples tested include:
- cancelled bookings cannot be modified
- cancelled bookings cannot be checked in
- checked-in bookings cannot be cancelled online
- invalid booking lookups return appropriate errors

These checks protect system integrity and help prevent inconsistent or unauthorized state changes.

### 4. Frontend token handling tests
Frontend tests also verified that API helpers attach the correct token to requests:
- customer token for customer endpoints
- admin token for admin endpoints

This is important because incorrect token handling could expose the wrong backend functionality or break access separation.

### 5. Manual security checks
Manual verification was also used for:
- customer login and logout behaviour
- admin login behaviour
- access to protected pages
- behaviour with missing or invalid tokens
- booking and loyalty actions with invalid or incomplete input

Although these are not formal penetration tests, they still provide evidence that the system was checked for obvious security and validation issues.

### 6. Dedicated security testing checklist
To make security coverage more explicit, a dedicated checklist was added to the repository in `SECURITY_TESTING.md`.

This checklist:
- records the security-related tests that already exist
- distinguishes general functional testing from dedicated security testing
- identifies missing areas such as booking ownership checks, injection-style payload tests, rate limiting, and CI security scanning

This improves traceability and makes future security improvements easier to plan and evidence.

## Security-Related Design Decisions

### Separation of customer and admin flows
Customer and admin access are intentionally separated in both frontend and backend design.

This includes:
- separate login flows
- separate token storage
- separate API request handling
- protected admin endpoints

This matters because admin functionality includes more powerful operations such as reporting and approval of modification requests.

### Defensive error handling
The backend returns clear errors for invalid operations rather than failing silently.

Examples include:
- unauthorized access
- invalid payloads
- booking not found
- reward not found
- invalid booking status transitions

This makes the system easier to test and reduces ambiguity around incorrect or unsafe requests.

## Known Security Limitations
The current system still has several important limitations.

### 1. Simplified token model
Tokens are lightweight custom values rather than signed JWTs or secure server-side sessions.

### 2. No token expiry
The current token approach does not include expiry or refresh handling.

### 3. No formal rate limiting
The system does not currently apply rate limiting to login or other sensitive endpoints.

### 4. No full payment integration
Payment processing is simulated, so the project does not demonstrate integration with a real PCI-compliant payment provider.

### 5. Limited advanced security testing
Security testing currently focuses mainly on validation and access control rather than advanced penetration testing, automated vulnerability scanning, or formal threat modelling.

These limitations are acceptable for the scope of the coursework, but they are important to acknowledge honestly.

## Future Security Improvements
If the project were extended further, security could be improved by:
- replacing the custom token model with signed JWTs or secure session management
- adding token expiry and refresh behaviour
- adding rate limiting for login and sensitive endpoints
- adding booking ownership enforcement tests for customer-facing actions
- adding injection-style tests for login, booking lookup, and complaint input
- integrating a real payment sandbox such as Stripe test mode
- improving audit logging for admin actions
- adding dependency and static-analysis security scanning in CI
- using HTTPS and deployment-level hardening in hosted environments
- reviewing access control and error responses more systematically
