# Technical Decisions, Iteration, and Lessons Learned

## Overview
This page evaluates the main technical decisions made during development of the flight booking system and explains how those decisions affected the final product. It also shows how the system evolved through iterative problem-solving, what alternatives were considered, and what lessons were learned from implementation and testing.

The project was built to satisfy the COMP2850 specification for a flight booking system with:
- a customer-facing booking system
- an airline management system
- a user interaction system for modifications, cancellations, complaints, and notifications-style feedback

In addition to the basic specification, the project also explored enhanced functionality such as route visualisation and loyalty features.

## Development Approach
The team chose to build the system as a full-stack web application with:
- a React frontend
- a Kotlin + Ktor backend
- a PostgreSQL-style database layer managed through Exposed and Flyway
- automated frontend and backend testing
- separate CI workflows for frontend, backend, and integration checks

This structure was chosen because it separated interface, business logic, and persistence clearly. That made the system easier to divide across team members and easier to extend as more features were added.

## Key Technical Decisions and Their Impact

### 1. Separate frontend and backend architecture
A major decision was to separate the application into a React frontend and a Kotlin backend API.

#### Why this was chosen
This architecture gave a clear division between:
- presentation logic
- business logic
- data access

It also made it easier to work on booking flows, admin tools, and service logic independently.

#### Impact
Positive impact:
- clearer separation of concerns
- easier testing of frontend and backend independently
- easier to add new pages and endpoints over time
- more realistic architecture for a booking platform

Trade-off:
- more integration complexity than a single monolithic app
- required careful coordination between frontend requests and backend responses

#### Alternative considered
A simpler all-in-one backend-rendered solution would have reduced integration overhead, but it would have made the UI less flexible and reduced opportunities to demonstrate modern frontend development.

#### Lesson learned
A split architecture improves maintainability, but only if API contracts stay consistent. Several later fixes and tests were needed to make sure frontend expectations matched backend responses.

### 2. Using Kotlin + Ktor for the backend
The backend was implemented in Kotlin using Ktor rather than a heavier framework.

#### Why this was chosen
Ktor gave the team:
- lightweight routing
- direct control over request handling
- a good fit with Kotlin language features
- flexibility when building custom booking and admin logic

#### Impact
Positive impact:
- backend behaviour was explicit and readable
- route handling and validation could be implemented directly
- easier to understand how business rules were enforced

Trade-off:
- more manual setup was required for routing, validation, and auth behaviour
- some functionality that larger frameworks provide automatically had to be implemented by hand

#### Alternative considered
A more opinionated framework might have provided more built-in conventions, but Ktor allowed the team to demonstrate stronger understanding of how the backend worked internally.

#### Lesson learned
Using a lightweight backend framework gives more control, but also places greater responsibility on the team to enforce validation, structure, and consistency manually.

### 3. Token-based authentication with separate customer and admin flows
The system uses lightweight bearer-token authentication, with separate handling for customer users and administrators.

#### Why this was chosen
This was a practical design for coursework scope because it:
- allowed protected routes to be demonstrated clearly
- separated customer and admin behaviour
- was easier to implement than a full production auth system

#### Impact
Positive impact:
- admin-only routes could be protected
- customer and admin access were kept distinct
- login and profile behaviour could be tested directly

Trade-off:
- this is not as strong as signed JWTs or secure session-based auth
- token expiry and refresh behaviour were not implemented

#### Alternative considered
A production-style JWT solution was considered conceptually, but would have increased implementation complexity significantly for limited coursework benefit.

#### Lesson learned
A simpler authentication model can be acceptable for demonstration purposes, but its limitations must be acknowledged clearly and tested carefully.

### 4. Server-side validation of booking and admin actions
A key technical decision was to keep important validation on the backend rather than relying only on the frontend.

#### Why this was chosen
Frontend validation improves user experience, but it is not secure on its own. Requests can be forged or modified, so the backend needed to reject invalid or unsafe operations.

#### Impact
Positive impact:
- empty or malformed requests were rejected cleanly
- invalid booking operations such as modifying cancelled bookings were blocked
- admin routes rejected invalid or missing authorization

Trade-off:
- more validation logic had to be written and maintained
- backend route handlers became more detailed

#### Alternative considered
Relying more heavily on frontend checks would have reduced backend work, but it would have created weaker guarantees and would not have met the expectations of a reservation system.

#### Lesson learned
Important business rules should always be enforced server-side, even if similar checks already exist in the UI.

### 5. Simulated payment flow rather than live payment integration
The project includes booking payment behaviour but does not use a real payment gateway.

#### Why this was chosen
A simulated flow was appropriate for coursework because:
- it avoided handling real card processing
- it allowed booking confirmation behaviour to be demonstrated safely
- it kept the project achievable within the module scope

