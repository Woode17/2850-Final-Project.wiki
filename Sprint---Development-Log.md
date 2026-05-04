# Sprint Development Log

## Overview
This page records the development of the flight booking project across multiple sprints.

This sprint log provides evidence of:
- incremental development
- planning and implementation over time
- feature progression
- bug fixing and refinement
- reflection on what worked well and what could be improved

## Sprint Structure
The project was developed iteratively rather than being built all at once. Each sprint focused on a particular area of the system, with earlier sprints establishing core functionality and later sprints adding refinement, testing, and realism.

Typical sprint activities included:
- reviewing requirements and user stories
- selecting tasks for implementation
- building frontend and backend features
- testing and debugging
- updating documentation and the wiki
- reflecting on issues and next steps

## Sprint 1: Project Setup and Core Planning

### Goals
The first sprint focused on establishing the foundation of the project.

Main aims:
- define the overall project scope
- gather requirements from the product owner
- identify personas and user needs
- create early user stories
- design the initial structure of the system
- set up the repository and development environment

### Work Completed
During this sprint, the team:
- created the project repository
- established the initial GitHub wiki structure
- documented early requirements
- wrote personas and user stories
- began wireframing key pages
- planned the database structure and major entities
- agreed the frontend and backend technology stack

### Outcomes
By the end of Sprint 1:
- the project had a clear scope
- early design work was in place
- the team had an agreed technical direction
- planning documentation had begun

### Reflection
This sprint was important because it reduced uncertainty early and ensured that later development had a clear direction. The main challenge was balancing ambition with what could realistically be delivered in the timeframe.

## Sprint 2: Core System Implementation

### Goals
The second sprint focused on building the core full-stack flight booking system.

Main aims:
- set up the backend API using Ktor
- connect the application to the database
- implement core schema and migrations
- build the frontend structure
- support searching for flights and viewing results

### Work Completed
During this sprint, the team:
- created the main backend application structure
- implemented database configuration and migrations
- defined core schema tables
- built the base frontend layout and page structure
- implemented home page and flight search
- created the flight results flow
- connected the frontend to backend flight endpoints

### Outcomes
By the end of Sprint 2:
- the system could search and display flights
- the frontend and backend were successfully connected
- the main data model was in place
- the application had a working full-stack foundation

### Reflection
This sprint created the backbone of the project. A key success was getting the frontend, backend, and database working together early, because that reduced integration risk later.

## Sprint 3: Booking, Authentication, and Core User Flows

### Goals
The third sprint focused on the main customer journey.

Main aims:
- implement customer registration and login
- support customer booking creation
- handle payment form flow
- create booking records and related passenger/payment data
- enable customers to view their bookings

### Work Completed
During this sprint, the team:
- implemented customer authentication
- added token-based session handling
- created booking request handling in the backend
- built the frontend booking flow
- added passenger and payment collection forms
- implemented booking confirmation behaviour
- connected `My Bookings` to backend booking retrieval

### Outcomes
By the end of Sprint 3:
- customers could register and log in
- users could complete a booking flow
- bookings were stored in the database
- customer-facing booking history was available

### Reflection
This sprint delivered one of the most important project milestones, because it enabled the main end-to-end user journey. The biggest challenge was making sure frontend payloads matched backend expectations.

## Sprint 4: Post-Booking Features and Admin Functionality

### Goals
The fourth sprint focused on features beyond the initial booking itself.

Main aims:
- implement manage booking
- support check-in
- build the admin login and dashboard
- support viewing and managing booking data on the admin side
- add reporting features

### Work Completed
During this sprint, the team:
- created booking lookup by reference and surname
- added manage booking actions such as modifications and cancellation
- implemented check-in behaviour
- added admin authentication
- built the admin dashboard
- added metrics, reports, and booking exports
- supported modification request review and decision handling

### Outcomes
By the end of Sprint 4:
- the system supported pre-flight and post-booking actions
- admin users could log in separately
- the dashboard displayed booking and reporting data
- the system felt more like a complete airline platform rather than just a basic booking form

