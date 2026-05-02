## Product Owner Meeting Notes

These notes summarise key decisions and ideas discussed with the Product Owner. They outline potential features, system requirements, and areas to prioritise during development.

---

##  Security & Accounts

* Add all updates and documentation to GitHub
* Implement a **secure database setup**, including **Two-Factor Authentication (2FA)**
* Follow up with **Amy** for clarification on specific requirements
* Allow users to **browse as a guest** (no sign-in required) to view flight prices

---

##  Booking & Ticket Rules

* Introduce a **24-hour grace period**:

  * Free cancellation or changes within 24 hours
  * If the change involves a **different date**, a fee should be applied
* Enforce stricter rules on passenger details:

  * **Full name changes should not be allowed**, or should require strict validation

---

##  Flight Options & Variations

* Support **different baggage types** (e.g. cabin bag, checked bag, extra luggage)
* Handle **multiple flight types and combinations**, such as:

  * One-way vs return
  * Direct vs connecting flights
  * Different fare classes

---

##  Cancellation Policies

The system should support multiple cancellation types:

* **No free cancellation** – user loses part or all of the ticket cost
* **Cancellation with fees** – partial refund after a fee is applied
* **Free cancellation** – full refund under specific conditions (e.g. within 24 hours)

These rules should be clearly defined and enforced in the booking logic.

---

## Additional Features

* Integrate a **chatbot** using an external API (credit-based usage)
* Provide a **generated booking summary page** for users

---

##  Development Focus

* Prioritise building a **robust and reliable system** over adding excessive features
* Ensure all functionality is consistent, validated, and reflects real-world behaviour

---

If you want, I can turn this into a **proper “Requirements Specification” page** (which is even better for marks).
