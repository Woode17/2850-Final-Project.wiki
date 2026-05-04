```md
# Known Issues and Future Improvements

## Overview
Although the system is functional and supports the core requirements of the flight booking project, there are still some limitations and areas that could be improved. Documenting these issues is important because it shows awareness of the current state of the system and demonstrates how the project could be developed further in a more advanced or production-level setting.

This page outlines:
- known technical and usability limitations
- areas where the current implementation is simplified
- possible future improvements for functionality, security, testing, and user experience

## Known Issues

### 1. Simplified Authentication Tokens
The project currently uses a lightweight custom bearer token approach rather than signed JWTs or server-managed sessions.

Current limitation:
- tokens are simple encoded values rather than cryptographically signed tokens
- token expiry and refresh behaviour are not implemented
- this is suitable for a university project, but not ideal for a production system

Impact:
- security is weaker than a real-world application
- token handling is less robust than industry-standard approaches

### 2. Limited Backend Integration Testing
Backend tests were added for important service logic and route validation, but full database-backed integration coverage is still limited.

Current limitation:
- some backend tests focus on helper logic or lightweight route validation
- more complete end-to-end backend tests would further improve confidence

Impact:
- some deeper interactions between routing, services, and persistence rely more heavily on manual testing than ideal

### 3. Route Map Data Quality
The route map feature depends on airport coordinate data stored locally in the frontend dataset.

Current limitation:
- airport coordinates were expanded to support project routes, but some entries may still have incomplete airport names or city labels
- if a route uses an airport not yet included in the dataset, the map may fall back to an error or partial display state

Impact:
- the route map is functional, but the supporting data could be cleaner and more complete

### 4. Multi-Leg Flight Support Is Partially Simplified
The route map component supports multiple legs and stopovers, but the wider booking system still mainly works with simpler route structures.

Current limitation:
- some backend and frontend booking flows are still oriented around single selected flights rather than rich multi-leg itinerary objects
- full layover booking behaviour is not yet as deep as a commercial airline platform

Impact:
- direct flights are handled well, but more advanced itinerary handling could be improved

### 5. Payment Flow Is Simulated
The booking payment flow validates inputs and stores booking payment details in the system, but it is not connected to a real payment gateway.

Current limitation:
- no real card authorisation or payment provider is used
- saved-card behaviour is local UI functionality rather than secure vault-based storage
- CVV is intentionally not stored

Impact:
- the payment experience works for demonstration and coursework purposes, but it is not production-ready

### 6. Some Features Depend Heavily on Seeded Demo Data
Several parts of the application, especially admin views and customer booking history, are strengthened using seeded demo users and bookings.

Current limitation:
- some pages are best demonstrated with seeded data rather than naturally accumulated user data
- demo data must be kept in sync with the schema and system behaviour

Impact:
- this is useful for showcasing functionality, but it means some experiences are partially demonstration-driven

### 7. Frontend Routing Is Custom and Lightweight
The frontend uses a lightweight state-based page switching approach rather than a full routing library such as React Router.

Current limitation:
- navigation is handled inside `App.jsx`
- browser-style deep linking and more advanced route management are limited

Impact:
- this keeps the app simple, but it is less scalable than a full routing solution

### 8. Accessibility Could Be Improved Further
The project includes structured forms, buttons, and feedback, but accessibility has not been fully audited.

Current limitation:
- there is limited formal accessibility testing
- keyboard navigation, screen-reader behaviour, and ARIA coverage could be improved further

Impact:
- the system is usable, but accessibility could be strengthened for a wider range of users

## Technical Debt

### 1. Large Frontend Pages
Some frontend pages, such as the booking flow, contain a lot of logic in a single file.

Current limitation:
- UI rendering, validation, and state management are sometimes combined in large components

Impact:
- these files are harder to maintain and refactor
- smaller subcomponents would improve readability and reuse

### 2. Repeated Error-Handling Patterns
Error handling is better than earlier in development, but some logic is still repeated across routes or frontend flows.

Current limitation:
- not all backend errors are centralised into one standard response pattern
- some frontend pages still perform page-specific interpretation of errors

Impact:
- future changes may require updates in multiple places

### 3. Local Airport Dataset Maintenance
Airport data currently lives in the frontend to support route visualisation.

Current limitation:
- airport data may become duplicated or outdated if the backend and frontend evolve separately
- a stronger central source of truth would reduce maintenance effort

Impact:
- more coordination is needed when adding new airports or routes

## Future Improvements

### 1. Upgrade Authentication and Security
A major future improvement would be to replace the simplified token approach with stronger authentication.

Possible improvements:
- use signed JWTs or secure server-side sessions
- add token expiry and refresh support
- improve admin session protection
- add stronger audit logging for privileged actions

### 2. Expand Automated Testing
Testing has already been improved, but it could be expanded further.

Possible improvements:
- add more database-backed backend integration tests
- expand frontend component coverage
- add route-map specific tests
- introduce continuous integration so tests run automatically on push or pull request

### 3. Improve Multi-Leg and Layover Support
The system could better represent complex journeys.

Possible improvements:
- support richer itinerary objects across the backend and frontend
- store stopover airports more explicitly in database-backed booking data
- improve layover visuals, timing, and transfer information

### 4. Introduce a Real Payment Provider
The payment flow could be made more realistic and secure.

Possible improvements:
- integrate Stripe or another test payment provider
- use tokenised payment methods rather than raw card input handling
- provide downloadable receipts and more complete payment records

### 5. Refactor Large Components
Maintainability would improve if some larger files were split up.

Possible improvements:
- break `BookingFlowPage.jsx` into smaller step components
- separate reusable booking form logic from page-level orchestration
- create smaller admin dashboard modules for reports, bookings, and modification requests

### 6. Improve Admin Tools
The admin side of the project could be made more sophisticated.

Possible improvements:
- add more filters and search tools
- add booking detail modals or drill-down views
- improve CSV export options
- expand reporting trends and analytics

### 7. Strengthen Accessibility
Accessibility improvements would make the system more inclusive.

Possible improvements:
- run accessibility audits
- improve keyboard support
- add more semantic labelling and ARIA support
- test with screen-reader tools

### 8. Improve Data Quality and Consistency
Several areas would benefit from cleaner or more centralised data.

Possible improvements:
- enrich airport dataset entries with complete names and city labels
- centralise airport data more cleanly
- improve consistency between frontend display models and backend response models

### 9. Add Deployment and DevOps Features
The project currently works well in development, but operational quality could be improved.

Possible improvements:
- deploy frontend and backend to hosted environments
- add CI pipelines for tests and builds
- add environment-based configuration for safer deployment
- improve logging and monitoring support

## Prioritised Next Steps
If the project were to continue, the most valuable next improvements would likely be:
- stronger authentication and token security
- expanded automated testing and CI
- richer multi-leg journey support
- improved accessibility
- refactoring larger frontend components for maintainability

These changes would give the best balance of technical quality, realism, and long-term scalability.

## Reflection
The known issues in the project are mostly not failures of core functionality, but limitations of scope, time, and complexity. The current system successfully demonstrates a full-stack booking platform with customer and admin journeys, loyalty features, testing, and route visualisation. However, recognising these limitations is important because it shows where a coursework project differs from a production-ready airline platform.

## Summary
The project meets its functional goals and demonstrates a strong range of full-stack development work, but it still has areas that could be improved. The main future opportunities are stronger security, broader automated testing, richer journey modelling, better accessibility, and deeper refactoring for maintainability. Recording these issues provides a clear roadmap for future development and shows critical evaluation of the current system.
```