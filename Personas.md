# Personas

## Persona 1: Emma Blake, Frequent Business Traveller

### Role and context
Emma is 32 and works as a consultant for a global company. She flies 1-2 times per month and often books travel between meetings using her laptop or phone.

### Goals
- Book a flight in under 5 minutes
- Avoid re-entering personal details
- Receive confirmation immediately
- View the booking in her account straight away
- Track loyalty points and rewards

### Frustrations
- Too many booking steps
- Slow search results
- Re-entering passenger details repeatedly
- Unclear cancellation and change options

### Behaviours
- Books at short notice
- Often uses mobile
- Prefers speed over extensive comparison
- Is likely to reuse the same details across bookings

### Design implications
Emma directly influenced:
- a short step-by-step booking flow
- account-linked booking history
- quick login and profile reuse
- visible booking confirmation
- loyalty dashboard and rewards features
- mobile-friendly layouts

### Related user stories
- Complete a booking in a small number of clear steps
- Save passenger details to my profile
- View loyalty points, tier, and rewards
- View bookings at any time

### Related testing focus
- booking flow completion
- login and account restore
- booking visibility after confirmation
- loyalty points visibility
- mobile usability testing

## Persona 2: Robert Lopez, Family Budget Traveller

### Role and context
Robert is 45 and is a single father booking a holiday for himself and his two children during school holidays. He usually books in the evening on his laptop and needs to manage a family booking carefully while staying within budget.

### Goals
- Book affordable flights for 3 passengers
- Keep the total price visible and understandable
- Compare flights by cost and practicality
- Enter and manage multiple passenger details easily
- Be able to change or cancel later if needed

### Frustrations
- Hidden total price until the final stage
- Overcomplicated booking processes
- Difficulty entering multiple passenger details
- Difficulty comparing options across times and prices
- Uncertainty around later changes

### Behaviours
- Books more slowly and carefully than Emma
- Compares options before committing
- Prioritises value over convenience
- Needs confidence that the final cost is clear

### Design implications
Robert directly influenced:
- multiple-passenger booking support
- visible totals throughout the booking flow
- filtering and sorting of flights
- booking management and review pages
- cancellation and modification request features

### Related user stories
- Filter and sort flights by price, departure time, and duration
- Enter and manage details for multiple passengers in one booking
- Manage reservations online, including cancellation and change requests
- View booking details at any time

### Related testing focus
- multiple-passenger booking flows
- total-price calculation and visibility
- booking lookup and review
- cancellation behaviour
- modification request behaviour

## Persona 3: Brian Davies, Student Bargain Traveller

### Role and context
Brian is 21 and is a student looking for cheap tickets for weekend travel. He mainly uses his phone and is highly price-sensitive. He is flexible on destination but not on budget.

### Goals
- Find the cheapest available flights quickly
- Compare prices across different dates
- See clearly when lower fares are available
- Use the site easily on mobile

### Frustrations
- Hard to compare prices across dates
- Very limited budget
- Difficulty spotting the cheapest option quickly
- Poor mobile usability makes browsing frustrating

### Behaviours
- Browses on mobile more than desktop
- Compares prices before deciding
- Is willing to adjust destination if the fare is low enough
- Focuses on price before comfort

### Design implications
Brian directly influenced:
- date-based fare comparison
- clear pricing presentation
- mobile-friendly search and results pages
- highlighting of cheaper or better-value flight options

### Related user stories
- Compare flight prices across different dates
- Book flights easily on my phone
- See the cheapest available options clearly

### Related testing focus
- price comparison behaviours
- search result clarity
- mobile-friendly browsing
- low-friction search experience

## Persona 4: Airline Administrator

### Role and context
This persona represents airline staff using the management system to monitor reservations, handle customer requests, and review booking trends. Their focus is operational visibility and secure access rather than customer-facing convenience.

### Goals
- View all bookings and reservation activity
- Review customer complaints and modification requests
- Track cancellations and booking status changes
- Generate reports on routes, booking times, and activity
- Access management functions securely and reliably

### Frustrations
- Poor visibility of reservation activity
- No central place to review customer requests
- Time wasted if reports are unclear
- Risk of sensitive functions being exposed without proper access control

### Behaviours
- Uses the system for oversight rather than booking
- Needs quick overview access
- Prioritises clarity and accuracy
- Relies on the system to support operational decisions

### Design implications
The admin persona directly influenced:
- separate admin login
- protected admin-only routes
- booking and complaint review screens
- modification decision workflows
- reports and metrics pages

### Related user stories
- View booking activity, statuses, and customer requests
- Approve or reject booking modification requests
- Generate reports on bookings, cancellations, and popular routes

### Related testing focus
- admin login success and failure
- admin-only route protection
- invalid token rejection
- report and complaint access
- modification request processing
