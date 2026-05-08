# Evaluation Tasks - Findings & Changes
 
## Overview
This document contains the evaluation findings from two participants testing the flight booking system, along with improvements made based on their feedback.
 
---
 
## Evaluation Task Results
 
### Participant 1 - Standard User
 
| Task | Time | Success | Errors | Confidence | Observations |
|------|------|---------|--------|------------|--------------|
| 1. Search for a Flight Using the Date Price Bar | 19.71s | ✓ | 0 | 5/5 | Intuitive UI, cheapest flight shown |
| 2. Filter and Sort Flight Results | 12.56s | ✓ | 0 | 5/5 | Results shown straight away, no waiting or reloading |
| 3. Select a Fare and Begin Booking | 6.32s | ✓ | 0 | 5/5 | Simple, easy to navigate, pages load instantly |
| 4. Book a Flight for Multiple Passengers | 2m 21s | ✓ | 0 | 5/5 | Instructions clear, easy to enter details |
| 5. Complete a Full Booking as a Guest | 3m 30s | ✓ | 0 | 5/5 | Smooth booking flow, easy to follow and clear instructions |
| 6. Look Up and View a Booking Without an Account | 9.89s | ✓ | 0 | 5/5 | Simple and easy, all info displayed nicely |
| 7. Check In for a Flight and Get Gate Information | 17.19s | ✓ | 0 | 5/5 | Easy and fast, clearly displayed boarding pass and gate info |
| 8. Create an Account and Verify Details Are Saved | 44.74s | ✓ | 0 | 3/5 | Account creation easy, but accounts tab doesn't show all user info and doesn't let you change it |
| 9. View Loyalty Points and Redeem a Reward | 19.47s | ✓ | 0 | 4/5 | Points clearly shown and redeeming easy, but confirmation message hard to find |
| 10. Cancel a Booking Online | 40.89s | ✗ | 0 | 1/5 | **ISSUE:** Manage booking prompts for reference/name again, and cancellation button didn't work |
| 11. Submit a Complaint | 51.45s | ✓ | 0 | 3/5 | Complaints button is small and at bottom of page, hard to find |
| 12. Select a Preferred Seat During Booking | 12.24s | ✓ | 0 | 4/5 | Seat map easy to use, but some non-taken seats didn't allow selection |
| 13. View Admin Reports as an Administrator | 1m 32s | ✓ | 0 | 3/5 | Report tab informational with good contrast, but took over a minute to load and generate report |
| 14. Approve or Reject Booking Modification Requests | 1m 13s | ✗ | 0 | 2/5 | **ISSUE:** Page takes time to load, reject/approve buttons don't work immediately and don't update list |
 
### Participant 2 - Keyboard Only User
 
| Task | Time | Success | Errors | Confidence | Observations |
|------|------|---------|--------|------------|--------------|
| 1. Search for a Flight Using the Date Price Bar | 25.51s | ✗ | 0 | 1/5 | **ISSUE:** Cannot select airport with Enter key, Tab skips date selection |
| 2. Filter and Sort Flight Results | 26.72s | ✓ | 0 | 5/5 | Elements follow logical order, keyboard-accessible |
| 3. Select a Fare and Begin Booking | 13.41s | ✓ | 0 | 4/5 | Pop-up created, but must tab through main page content first, focus unclear |
| 4. Book a Flight for Multiple Passengers | 3m 11s | ✗ | 1 | 3/5 | **ISSUE:** Cannot select flights due to Tab skipping departure date |
| 5. Complete a Full Booking as a Guest | 4m 53s | ✗ | 2 | 3/5 | **ISSUE:** Cannot select flights; Tab skips past buttons making navigation frustrating |
| 6. Look Up and View a Booking Without an Account | 9.09s | ✓ | 0 | 5/5 | Simple navigation, all info clearly displayed |
| 7. Check In for a Flight and Get Gate Information | 34.32s | ✓ | 1 | 5/5 | Clear error message for invalid check-in, all info displayed with print option |
| 8. Create an Account and Verify Details Are Saved | 1m 4s | ✓ | 1 | 4/5 | Simple, logical ordering, clear password mismatch error; no edit option |
| 9. View Loyalty Points and Redeem a Reward | 23.02s | ✓ | 0 | 5/5 | Easy navigation, points clearly shown, redeemed rewards displayed |
| 10. Cancel a Booking Online | 36.97s | ✗ | 1 | 3/5 | **ISSUE:** Manage booking re-prompts for details; clear error when trying to cancel checked-in flight |
| 11. Submit a Complaint | 49.82s | ✓ | 0 | 5/5 | Logical order, complaint page easier to navigate with keyboard |
| 12. Select a Preferred Seat During Booking | 34.54s | ✓ | 1 | 4/5 | Logical order, visible focus, but many seats require extensive Tab cycling |
| 13. View Admin Reports as an Administrator | 1m 31s | ✓ | 0 | 4/5 | Takes long to load, not all elements accessible via Tab (need scrollbar) |
| 14. Approve or Reject Booking Modification Requests | 1m 28s | ✓ | 1 | 4/5 | Better navigation, logical order, but reject/approve doesn't show immediate feedback |
 
