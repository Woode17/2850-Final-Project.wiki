# Team Delegation

## Front End
Ted Ward
Chen Li

## Back End
Enzo Wood
Hanning Lu

## Wiki
Enzo Wood 
Ted Ward


## Enzo Woods Work
- Built the core booking system so bookings are stored in the database and linked to real scheduled flights.
- Added booking lookup, manage-booking actions, check-in, cancellation reasons, and request history.
- Improved the admin dashboard with booking data, reports, metrics, modification approval/rejection, and CSV export support.
- Added customer authentication, stronger password hashing with bcrypt, and guest booking support.
- Implemented the loyalty system with points, tiers, rewards, redemptions, and clearer rewards-page progress.
- Added seeded demo users, admin accounts, and realistic booking data for testing and presentations.
- Fixed booking flow issues, including payload errors, payment handling, and navigation problems.
- Added a visual route map feature to `My Bookings` and `Review & Pay`, supported by airport coordinate data.
- Improved frontend and backend reliability through API fixes, CORS support, and clearer error handling.
- Added automated frontend and backend tests, and expanded the wiki with testing, API, known issues, and sprint documentation.
- Optimised admin booking performance by bulk-loading related booking data instead of repeatedly querying per booking.
- Fixed backend tests and added stronger route-level integration tests for auth, bookings, and admin validation.
- Improved homepage destination recommendations so only routes with real live flight data are shown.
- Removed broken static recommendations such as Dubai when no matching flight data exists.
- Added a more professional site footer with an About LeedsAir section and support/platform links.
- Improved the admin modifications tab by moving the change-tracking summary above the modification requests list.
- Added clearer extras descriptions directly inside extras cards/buttons in booking and manage-booking flows.
- Fixed frontend text/encoding issues such as broken pound signs and other malformed characters.
