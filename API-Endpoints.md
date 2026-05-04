```md
# API Endpoints

## Overview
The backend exposes a REST-style API built using **Ktor**. The frontend communicates with this API to handle flight search, authentication, bookings, loyalty features, complaints, and admin functionality.

The base URL during development is:

```text
http://localhost:8080/api
```

The frontend accesses these routes through `Frontend/src/services/api.js`, which centralises request building, token handling, and error management.

## API Structure
The API is split into the following main areas:
- home and flight search
- customer authentication
- bookings
- loyalty and rewards
- complaints
- admin authentication
- admin reports and booking management

This structure keeps the backend organised and makes it easier for the frontend to call only the endpoints relevant to each page.

## Authentication
The system uses **Bearer token authentication** for both customer and admin users.

### Customer authentication
Customer endpoints use a token stored in the browser under:

```text
localStorage["token"]
```

Authenticated requests send:

```http
Authorization: Bearer <token>
```

### Admin authentication
Admin endpoints use a separate token stored under:

```text
localStorage["adminToken"]
```

This keeps customer and admin sessions separate.

## Home and Flight Search

### `GET /api/home`
Returns the data needed for the home page.

This may include:
- featured destinations
- best offers
- hero content
- nearest airport information

This endpoint is used by:
- the landing page
- home page destination and offer sections

### `GET /api/flights`
Searches available flights.

Query parameters:
- `from`
- `to`
- `departureDate`

Example:

```http
GET /api/flights?from=LBA&to=DUB&departureDate=2026-04-15
```

This endpoint is used by:
- the search form
- the flight results page

## Customer Authentication

### `POST /api/auth/register`
Creates a new customer account.

Example request body:

```json
{
  "firstName": "John",
  "lastName": "Smith",
  "email": "john@example.com",
  "phone": "07123456789",
  "password": "password123"
}
```

Successful responses return:
- an authentication token
- the created user profile

This endpoint is used by:
- the register page
- the login and account setup part of booking flow

### `POST /api/auth/login`
Logs in an existing customer.

Example request body:

```json
{
  "email": "john@example.com",
  "password": "password123"
}
```

Successful responses return:
- an authentication token
- the user profile

This endpoint is used by:
- the login page
- the booking flow sign-in panel

### `GET /api/auth/profile`
Returns the currently authenticated customer profile.

Required header:

```http
Authorization: Bearer <token>
```

This endpoint is used by:
- frontend session restore in `AuthContext`
- account-aware UI such as navbar, rewards, and bookings

## Bookings

### `GET /api/bookings`
Returns bookings for a customer.

Query parameter:
- `userId`

Example:

```http
GET /api/bookings?userId=1
```

This endpoint is used by:
- the `My Bookings` page

### `GET /api/bookings/lookup`
Looks up a booking by reference and passenger last name.

Query parameters:
- `ref`
- `lastName`

Example:

```http
GET /api/bookings/lookup?ref=LEEDS1A&lastName=Smith
```

This endpoint is used by:
- the `Manage Booking` page
- the `Check In` page

### `POST /api/bookings`
Creates a new booking.

Example request body:

```json
{
  "userId": 1,
  "flightId": "321",
  "travelClass": "economy",
  "seats": ["12A"],
  "extras": ["priority"],
  "totalPrice": 99,
  "passengers": [
    {
      "firstName": "John",
      "lastName": "Smith",
      "dateOfBirth": "1999-02-02",
      "passportNumber": "GB123456789",
      "email": "john@example.com",
      "phone": "07123456789"
    }
  ],
  "payment": {
    "cardholderName": "John Smith",
    "cardNumber": "4111111111111111",
    "expiryMonth": 12,
    "expiryYear": 2030,
    "cvv": "123",
    "billingPostalCode": ""
  }
}
```

Successful responses return:
- booking reference
- booking status
- hydrated booking details

This endpoint is used by:
- the final payment step of the booking flow

### `PUT /api/bookings/{id}`
Updates a booking or creates a modification request.

Path parameter:
- `id`

Example request body:

```json
{
  "status": "pending",
  "requestType": "date_change",
  "description": "Requested change to outbound flight"
}
```

This endpoint is used by:
- manage booking modification flows
- extras or change requests

### `POST /api/bookings/{id}/cancel`
Cancels a booking.

Path parameter:
- `id`

Example request body:

```json
{
  "reason": "Unable to travel due to illness"
}
```

This endpoint is used by:
- the cancellation flow in manage booking

### `POST /api/bookings/{id}/checkin`
Checks in a booking and returns boarding pass information.

Path parameter:
- `id`

This endpoint is used by:
- the check-in page
- `My Bookings` quick action buttons

## Loyalty and Rewards

### `GET /api/loyalty`
Returns the authenticated customer’s loyalty summary.

Required header:

```http
Authorization: Bearer <token>
```

The response includes:
- points balance
- lifetime points
- tier
- next tier progress
- redeemable rewards
- redeemed benefits

This endpoint is used by:
- the rewards page

### `POST /api/loyalty/redeem`
Redeems a loyalty reward.

Required header:

```http
Authorization: Bearer <token>
```

Example request body:

```json
{
  "rewardId": "voucher_10",
  "pointsCost": 500
}
```

This endpoint is used by:
- reward redemption actions in the loyalty page

## Complaints

### `POST /api/complaints`
Submits a complaint.

Required header:

```http
Authorization: Bearer <token>
```

Example request body:

```json
{
  "subject": "Delayed refund",
  "message": "My refund has not been processed yet."
}
```

This endpoint is used by:
- the complaint submission page

## Admin Authentication

### `POST /api/admin/auth/login`
Logs in an admin user.

Example request body:

```json
{
  "username": "admin",
  "password": "admin12345"
}
```

Successful responses return:
- an admin token

This endpoint is used by:
- the admin login page

## Admin Endpoints

### `GET /api/admin/bookings`
Returns all bookings for admin view.

Required header:

```http
Authorization: Bearer <adminToken>
```

This endpoint is used by:
- the admin dashboard booking list

### `GET /api/admin/metrics`
Returns summary dashboard metrics.

Required header:

```http
Authorization: Bearer <adminToken>
```

Examples of returned values include:
- total bookings
- cancellations
- total revenue
- active users
- popular route

This endpoint is used by:
- the admin dashboard metrics cards

### `GET /api/admin/reports`
Returns more detailed reporting information.

Required header:

```http
Authorization: Bearer <adminToken>
```

Examples of returned values include:
- bookings by status
- revenue per route
- monthly revenue
- cancellation reasons
- loyalty member activity

This endpoint is used by:
- the reports section of the admin dashboard

### `POST /api/admin/modification-requests/{id}/decision`
Allows an admin to approve or reject a modification request.

Path parameter:
- `id`

Required header:

```http
Authorization: Bearer <adminToken>
```

Example request body:

```json
{
  "decision": "approve",
  "note": "Approved after availability check"
}
```

This endpoint is used by:
- admin review and resolution of booking modification requests

## Error Handling
Most endpoints return JSON error responses in a format similar to:

```json
{
  "error": "Message explaining the problem"
}
```

Examples include:
- invalid auth payload
- invalid booking payload
- missing or invalid booking ID
- missing booking reference or last name
- unauthorized access
- reward not found
- booking not found

The frontend API layer then normalises some of these into more user-friendly messages.

## How the Frontend Uses the API
The frontend does not usually call `fetch` directly from page components. Instead, requests are centralised in:

```text
Frontend/src/services/api.js
```

This file is responsible for:
- building API URLs
- attaching authentication headers
- selecting the correct user or admin token
- normalising error messages
- exposing helper functions such as:
  - `login`
  - `register`
  - `getFlights`
  - `getBookings`
  - `createBooking`
  - `getLoyalty`
  - `adminGetReports`

This keeps page components cleaner and improves maintainability.

## How the Backend Handles the API
The routes are defined in:

```text
backend/src/main/kotlin/flightbooking/Routing.kt
```

`Routing.kt` receives the HTTP request and delegates the main logic to backend services such as:
- `AuthService`
- `BookingService`
- `FlightService`
- `LoyaltyService`
- `ComplaintService`
- `AdminService`

This keeps routing separate from business logic and database operations.

## Security and Access Control
The API uses lightweight custom bearer tokens rather than production JWTs.

Security-related behaviours include:
- customer endpoints requiring a valid customer token where appropriate
- admin endpoints requiring a valid admin token
- invalid credentials returning unauthorized errors
- invalid request bodies returning bad request errors
- backend validation preventing invalid booking and loyalty actions

Although this is a simplified approach, it was sufficient for the scope of the university project and still demonstrates role-based access separation.

## Strengths of the API Design
The current API design supports the system well because:
- endpoints are grouped clearly by feature area
- frontend requests are centralised in one file
- business logic is delegated to service classes
- validation is handled server-side
- customer and admin access are separated

This makes the project easier to understand, test, and extend.

## Limitations
There are still areas where the API could be improved in future:
- stronger token security such as JWT or sessions
- more formal endpoint versioning
- fuller multi-leg route support in booking payloads
- more database-backed integration tests
- more consistent pagination and filtering for admin endpoints

## Future Improvements
Possible future API improvements include:
- replacing the lightweight token approach with signed JWTs
- adding token expiry and refresh behaviour
- expanding support for multi-leg and layover bookings
- adding more structured validation and error schemas
- increasing automated integration coverage for booking and loyalty routes
- adding CI to automatically test API behaviour on pull requests

## Summary
The API is the connection layer between the React frontend and the Kotlin/Ktor backend. It supports all major system features, including authentication, flight search, booking creation, booking management, loyalty rewards, complaints, and admin reporting. Centralising business logic in backend services and routing requests through well-defined endpoints helped keep the project organised, maintainable, and easier to explain.
```