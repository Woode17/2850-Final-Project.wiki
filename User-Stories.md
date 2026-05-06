# User Stories

## Epic 1: Flight Search and Booking

### Must Have

**Persona:** Emma Blake, Robert Lopez, Brian Davies  
**Story:** As a traveller, I want to search for flights by departure airport, destination, date, and number of passengers so that I can find suitable flights quickly.

**Acceptance criteria**
- User can choose departure and destination airports
- User can choose travel dates
- User can set passenger count
- Matching flights are returned clearly
- Invalid or incomplete input is rejected clearly

**Justification**
This was a direct requirement from the project specification and had to be implemented first because all other booking features depend on it.

### Must Have

**Persona:** Emma Blake, Robert Lopez  
**Story:** As a traveller, I want to select a flight, enter passenger details, and pay for the booking so that I can complete a reservation.

**Acceptance criteria**
- User can select a flight from search results
- User can enter passenger information
- Booking total is shown clearly
- User can complete payment flow
- Booking is created and confirmed

**Justification**
This was the centre of the whole system. Without it, the project would not meet the minimum booking requirement.

### Should Have

**Persona:** Robert Lopez  
**Story:** As a family traveller, I want to enter and manage details for multiple passengers in one booking so that booking for several people is simple and stress free.

**Acceptance criteria**
- More than one passenger can be added
- Each passenger can have separate details
- Booking total updates correctly
- Confirmation reflects the full group booking

**Justification**
This made the basic booking flow more realistic and supported family-oriented use cases.

### Should Have

**Persona:** Emma Blake  
**Story:** As a frequent traveller, I want to complete a booking in a small number of clear steps so that I can secure a flight quickly.

**Acceptance criteria**
- Booking flow is broken into clear stages
- User can move between stages easily
- The flow works on desktop and mobile

**Justification**
This story shaped the structure of the booking experience and reduced friction for frequent users.

### Could Have

**Persona:** Emma Blake  
**Story:** As a frequent traveller, I want to choose seats and extras during booking so that I can personalise my trip before I pay.

**Acceptance criteria**
- User can select optional seats
- User can add extras
- Total price updates accordingly

**Justification**
This was not essential for the minimum system but added realism and user value.

### Could Have

**Persona:** Brian Davies  
**Story:** As a traveller on a budget, I want to compare flight prices across different dates so that I can choose the cheapest time to travel.

**Acceptance criteria**
- Nearby dates are visible
- Price differences are shown clearly
- Cheapest visible options are easy to identify

**Justification**
This supported the extension/improvement side of the project and responded directly to a budget-driven persona.

## Epic 2: Booking Review and Management

### Must Have

**Persona:** Emma Blake, Robert Lopez  
**Story:** As a passenger, I want to view my booking details at any time so that I feel confident that my trip is confirmed.

**Acceptance criteria**
- User can access booking details after confirmation
- Booking data includes reference, route, date, and status
- Booking can be retrieved through account or lookup flow

**Justification**
This directly supported the requirement to review bookings and reservation details.

### Must Have

**Persona:** Passenger without account  
**Story:** As a passenger, I want to look up my booking using booking reference and surname so that I can access my reservation quickly.

**Acceptance criteria**
- Booking lookup accepts reference and surname
- Matching booking is returned
- Invalid combinations return a clear error

**Justification**
This supported quick access without depending only on logged-in accounts.

### Should Have

**Persona:** Robert Lopez  
**Story:** As a passenger, I want to manage my reservations online, including cancellation and change requests, so that I do not need to contact customer service.

**Acceptance criteria**
- Booking can be cancelled
- Change requests can be submitted
- Booking status updates are visible
- Invalid actions are rejected

**Justification**
This supported the user interaction system part of the specification.

### Should Have

**Persona:** Passenger  
**Story:** As a passenger, I want to check in online and receive my boarding pass so that I can prepare for travel before arriving at the airport.

**Acceptance criteria**
- User can check in a valid booking
- A boarding pass response is generated
- Invalid booking states are rejected

**Justification**
This was not strictly required by the minimum brief, but it strengthened the realism of the booking lifecycle.

## Epic 3: Account and Loyalty

### Should Have

**Persona:** Emma Blake  
**Story:** As a frequent traveller, I want my bookings to be linked to my account so that my travel history and rewards are stored in one place.

**Acceptance criteria**
- Logged-in users can see bookings in their account
- Booking history remains visible after booking creation

**Justification**
This reduced friction for repeat users and improved continuity.

### Could Have