### Reflection
This sprint expanded the project significantly and added operational depth. One challenge was making the admin tools both functional and realistic without letting them become overly complex.

## Sprint 5: Loyalty, Demo Data, and Realism Improvements

### Goals
The fifth sprint focused on making the project richer and more believable.

Main aims:
- implement the loyalty scheme
- add rewards and redemptions
- improve seeded data
- strengthen the user experience with more realistic behaviour
- improve the quality of admin demo scenarios

### Work Completed
During this sprint, the team:
- added loyalty points earning and tier logic
- added rewards and redeemed benefits
- connected loyalty to completed bookings
- updated rewards UI
- created richer admin and customer demo data
- added realistic fake accounts and bookings
- improved visibility of seeded booking history and admin records
- expanded cancellation reasons and seeded request examples

### Outcomes
By the end of Sprint 5:
- the project supported a complete loyalty system
- the demo experience became much stronger
- the admin dashboard had more realistic data to present
- the customer side felt more complete and engaging

### Reflection
This sprint added strong presentation value. The seeded demo content made the application easier to showcase and helped make the booking and reporting flows feel more authentic.

## Sprint 6: UX Refinement, Route Visualisation, and Bug Fixing

### Goals
The sixth sprint focused on polishing the system.

Main aims:
- improve visual quality
- fix issues discovered during testing and use
- improve `My Bookings`
- strengthen manage booking behaviour
- add route visualisation
- improve payment and flight discovery polish

### Work Completed
During this sprint, the team:
- fixed broken booking flow errors such as invalid payload handling
- corrected payload formatting issues such as `flightId`
- improved manage booking state handling and feedback
- fixed booking action buttons in `My Bookings`
- improved recommendations on the home page
- added saved-card support with partial masking
- created route visualisation for `My Bookings` and `Review & Pay`
- added compact map preview and modal route view
- improved airport coordinate coverage
- refined route map appearance and framing
- polished seeded data behaviour on restart

### Outcomes
By the end of Sprint 6:
- the system looked more complete and professional
- important customer actions worked more reliably
- route visualisation added a distinctive feature
- usability was significantly improved

### Reflection
This sprint delivered many of the details that made the project feel polished rather than merely functional. A major lesson was that user perception often depends on feedback, clarity, and stability as much as raw functionality.

## Sprint 7: Testing, Documentation, and Quality Assurance

### Goals
The final sprint focused on quality, evidence, and project maturity.

Main aims:
- add automated tests
- improve confidence in key flows
- document architecture and API behaviour
- expand the wiki
- record known issues and future improvements

### Work Completed
During this sprint, the team:
- added backend tests for auth, booking helper logic, loyalty calculations, and route validation
- added frontend tests for login, admin login, booking flow, and API helpers
- ran frontend test suites successfully
- added documentation pages for testing, API endpoints, known issues, and other project structure
- reviewed project strengths, limitations, and next steps
- improved evidence for final submission and explanation

### Outcomes
By the end of Sprint 7:
- the project had stronger quality assurance
- the wiki better reflected the development process
- the system was easier to justify and explain
- the final submission evidence was much stronger

### Reflection
This sprint was important for turning the project into a stronger assessed submission rather than just a working codebase. It highlighted the value of documentation, testing, and critical evaluation.


### Documentation and Evidence
The wiki evolved alongside development rather than only being filled in at the end, however we added to a different google docs as well and cross referenced both. Which just helped provide stronger evidence of planning, implementation, testing, and reflection.

## Key Lessons Learned
Important lessons from the development process included:
- integrating frontend and backend early reduces later risk
- realistic demo data makes complex features easier to demonstrate
- good error handling has a major impact on usability
- testing helps catch issues that manual usage may miss
- documentation is much easier to maintain when updated continuously

## Future Sprint Possibilities
If development continued beyond the current project, future sprints could focus on:
- stronger authentication and token security
- real payment integration
- deeper multi-leg itinerary support
- improved accessibility
- CI/CD automation
- deployment and monitoring
- broader automated backend integration testing
