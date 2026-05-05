# Security Testing and Configuration

## Overview
Security was an important consideration during the development of the flight booking project, even though the system was built for a university coursework setting rather than production use. The project includes authentication, bookings, payments, admin functionality, and database access, so it was important to avoid insecure defaults where possible and to test how the system behaved when given invalid or unauthorized input.

This page explains:
- how security was considered in the project
- how configuration and secrets were handled
- what security-related testing was performed
- where the current implementation is still simplified
- what could be improved in future

## Security Approach
The project did not aim to become a fully production-ready secure airline platform, but it did apply several sensible practices to reduce risk and demonstrate awareness of secure development.

Key security-related decisions included:
- not hard-coding database connection details directly into the source code
- hashing passwords instead of storing them in plain text
- separating customer and admin authentication
- using bearer tokens for protected requests
- validating booking and admin requests server-side
- preventing invalid actions such as modifying cancelled bookings
- avoiding storage of full card details in the frontend saved-card flow

## Configuration and Secrets

### Database credentials were not hard-coded
One important security decision was that database configuration was read from application configuration or environment variables rather than being embedded directly into source code.

In `DatabaseFactory.kt`, the backend reads values such as:
- JDBC URL
- database username
- database password
- driver class name

These are loaded from:
- `application.yaml` configuration
- or environment variables such as:
  - `DB_JDBC_URL`
  - `DB_DRIVER_CLASS_NAME`
  - `DB_USER`
  - `DB_PASSWORD`

This is a safer approach than writing credentials directly into the codebase because:
- sensitive values can be changed without editing source files
- secrets do not need to be committed to version control
- different environments can use different database settings

### Admin credentials can be overridden
The admin login also supports environment-based configuration. Although default development credentials exist for demonstration purposes, they can be replaced with environment variables.

This is more secure than permanently hard-coding only one fixed credential pair into the system.

## Authentication Security

### Password hashing
Passwords are not stored in plain text.

The backend uses **bcrypt** for password hashing, which is a much stronger approach than basic unsalted hashing. This means:
- even if the database were exposed, raw passwords would not be directly visible
- password verification happens by comparing hashes rather than storing original passwords

The project also includes support for legacy SHA-256 hashes, but these are upgraded to bcrypt on successful login. This improves security while still allowing compatibility with older seeded or historical account data.

### Token-based authentication
The system uses bearer tokens for authentication.

There are two main token types:
- customer token
- admin token

These are stored separately in the frontend:
- `token`
- `adminToken`

This separation helps ensure that customer access and admin access are not mixed together.

### Limitations of the token model
The project uses a lightweight custom bearer token rather than a signed JWT or session-based system.

This means:
- the implementation is suitable for coursework demonstration
- it is not as strong as a production authentication model
- token expiry and refresh behaviour are not implemented

This is a known limitation, but the current implementation still demonstrates role separation and protected routes.

## Payment and Card Handling

### Saved card behaviour
A saved-card feature was added to improve the booking experience, but it was designed in a safer way for the project.

The frontend:
- stores only masked card information for local reuse
- does not store the CVV
- does not keep the full raw card number in reusable saved form

This means the saved-card experience is only a local UI convenience and not a real payment vault, which avoids pretending to provide stronger payment security than the system actually has.

### No real payment gateway
The project does not connect to a live payment provider, so:
- no real payment authorization occurs
- no real financial transaction is processed
- the flow is strictly for simulation and demonstration

This keeps the project safe for coursework use, although it also means payment security is simplified compared with a real commercial system.

## Server-Side Validation
A major security principle followed in the project was that the backend is responsible for enforcing important rules.

Examples include:
- rejecting invalid login payloads
- rejecting empty request bodies
- validating booking payload structure
- rejecting invalid or unauthorized admin requests
- preventing check-in or cancellation when a booking status makes the action invalid
- validating loyalty redemption rules on the server side

This is important because frontend validation alone is never enough. A user can bypass UI checks, so the backend must still verify requests before performing actions.

## Security Testing Performed

## 1. Authentication testing
Security-related authentication testing included checking:
- login works with valid credentials
- invalid credentials are rejected
- malformed authorization headers are rejected
- user bearer tokens can be decoded into the correct user ID
- invalid admin tokens are not accepted

These tests help confirm that protected behaviour is not accidentally accessible without the correct authentication data.

## 2. Request validation testing
The backend was tested to ensure invalid requests are rejected cleanly.

Examples include:
- empty auth request bodies
- empty booking request bodies
- malformed booking payloads
- missing booking reference or surname
- missing or invalid booking IDs

This helps reduce unexpected behaviour and ensures the backend does not silently accept bad input.

## 3. Booking rule testing
Security and reliability overlap in booking logic because invalid actions should not be allowed.

Examples tested include:
- cancelled bookings cannot be modified
- cancelled bookings cannot be checked in
- checked-in bookings cannot be cancelled online
- invalid booking lookups return appropriate errors

These checks protect system integrity and prevent inconsistent state changes.

## 4. Frontend token handling tests
Frontend tests also verified that API helpers attach the correct bearer token to requests:
- user token for customer endpoints
- admin token for admin endpoints

This is important because incorrect token handling could expose the wrong backend functionality or break access separation.

## 5. Manual security checks
Manual verification was also used for:
- customer login and logout behaviour
- admin login behaviour
- access to protected pages
- behaviour after invalid token or missing token situations
- booking and loyalty actions with invalid or incomplete input

Although these are not formal penetration tests, they still provide evidence that the system was checked for obvious security and validation issues.

## Security-Related Design Decisions

### Separation of customer and admin flows
Customer and admin access are intentionally separated in both frontend and backend design.

This includes:
- separate login flows
- separate token storage
- separate API request handling
- protected admin endpoints

This is important because admin functionality includes more powerful operations such as reporting and approval of modification requests.

### Defensive error handling
The backend returns clear errors for invalid operations rather than failing silently.

Examples include:
- unauthorized access
- invalid payloads
- booking not found
- reward not found
- invalid booking status transitions


## Known Security Limitations
The current system still has some important limitations.

### 1. Simplified token model
Tokens are lightweight custom values rather than signed JWTs or secure server sessions.

### 2. No token expiry
The current token approach does not include expiry or refresh handling.

### 3. No formal rate limiting
The system does not currently apply rate limiting to login or API endpoints.

### 4. No full payment integration
Payment processing is simulated, so the project does not demonstrate integration with a real PCI-compliant payment provider.

### 5. Limited advanced security testing
Security testing focused on validation and access control rather than advanced penetration testing, automated vulnerability scanning, or formal threat modelling.

These limitations are acceptable for the scope of the project, but they are important to acknowledge honestly.

## Future Security Improvements
If the project were extended further, security could be improved by:
- replacing the custom token model with signed JWTs or secure session management
- adding token expiry and refresh behaviour
- adding rate limiting for login and sensitive endpoints
- integrating a real payment sandbox such as Stripe test mode
- improving audit logging for admin actions
- adding stronger automated security-focused tests
- using HTTPS and deployment-level hardening in hosted environments
- reviewing access control and error responses more systematically