---
 
## Critical Findings Summary
 
| Finding | Source | WCAG | Impact | Inclusion | Effort | Priority |
|---------|--------|------|--------|-----------|--------|----------|
| Clicking manage booking re-prompts for booking reference and last name | P1 T10 | N/A | 3 | 1 | 3 | 1 |
| Complaints button is small and hard to find | P1 T11 | V3 (1.4.11) | 3 | 4 | 1 | 6 |
| Admin page takes a long time to load | P2 T13 | N/A | 3 | 1 | 2 | 2 |
| Reject/accept button doesn't work immediately | P1 T14 | D1 (4.1.3) | 3 | 3 | 2 | 4 |
| Accepted changes don't appear in booking info | P1 T14 | D1, F2 | 4 | 4 | 2 | 6 |
| **Keyboard users cannot select airport or departure date** | P2 T1 | **K1, K4** | **4** | **5** | **2** | **7** |
| Cancellation button doesn't work | P1 T10 | F3, D1 | 5 | 3 | 3 | 5 |
 
---
 
## Improvements Implemented
 
### 1. Manage Booking Page UX
**Finding:** Clicking manage booking from the booking page just prompts to re-enter booking reference and last name, which is redundant.
 
**Solution:** Revised the bookings page so that clicking "manage booking" automatically uses the already-available booking reference and last name to fetch booking info without requiring manual re-entry.
 
---
 
### 2. Complaints Button Visibility
**Finding:** Complaints button is small and positioned at the bottom of the footer, making it hard to find.
 
**Solution:** Redesigned the footer to:
- Include additional information and links
- Make the complaints button more prominent and visible
- Improve overall footer layout for better discoverability
---
 
### 3. Admin Page Loading Performance
**Finding:** Admin page takes over a minute to load because it searches and refreshes each item individually.
 
**Solution:** Optimized the loading mechanism:
- Changed backend to collect all booking and user IDs first
- Build the search results at once instead of refreshing individually
- Significantly reduced initial load time
---
 
### 4. Reject/Accept Button Feedback
**Finding:** When clicking reject/accept buttons for booking modification requests, there's no immediate feedback or visual update to the list.
 
**Solution:** 
- Updated backend and frontend logic to process requests immediately
- Added confirmation of request outcome on the UI
- List updates in real-time after action
---
 
### 5. Booking Data Updates After Admin Changes
**Finding:** When an admin accepts a booking change, the change doesn't appear in the booking information elsewhere in the system.
 
**Solution:**
- Added functionality to clear the modification request upon acceptance
- Updated booking data in the system when changes are accepted
- Ensures all views of the booking reflect the latest changes
---
 
### 6. Keyboard Accessibility - Airport and Date Selection
**Finding:** Keyboard-only users cannot select airports or departure/return dates using keyboard navigation. Tab key skips over these elements.
 
**Solution:**
- Fixed selection container for airport picker - now keyboard accessible
- Fixed departure/return date selector - now keyboard accessible
- Made dropdown buttons properly tabbable
- Ensured logical tab order includes all interactive elements
---
 
### 7. Cancellation Functionality
**Finding:** The cancellation button on the manage booking page doesn't work.
 
**Solution:**
- Fixed the cancellation button functionality
- Enhanced the manage booking page with additional features:
  - Requires users to provide a cancellation reason
  - Reason is visible to admin for review
  - Added ability to request seat changes using plane map
  - Added ability to request changes to extras
  - Added ability to make other booking requests
