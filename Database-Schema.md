# Database Diagram

## Diagram
Database schema diagram  
https://dbdiagram.io/d/699ef0cbbd82f5fce2ccf797

<img width="1832" height="1704" alt="Untitled" src="https://github.com/user-attachments/assets/7d7f34ca-5587-4299-8dca-7f6a14d0773b" />

## Overview
The LeedsAir database was designed to support the three main parts of the system described in the specification:
- customer flight search and booking
- airline management and reporting
- user interaction features such as complaints, modification requests, and notifications

The schema is relational and normalised so that core entities such as users, bookings, flights, passengers, and payments are stored separately and linked through foreign keys. This keeps the data model easier to maintain and reduces duplication.

The backend uses:
- PostgreSQL as the database
- Exposed as the Kotlin ORM/table mapping layer
- Flyway for schema migrations and version control

## Core Design Approach
A key design decision was to separate:
- reusable flight schedule definitions
- actual dated flight instances
- booking records
- passenger records
- operational/support records such as complaints and modification requests

This makes the schema more realistic than storing everything in one booking table. It also supports reporting, route analysis, loyalty tracking, and booking history more cleanly.

## Main Entity Groups

### 1. User and account data
The `users` table stores customer account information including:
- name
- email
- password hash
- role
- account creation date

This supports:
- login and registration
- role separation between customer and admin behaviour
- linking bookings, complaints, notifications, and loyalty accounts to a specific user

### 2. Airport and flight data
The database separates airport, aircraft, schedule, and operational flight data.

#### `airports`
Stores:
- airport code
- airport name
- city
- country

#### `aircraft`
Stores:
- aircraft model
- total seat count

#### `flight_schedules`
Stores reusable route templates such as:
- flight number
- airline
- departure airport
- arrival airport
- departure and arrival times
- operating days
- duration
- number of stops

This represents the recurring planned service rather than one specific dated departure.

#### `scheduled_flights`
Stores actual dated flight instances based on a schedule, including:
- exact departure and arrival timestamps
- assigned aircraft
- base price
- available seats
- status

This separation is important because it allows the system to search and book real dated flights while still keeping route schedules reusable.

## 3. Booking and passenger data

### `bookings`
Stores the high-level reservation record:
- linked user
- booking reference
- total price
- booking status
- creation date

### `passengers`
Stores passenger details linked to a booking.

This allows one booking to contain multiple passengers, which was important for family and group booking flows.

### `booking_flights`
Links a booking to one or more scheduled flights.

This supports:
- outbound and return journeys
- future multi-leg or more advanced itinerary handling
- cleaner many-to-many modelling between bookings and flight instances

### `seat_assignments`
Links:
- passenger
- scheduled flight
- seat

This allows seat allocation to be handled at passenger level rather than only booking level.

## 4. Payment data

### `payments`
Stores booking payment records, including:
- booking id
- amount
- payment method
- payment status
- transaction reference
- provider metadata
- masked card-related fields such as brand and last 4 digits
- payment date
- dummy/simulated payment flag

This supports the project’s simulated payment flow while still modelling payment information in a structured way.

A later migration extended this table with more realistic payment metadata such as:
- provider
- provider payment method id
- cardholder name
- card brand
- card last 4
- expiry month and year
- billing postal code
- dummy payment indicator

## 5. User interaction and support data

### `modification_requests`
Stores customer booking change requests including:
- booking id
- request type
- description
- status
- creation timestamp
- admin user who processed it

This supports the specification requirement for customers to request modifications and for staff to review them.

### `complaints`
Stores:
- user
- optional booking
- subject
- message
- complaint status
- creation date

This supports the complaint workflow in the user interaction system.

### `notifications`
Stores:
- user
- notification message
- read/unread state
- timestamp

This supports notification-style feedback to the customer.

## 6. Loyalty and rewards data

### `loyalty_accounts`
Stores one loyalty account per user with:
- points balance
- tier

### `loyalty_transactions`
Stores points earned and redeemed over time, optionally linked to bookings.

### `loyalty_rewards`
Stores the available rewards catalogue, including:
- reward code
- name
- description
- points cost
- benefit type
- tier requirement
- active status

### `loyalty_redemptions`
Stores actual reward redemptions made by users, including:
- account
- reward
- points spent
- redemption code
- status
- redeemed date
- expiry date

This structure was chosen so that loyalty is not just a single points column. It supports both current balance and reward history.

## Key Relationships
Some of the most important relationships in the schema are:
- one user can have many bookings
- one booking can have many passengers
- one booking can be linked to many scheduled flights
- one passenger can have seat assignments for different scheduled flights
- one user can have many complaints and notifications
- one user has one loyalty account
- one loyalty account can have many transactions and redemptions

This makes the schema suitable for both customer-facing actions and admin reporting.

## Migration Strategy
The schema is managed using Flyway migrations.

Main migrations include:
- `V1__init_schema.sql`
  Initial core schema including users, airports, aircraft, flights, bookings, passengers, payments, complaints, notifications, and loyalty accounts
- `V2__flight_schedules_and_scheduled_flights.sql`
  Added the split between reusable schedules and dated scheduled flights
- `V3__bookings_reference_scheduled_flights.sql`
  Updated booking-flight and seat-assignment relationships to reference `scheduled_flights` instead of the older `flights` structure
- `V4__payment_metadata.sql`
  Added richer payment metadata fields
- `V5__loyalty_rewards_and_redemptions.sql`
  Added loyalty reward catalogue and redemption tracking

This migration-based approach makes database changes traceable and safer to evolve over time.

## Why the Structure Works Well
This schema supports the project well because it:
- separates core entities cleanly
- avoids storing repeated data in a single large table
- supports multi-passenger bookings
- supports both customer and admin workflows
- makes reporting and analytics easier
- allows the loyalty and rewards system to be modelled properly
- reflects a more realistic airline data structure than a simple demo-only schema

## Limitations and Future Improvements
Although the schema is strong for the coursework scope, there are still possible improvements:
- add more explicit audit logging for admin actions
- add stronger indexing for high-volume reporting queries
- model outbound and return itinerary groupings more explicitly
- add fuller payment-provider integration fields if live payments were introduced
- extend notifications for delivery method and processing state
- support more advanced seat inventory constraints per flight

## Summary
The database was designed to support not only booking creation, but the full passenger journey and the airline’s management workflows. The use of separate schedule, flight instance, booking, passenger, support, payment, and loyalty tables makes the system more maintainable, more scalable, and better suited to both operational features and future extension.
