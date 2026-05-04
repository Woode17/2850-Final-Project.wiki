# Known Issues and Future Improvements

## Overview
Although the system is functional and supports the core requirements of the flight booking project, there are still some limitations and areas that could be improved. Documenting these issues is important because it shows awareness of the current state of the system and demonstrates how the project could be developed further in a more advanced or production-level setting.

This page outlines:
- known technical and usability limitations
- areas where the current implementation is simplified
- possible future improvements for functionality, security, testing, and user experience

## Known Issues

### Simplified Authentication Tokens
The project currently uses a lightweight custom bearer token approach rather than signed JWTs or server-managed sessions.

Current limitation:
- tokens are simple encoded values rather than cryptographically signed tokens
- token expiry and refresh behaviour are not implemented
- this is suitable for a university project, but not ideal for a production system

Impact:
- security is weaker than a real-world application
- token handling is less robust than industry-standard approaches



### Route Map Data Quality
The route map feature depends on airport coordinate data stored locally in the frontend dataset.

Current limitation:
- airport coordinates were expanded to support project routes, but some entries may still have incomplete airport names or city labels
- if a route uses an airport not yet included in the dataset, the map may fall back to an error or partial display state

Impact:
- the route map is functional, but the supporting data could be cleaner and more complete

### Payment Flow Is Simulated
The booking payment flow validates inputs and stores booking payment details in the system, but it is not connected to a real payment gateway.

Current limitation:
- no real card authorisation or payment provider is used
- saved-card behaviour is local UI functionality rather than secure vault-based storage
- CVV is intentionally not stored

Impact:
- the payment experience works for demonstration and coursework purposes, but it is not production-ready

### Some Features Depend Heavily on Seeded Demo Data
Several parts of the application, especially admin views and customer booking history, are strengthened using seeded demo users and bookings.

Current limitation:
- some pages are best demonstrated with seeded data rather than naturally accumulated user data
- demo data must be kept in sync with the schema and system behaviour

Impact:
- this is useful for showcasing functionality, but it means some experiences are partially demonstration-driven

### Frontend Routing Is Custom and Lightweight
The frontend uses a lightweight state-based page switching approach rather than a full routing library such as React Router.

Current limitation:
- navigation is handled inside `App.jsx`
- browser-style deep linking and more advanced route management are limited

Impact:
- this keeps the app simple, but it is less scalable than a full routing solution

### Accessibility Could Be Improved Further
The project includes structured forms, buttons, and feedback, but accessibility has not been fully audited.

Current limitation:
- there is limited formal accessibility testing
- keyboard navigation, screen-reader behaviour, and ARIA coverage could be improved further

Impact:
- the system is usable, but accessibility could be strengthened for a wider range of users

### Local Airport Dataset Maintenance
Airport data currently lives in the frontend to support route visualisation.

Current limitation:
- airport data may become duplicated or outdated if the backend and frontend evolve separately
- a stronger central source of truth would reduce maintenance effort

Impact:
- more coordination is needed when adding new airports or routes

## Future Improvements

### Upgrade Authentication and Security
A major future improvement would be to replace the simplified token approach with stronger authentication.

Possible improvements:
- use signed JWTs or secure server-side sessions
- add token expiry and refresh support
- improve admin session protection
- add stronger audit logging for privileged actions


## Summary
The project meets its functional goals and demonstrates a strong range of full-stack development work, but it still has areas that could be improved.
