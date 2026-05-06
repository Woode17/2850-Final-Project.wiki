# Agile Development

## Overview
The flight booking project was developed using an agile approach. Rather than attempting to design and build the entire system in one stage, the project was developed iteratively through smaller cycles of planning, implementation, testing, review, and refinement.

## Why Agile Was Used
Agile development was used because it supported:
- incremental progress across a large project
- regular review of work completed
- flexibility when features needed to change
- better collaboration across frontend, backend, and documentation work
- continuous improvement rather than one large final delivery

## How Agile Was Applied

### 1. Iterative development
The system was built in stages rather than all at once. Early work focused on core project setup, planning, and the main booking flow, while later work added more advanced functionality such as:
- loyalty rewards
- admin reporting
- seeded demo data
- route visualisation
- automated testing
- documentation refinement

This reflects an agile mindset of delivering a working core system first and then improving it through later iterations.

### 2. Sprint-based progress
Development was organised into multiple phases or sprint-like periods. Each stage focused on a set of features or improvements rather than trying to complete every requirement in one pass.

Examples of sprint themes included:
- project setup and planning
- backend and database foundations
- booking and authentication
- admin and manage-booking features
- loyalty and realism improvements
- route visualisation and UX refinement
- testing and documentation

This made the workload more manageable and allowed the team to measure progress over time.

### 3. Continuous refinement
Agile development was not only used for adding new features, but also for improving features after they had already been built.

Examples of refinement during the project included:
- fixing invalid booking payload issues
- improving payment handling and saved-card behaviour
- strengthening manage-booking usability
- improving seeded demo data so dashboards and booking pages were easier to demonstrate
- refining the homepage recommendation logic
- improving route visualisation design and data coverage
- expanding tests and error handling after core features were already in place

This shows that the system evolved through repeated review and improvement rather than being treated as finished after the first implementation.

### 4. Task tracking and branching
Agile working was also supported by the team’s Git and GitHub workflow. Features were developed on separate branches and then merged back once they were more stable.

This helped the team:
- work on different features in parallel
- isolate unfinished or experimental work
- manage progress more clearly
- reduce the risk of unstable changes affecting the shared codebase

The use of branches supported an agile workflow by allowing the project to develop feature by feature.

## Agile Practices Used

### User-focused design
The project was guided by personas and user stories, which helped keep development focused on user needs rather than only technical implementation.

Examples of user-focused areas included:
- fast and clear booking flow
- mobile-friendly booking access
- booking management without needing customer service
- loyalty tracking and rewards
- admin tools for managing bookings and reports

This reflects an agile principle of delivering value to users rather than simply adding technical features.

### Incremental delivery
Working features were added progressively. For example:
- the booking flow was implemented before later route-map and payment-polish enhancements
- admin booking access came before richer reporting and approval workflows
- loyalty functionality was implemented after the core booking/account flow
- tests were expanded after key system behaviour was already in place

This ensured the project remained functional while still growing in complexity.

### Feedback and adaptation
As the project developed, some features were revisited and improved after they had already been implemented. This included both technical fixes and user experience improvements.

Examples included:
- fixing navigation and payload errors
- making admin data and seeded accounts more realistic
- improving booking history and rewards presentation
- refining the homepage to avoid recommending routes that did not actually work

This demonstrates adaptation based on observation and usage, which is a key part of agile development.

## Reflection
Agile development worked well for this project because it matched the way the system naturally evolved. The team was able to build a working base system first and then repeatedly improve it as requirements became clearer, bugs were discovered, and presentation quality became more important.

The project benefited from:
- iterative implementation
- user-focused planning
- progressive refinement
- flexibility in feature development
- documentation that could evolve alongside the system