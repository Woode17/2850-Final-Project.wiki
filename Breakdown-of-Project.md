# Tech Stack

## React – Front End 
React is used to build the user-facing part of the application.

This includes:

flight search forms
results pages
booking screens
payment flow screens
customer booking history
staff/admin views

React is a good choice because it makes it easy to build reusable UI components. For example, components such as FlightCard, SearchForm, BookingSummary, and Passenger Form can be reused across the app.

React also works well for dynamic pages where data changes frequently, such as live flight availability, booking status, or filtered search results.
## Ktor – Backend 
Ktor is used for the server-side API.

The backend is responsible for:

handling flight search requests
creating and managing bookings
validating passenger and booking data
connecting to the database
applying business rules
exposing API endpoints to the React front end

Ktor is a good fit because it is lightweight, flexible, and built with Kotlin. This makes the backend easier to structure clearly without unnecessary framework complexity.

Using Ktor also allows us to define REST API routes such as:

GET /flights
POST /bookings
GET /bookings/{id}
DELETE /bookings/{id}

This keeps the front end and back end separate, making the system easier to test, maintain, and extend.

## Supabase– Database 
Supabase is used as the cloud-hosted database.

It provides a PostgreSQL database without needing to manage a database server manually. This is useful for storing:

flights
airports
passengers
bookings
payments
seat reservations
user accounts

Supabase is a strong choice because PostgreSQL is reliable and well suited to structured relational data. A flight booking system has many relationships, such as:

One flight → many bookings
One booking → many passengers
One passenger → many tickets
One aircraft → many seats

A relational database is suitable because it helps keep this data consistent and organised.
## Why this stack works well together
This stack follows a clean three-layer architecture:

React Front End
↓
Ktor REST API
↓
Supabase PostgreSQL Database
<html>
<body>
<!--StartFragment--><html><head></head><body>
Layer | Technology | Description / Responsibility
-- | -- | --
Front End | React | Responsible for rendering the user interface, handling user interactions, and sending requests to the backend API.
Back End | Ktor | Handles application logic, validates input, processes requests, and exposes RESTful API endpoints.
Database | Supabase | Provides a managed PostgreSQL database for storing and managing flights, bookings, users, and related data.

</body></html><!--EndFragment-->
</body>
</html>

This project is about building a full flight booking web application for a new airline, aimed at making things easy for both customers and staff. The system is split into three main parts: a booking system where users can search for flights, enter their details, and make reservations; a management system that helps staff keep track of bookings, flight availability, and generate useful reports; and a user interaction system that lets customers manage their bookings, request changes or cancellations, and stay updated through notifications. On top of the core features, there’s also room to add extra functionality like seat selection, a mobile app, or visual tools—to make the system more advanced and achieve higher marks.