**Persona:** Emma Blake  
**Story:** As a frequent traveller, I want to view my loyalty points, tier, and reward status so that I can track my progress toward benefits.

**Acceptance criteria**
- User can see points balance
- Tier is visible
- Reward options are visible

**Justification**
This was a meaningful extension beyond the minimum system.

### Could Have

**Persona:** Emma Blake  
**Story:** As a frequent traveller, I want to redeem loyalty rewards and benefits so that repeat travel gives me extra value.

**Acceptance criteria**
- Eligible rewards can be redeemed
- Invalid redemptions are rejected
- Updated loyalty state is visible

**Justification**
This extended the loyalty feature into a fuller user-facing system.

## Epic 4: Management System

### Must Have

**Persona:** Airline Administrator  
**Story:** As an airline administrator, I want to view booking activity, statuses, and customer requests so that I can manage operational work efficiently.

**Acceptance criteria**
- Admin can view bookings
- Admin can view complaints or requests
- Admin access requires proper authorization

**Justification**
This came directly from the management system requirement.

### Must Have

**Persona:** Airline Administrator  
**Story:** As an airline administrator, I want to generate reports on bookings, cancellations, popular routes, and peak booking times so that I can identify trends and improve service.

**Acceptance criteria**
- Report data is accessible to admin users
- Popular routes can be identified
- Booking volume and cancellation behaviour can be reviewed

**Justification**
This directly matches the reporting requirement in the project specification.

### Should Have

**Persona:** Airline Administrator  
**Story:** As an airline administrator, I want to approve or reject booking modification requests so that customer changes can be processed properly.

**Acceptance criteria**
- Pending modification requests can be reviewed
- Requests can be approved or rejected
- Updated state is reflected in the system

**Justification**
This connected customer interaction features to the management workflow.

## Epic 5: User Interaction System

### Must Have

**Persona:** Robert Lopez, general passenger  
**Story:** As a passenger, I want to request modifications to bookings, such as changing flight dates or passenger information, so that I can adjust my travel after booking.

**Acceptance criteria**
- Modification requests can be submitted
- Requests are visible to admin users
- Status is updated when processed

**Justification**
This was explicitly required in the specification.

### Must Have

**Persona:** Passenger  
**Story:** As a passenger, I want to cancel flights and get confirmation of the cancellation so that I know the request has been processed.

**Acceptance criteria**
- User can cancel a valid booking
- Confirmation is shown
- Booking status reflects cancellation

**Justification**
This was directly required in the specification.

### Must Have

**Persona:** Passenger  
**Story:** As a passenger, I want to submit a complaint form to report issues concerning bookings so that I can communicate problems to the airline.

**Acceptance criteria**
- Complaint form can be submitted
- Complaint is stored
- Admin can later review the complaint

**Justification**
This was also directly required in the specification.

### Could Have

**Persona:** Passenger  
**Story:** As a passenger, I want to be notified when booking or flight details change so that I do not need to keep checking manually.

**Acceptance criteria**
- System indicates request processing or change status
- User receives visible feedback when actions are completed

**Justification**
The specification mentions notifications. In this project, that was partially represented through visible confirmations and status changes rather than a full push-notification platform.

## How Priorities Developed Over Time

### Initial phase: core booking flow
The first priority was to satisfy the minimum booking system:
- search for flights
- select flights
- enter passenger details
- complete booking
- review reservations

These stories came first because they were the foundation of the whole project.

### Second phase: management and interaction
Once the booking journey worked, the next priority was the broader system required by the specification:
- booking lookup
- cancellation
- modification requests
- complaint submission
- admin visibility and reporting

This phase made the application feel like a full system rather than only a checkout flow.

### Later phase: enhancements and polish
After the core flows were working, the team added higher-value enhancements:
- loyalty and rewards
- route visualisation
- seat and extras selection
- stronger security testing evidence
- improved linting and consistency

These stories were prioritised later because they added quality and realism, but they depended on the core flows already being in place.

## Testing Strategy Based on Personas and Stories

### Emma Blake stories
Testing focused on:
- quick booking flow
- account restore and profile access
- booking visibility after confirmation
- loyalty features

### Robert Lopez stories
Testing focused on:
- multi-passenger booking flows
- total-price behaviour
- cancellation and modification scenarios
- booking management access

### Brian Davies stories
Testing focused on:
- date-based price comparison
- search usability
- mobile-friendly browsing patterns

### Admin stories
Testing focused on:
- admin-only route protection
- report access
- complaint access
- modification request processing
- invalid token rejection