#### Impact
Positive impact:
- the end-to-end booking journey could still be completed
- the frontend could support payment-style interactions and saved-card UX
- the backend could store booking payment metadata for demonstration

Trade-off:
- this does not represent a real PCI-compliant payment system
- some real-world security and failure scenarios are not covered

#### Alternative considered
A live or sandbox payment provider such as Stripe would have been more realistic, but would also have added setup complexity and external dependency risk.

#### Lesson learned
For coursework systems, simulation can be a sensible engineering choice, but it should never be presented as equivalent to production-grade payment handling.

### 6. Adding route maps and loyalty features as integrated enhancements
The project went beyond the basic specification by integrating features such as route visualisation and loyalty/reward functionality.

#### Why this was chosen
These enhancements were chosen because they were closely related to the airline domain and could be integrated into the rest of the system rather than feeling separate or artificial.

#### Impact
Positive impact:
- improved user experience
- strengthened the realism of the booking system
- supported the “extensions and improvements” part of the specification

Trade-off:
- introduced more complexity in frontend state and backend data handling
- created more testing and integration work

#### Alternative considered
Other extension ideas could have been implemented, but these were selected because they complemented the booking journey directly.

#### Lesson learned
The strongest extension features are those that feel native to the product rather than bolted on purely for marks.

## Evidence of Iterative Problem-Solving

### Example 1. Security testing evolved from basic auth tests to clearer dedicated evidence
Initially, the project had some authentication-related tests, but not a clearly documented security testing structure.

The team improved this by:
- adding more explicit route-level auth rejection tests
- documenting current and missing security coverage in a dedicated checklist
- distinguishing general functional tests from dedicated security-oriented tests

This shows iterative improvement because the testing strategy became more explicit and better justified over time.

### Example 2. Frontend linting exposed real code quality problems
When linting was run on the frontend, it did not just reveal formatting issues. It also exposed:
- conditional React hook usage
- incorrect effect patterns
- unused values and test-environment problems

These issues were then fixed rather than ignored. This improved:
- code consistency
- maintainability
- reliability of component behaviour

This is a strong example of iterative problem-solving because an automated tool revealed deeper implementation problems, not just cosmetic ones.

### Example 3. Backend linting required both tooling setup and style decisions
The backend did not originally have a configured linter. A backend Kotlin linter was added and then used to identify style issues across the codebase.

This led to:
- importing a real backend lint process into Gradle
- cleaning import issues and formatting drift
- defining project-level style decisions explicitly through backend lint configuration

This is important because it demonstrates that consistency was not assumed; it was enforced and improved during development.

### Example 4. Route-level testing revealed hidden integration assumptions
A security-oriented route test originally targeted a profile endpoint but failed because the route depended on database setup inside the test harness.

Instead of forcing the test to pass artificially, the test was redesigned to target an equivalent admin route that validated the same security boundary without depending on DB state.

This is a good example of iterative problem-solving because:
- the failure was investigated
- the underlying cause was understood
- the test was revised to remain meaningful and stable

## Alternatives Considered

### Monolithic vs split architecture
A simpler monolithic architecture would have been easier initially, but the split frontend/backend structure gave better maintainability and clearer technical separation.

### Simpler validation vs stronger backend validation
The team could have relied more on frontend form checks, but stronger backend validation was a better fit for a reservation system where incorrect requests must be rejected reliably.

### Minimal testing vs layered testing
Only basic functionality tests would have been quicker to write, but the project benefited more from combining:
- unit-style service tests
- route-level integration tests
- frontend component/API tests
- CI automation

### Production-grade auth vs coursework-scope auth
A stronger authentication model would have been more realistic, but the lightweight token approach was a deliberate scope decision that still demonstrated protected routes and role separation.

## Lessons Learned

### 1. Clear separation of concerns helps teams move faster
Keeping UI logic, API logic, and database logic separate made the system easier to extend and debug.

### 2. Tooling improves code quality when used properly
Linting and automated tests did not just confirm quality; they actively revealed issues that needed to be fixed.

### 3. Simpler technical choices are acceptable if they are justified honestly
Not every decision needs to maximise realism. In coursework, a simpler design can be the right choice if its limitations are explained clearly.

### 4. Integration work often reveals the most important problems
Many useful improvements came from connecting parts of the system together rather than building them in isolation.

### 5. Evidence matters as much as implementation
It is not enough to claim that code is secure, tested, or consistent. Clear documentation, linting, and automated tests provide stronger evidence.

## Conclusion
The final system reflects a series of deliberate technical choices rather than a single fixed design from the start. Some decisions prioritised simplicity and coursework scope, while others prioritised maintainability, realism, and evidence of good software engineering practice.

The most important outcome is not that every decision was perfect, but that decisions were made consciously, revised when necessary, and supported by testing, tooling, and reflection. That iterative process improved both the technical quality of the project and the team’s understanding of software design trade-offs.
