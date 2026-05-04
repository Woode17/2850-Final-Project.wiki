```md
# Testing and Quality Assurance

## Overview
Testing was used throughout the project to improve reliability, catch regressions, and verify that both the frontend and backend behaved as expected. Because this system includes customer booking flows, authentication, loyalty features, admin tools, and route visualisation, testing was important to ensure that changes in one area did not break another.

Our testing approach combined:
- frontend unit and page-flow tests
- frontend API integration-style tests
- backend unit and service tests
- backend route-level integration tests
- manual journey testing for full user flows
- validation and error-handling checks

The goal was not only to prove that the system worked, but also to reduce unknown behaviour and improve confidence when adding new features.

## Testing Strategy
The team used a layered testing strategy.

### 1. Frontend tests
Frontend testing focused on:
- utility functions
- reusable components
- login and admin login flows
- booking flow validation and successful booking submission
- API service behaviour such as token handling and request construction

This helped ensure that the React UI behaved correctly from the user’s perspective.

### 2. Backend tests
Backend testing focused on:
- authentication token handling
- admin authentication
- loyalty points calculation
- booking service helper logic
- route-level request validation in the Ktor API

This helped verify business rules and important backend behaviour.

### 3. Manual testing
Manual testing was used for:
- full booking journeys
- manage booking flows
- cancellation and check-in flows
- loyalty redemption
- admin dashboard actions
- route map display and responsiveness

Manual testing was especially useful for user experience, layout, and end-to-end journeys that cross multiple parts of the system.

## Tools Used
The following tools were used:
- **Vitest**  
  Used for frontend automated testing.
- **Testing Library**  
  Used for rendering React components and simulating user interaction.
- **Kotlin test**  
  Used for backend unit tests.
- **Ktor test host**  
  Used for lightweight backend route and integration tests.
- **Gradle**  
  Used to run backend tests.
- **npm / Vitest CLI**  
  Used to run frontend tests.

## Frontend Testing
Frontend tests are located in the `Frontend/src/tests` folder.

### Areas Covered
The frontend test suite covers:
- utility functions such as formatting and seat pricing
- API request helpers
- login page behaviour
- admin login behaviour
- booking flow validation
- booking flow successful payment and submission

### Example Frontend Test Cases
Examples of tested behaviour include:
- price formatting returns the correct currency string
- stop labels display correctly for direct and indirect flights
- seat pricing changes depending on seat position and travel class
- login shows an error when credentials are invalid
- successful login stores the user session and navigates correctly
- admin login stores the admin token and opens the dashboard
- booking flow blocks payment when card details are incomplete
- booking flow submits correctly when payment details are valid
- API helpers attach user or admin bearer tokens correctly

### Frontend Test Files
Examples include:
- `frontend.test.jsx`
- `integration.test.jsx`
- `pageFlows.test.jsx`

These cover both lower-level logic and realistic user-facing page interactions.

## Backend Testing
Backend tests are located in `backend/src/test/kotlin`.

### Areas Covered
The backend tests cover:
- admin login token generation and validation
- user token parsing and profile token handling
- booking service helper logic
- loyalty points estimation
- CSV schedule loading
- route-level request validation for selected API endpoints

### Example Backend Test Cases
Examples of tested behaviour include:
- admin login returns a token for valid credentials
- invalid admin tokens are rejected
- user bearer tokens can be decoded into the correct user ID
- malformed authorization headers are rejected
- loyalty point estimates are correct for economy and business bookings
- booking helper logic returns the correct card brand
- booking status labels are mapped to user-friendly values
- empty request bodies are rejected before business logic runs

### Backend Integration-Style Testing
Route-level tests were added using Ktor’s testing support to verify basic API behaviour such as:
- admin authentication endpoint returns success with valid credentials
- auth endpoint rejects empty payloads
- bookings endpoint rejects empty payloads

This gives confidence that route validation works as expected even before database-heavy logic is reached.

## Manual Testing
Automated testing was supported by manual testing of the most important user journeys.

### Key Manual Journeys Tested
- searching for flights
- selecting fares and completing a booking
- logging in and restoring a session
- viewing `My Bookings`
- managing a booking
- cancelling a booking with a reason
- checking in
- redeeming loyalty rewards
- using the admin dashboard
- exporting CSV data
- viewing route maps in bookings and review pages

### Why Manual Testing Was Still Necessary
Some aspects of the system are better checked manually, especially:
- UI polish
- layout and responsiveness
- visual correctness of route maps
- error wording and clarity
- smoothness of multi-step journeys

## Validation and Error Handling
A key part of quality assurance was checking how the system behaved with invalid or unexpected input.

Examples include:
- empty request bodies
- invalid login credentials
- invalid booking payloads
- missing or incorrect booking references
- incomplete payment details
- invalid tokens
- cancelled bookings being modified or checked in
- missing airport coordinates in route map data

This was important because the brief specifically expects testing to reduce unknown behaviour and ensure graceful handling of errors.

## Bugs Found and Fixed Through Testing
Testing and manual verification helped identify and fix several issues during development. Examples include:
- `Invalid booking payload` was traced to `flightId` being sent in the wrong format
- some booking flow JSX had a `return outside of function` parser error
- `My Bookings` buttons were navigating to the wrong pages
- route map failed because many airports were missing coordinate data
- generic backend error messages were improved to return the real validation cause
- seeded demo data was not always running on restart
- manage-booking actions lacked clear visible feedback
- duplicated destination recommendations appeared on the home page

These fixes improved both correctness and usability.

## Security and Reliability Considerations
Testing also included checks related to reliability and basic security expectations.

Examples:
- bearer token handling was tested for both users and admins
- invalid credentials are rejected cleanly
- payment submission is blocked when required fields are invalid
- server-side validation is used for booking and loyalty actions
- cancelled or checked-in bookings are prevented from invalid actions

Although the project uses a simplified custom token approach rather than production JWT or session security, testing still ensured that the implemented auth flow behaved consistently.

## Test Execution
Frontend tests were run using:

```bash
cd Frontend
npm test -- --run
```

Backend tests were run using:

```bash
cd backend
.\gradlew.bat test
```

Backend compile verification was also used to confirm Kotlin changes remained valid:

```bash
cd backend
.\gradlew.bat compileKotlin
```

Frontend build verification was also used as part of quality assurance:

```bash
cd Frontend
npm run build
```

## Outcomes
The testing work improved confidence in:
- authentication flows
- booking submission
- admin login
- API request handling
- loyalty calculations
- route validation
- user-facing booking flow behaviour

It also made the project easier to maintain, because new changes could be checked against existing automated tests.

## Limitations
While testing coverage was improved, there are still areas that could be extended in future work:
- more database-backed backend integration tests
- deeper end-to-end automation
- more security-focused test cases
- higher coverage on admin workflows
- fuller automated testing of the route map component

## Future Improvements
Future testing improvements could include:
- setting up a dedicated backend test database
- adding CI to run tests automatically on pull requests
- expanding backend integration testing for booking and loyalty endpoints
- adding more accessibility testing
- increasing route-map and multi-leg booking test coverage

## Summary
Testing and quality assurance were an important part of development, not something added only at the end. The project used both automated and manual testing to validate functionality, improve reliability, and catch issues across the frontend and backend. This supported a more stable final system and demonstrated good software engineering practice.
```