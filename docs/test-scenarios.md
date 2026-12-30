# EventHub — Positive Test Scenarios

Generated: 2026-12-29
Scope: Full application — Auth, Browse & Filter Events, Book an Event, Manage Bookings, Admin Events, Admin Bookings, API
Type: **Positive** (valid inputs and expected successful behavior only — Happy Path + Business Rule verification)

> Numbering: TC-001–099 = Happy Path, TC-100–199 = Business Rules.
> Negative, Security, Edge-Case and UI-Error scenarios are intentionally out of scope for this document.

---

## Happy Path

### TC-001: Register a new account with valid credentials
**Category**: Happy Path
**Priority**: P0
**Preconditions**: User is on `/register`; the email is not already registered
**Steps**:
1. Enter a valid email (e.g. `newuser@example.com`)
2. Enter a strong password (≥ 8 chars, uppercase, number, special char — e.g. `Magiclife1!`)
3. Confirm the password matches
4. Click "Create Account"
**Expected Results**: Account is created; JWT token is stored in `localStorage` (`eventhub_token`); user is redirected to `/`; navbar shows the user email and a Logout button
**Business Rule**: Flow 1 — Registration; User email is unique
**Suggested Layer**: E2E

---

### TC-002: Registration password checklist gives live positive feedback
**Category**: Happy Path
**Priority**: P2
**Preconditions**: User is on `/register`
**Steps**:
1. Type a password meeting all four rules (e.g. `Magiclife1!`)
2. Observe the guidelines list under the password field
**Expected Results**: All four rules (8+ chars, uppercase, number, special char) show green/checked state as they are satisfied
**Business Rule**: Registration validation rules
**Suggested Layer**: E2E

---

### TC-003: Login with valid credentials
**Category**: Happy Path
**Priority**: P0
**Preconditions**: A registered account exists (e.g. `rahulshetty1@gmail.com` / `Magiclife1!`)
**Steps**:
1. Navigate to `/login`
2. Fill email and password
3. Click "Sign In"
**Expected Results**: User is redirected to `/`; navbar displays the logged-in email and Logout; auth token is stored
**Business Rule**: Flow 1 — Login issues JWT (7-day expiry)
**Suggested Layer**: E2E

---

### TC-004: Session persists across page reload
**Category**: Happy Path
**Priority**: P1
**Preconditions**: User is logged in
**Steps**:
1. Reload the browser
2. Observe navbar and page access
**Expected Results**: User remains logged in; `authApi.getMe()` restores the user; no redirect to `/login`
**Business Rule**: JWT session persistence via `localStorage`
**Suggested Layer**: E2E

---

### TC-005: Logout clears the session
**Category**: Happy Path
**Priority**: P1
**Preconditions**: User is logged in
**Steps**:
1. Click "Logout" in the navbar
2. Observe the resulting page and navbar
**Expected Results**: User is redirected to `/login`; navbar no longer shows the email/logout; `localStorage` token is removed
**Business Rule**: Flow 1 — session invalidation
**Suggested Layer**: E2E

---

### TC-006: API login returns a JWT token
**Category**: Happy Path
**Priority**: P0
**Preconditions**: Registered account exists
**Steps**:
1. Send `POST /api/auth/login` with `{ email, password }`
2. Inspect status code and body
**Expected Results**: `200 OK` with `{ token, user: { id, email } }`
**Business Rule**: Auth API — login
**Suggested Layer**: API

---

### TC-007: API registration creates a user and returns a JWT token
**Category**: Happy Path
**Priority**: P1
**Preconditions**: Email is not already registered
**Steps**:
1. Send `POST /api/auth/register` with `{ email, password }`
2. Inspect status code and body
**Expected Results**: `201 Created` with `{ token, user: { id, email } }`
**Business Rule**: Auth API — register
**Suggested Layer**: API

---

### TC-008: API `/api/auth/me` returns the authenticated user
**Category**: Happy Path
**Priority**: P1
**Preconditions**: Valid JWT obtained by login
**Steps**:
1. Send `GET /api/auth/me` with `Authorization: Bearer <token>`
**Expected Results**: `200 OK` with `{ user: { userId, email } }`
**Business Rule**: Auth API — me
**Suggested Layer**: API

---

### TC-010: Home page shows hero and featured events
**Category**: Happy Path
**Priority**: P1
**Preconditions**: User is logged in; events exist
**Steps**:
1. Navigate to `/`
2. Observe hero section and "Featured Events" grid
**Expected Results**: Hero heading and "Browse Events →" / "My Bookings" CTAs are visible; up to 6 event cards are rendered with title, date, venue, price and Book Now
**Business Rule**: Flow 2 — Home featured events (limit 6)
**Suggested Layer**: E2E

---

### TC-011: "Browse Events →" navigates to the events page
**Category**: Happy Path
**Priority**: P1
**Preconditions**: User is on `/`
**Steps**:
1. Click the "Browse Events →" link
**Expected Results**: User lands on `/events` and sees the "Upcoming Events" heading and event cards
**Business Rule**: UI navigation
**Suggested Layer**: E2E

---

### TC-012: "My Bookings" CTA navigates to bookings
**Category**: Happy Path
**Priority**: P1
**Preconditions**: User is on `/`
**Steps**:
1. Click the "My Bookings" button in the hero
**Expected Results**: User lands on `/bookings`
**Business Rule**: UI navigation
**Suggested Layer**: E2E

---

### TC-013: "View all →" link navigates to the events list
**Category**: Happy Path
**Priority**: P2
**Preconditions**: User is on `/`
**Steps**:
1. Click "View all →" beside Featured Events
**Expected Results**: User lands on `/events`
**Business Rule**: UI navigation
**Suggested Layer**: E2E

---

### TC-020: Events page lists events with full card details
**Category**: Happy Path
**Priority**: P0
**Preconditions**: User is logged in; events exist
**Steps**:
1. Navigate to `/events`
2. Observe the event cards
**Expected Results**: Each card displays category badge, title, date, venue + city, price, seat availability text and a "Book Now" link; static events also show the "Featured" badge
**Business Rule**: Flow 2 — Browse events; Event model fields
**Suggested Layer**: E2E

---

### TC-021: Search filters events by title, venue or description
**Category**: Happy Path
**Priority**: P1
**Preconditions**: User is on `/events`; events exist
**Steps**:
1. Type a keyword that matches an event (e.g. "Tech") in the search box
2. Observe the results after debounce
**Expected Results**: Only events matching the keyword in title, description or venue are shown; the `search` query param is reflected in the URL
**Business Rule**: Flow 2 — Search
**Suggested Layer**: E2E

---

### TC-022: Category filter narrows the events list
**Category**: Happy Path
**Priority**: P1
**Preconditions**: User is on `/events`
**Steps**:
1. Select a category (e.g. "Conference") from the category dropdown
**Expected Results**: Only events in that category are displayed; `category` appears in the URL
**Business Rule**: Flow 2 — Category filter
**Suggested Layer**: E2E

---

### TC-023: City filter narrows the events list
**Category**: Happy Path
**Priority**: P1
**Preconditions**: User is on `/events`
**Steps**:
1. Select a city (e.g. "Bangalore") from the city dropdown
**Expected Results**: Only events in that city are displayed; `city` appears in the URL
**Business Rule**: Flow 2 — City filter
**Suggested Layer**: E2E

---

### TC-024: Combined search, category and city filters work together
**Category**: Happy Path
**Priority**: P2
**Preconditions**: User is on `/events`
**Steps**:
1. Enter a search term
2. Select a category
3. Select a city
**Expected Results**: Results satisfy all three filters simultaneously; pagination resets to page 1
**Business Rule**: Flow 2 — Combined filters
**Suggested Layer**: E2E

---

### TC-025: Clear filters restores the full event list
**Category**: Happy Path
**Priority**: P2
**Preconditions**: At least one filter is applied (search/category/city)
**Steps**:
1. Click the "Clear filters" button
**Expected Results**: All filter controls reset; URL returns to `/events`; full event list is shown again
**Business Rule**: Flow 2 — Clear filters
**Suggested Layer**: E2E

---

### TC-026: Pagination navigates between event pages
**Category**: Happy Path
**Priority**: P2
**Preconditions**: More events exist than one page (12 per page)
**Steps**:
1. On `/events`, click page 2 in the pagination control
**Expected Results**: URL gains `?page=2`; a new set of event cards renders without a full page reload
**Business Rule**: Flow 2 — Pagination (12 events per page)
**Suggested Layer**: E2E

---

### TC-027: "Book Now" navigates to the event detail page
**Category**: Happy Path
**Priority**: P0
**Preconditions**: User is on `/events`; at least one event is not sold out
**Steps**:
1. Click "Book Now" on an available event card
**Expected Results**: User navigates to `/events/:id` and sees the event details and booking form
**Business Rule**: Flow 3 — Book an Event
**Suggested Layer**: E2E

---

### TC-028: Event title link navigates to the event detail page
**Category**: Happy Path
**Priority**: P2
**Preconditions**: User is on `/events`
**Steps**:
1. Click an event's title (heading in the card)
**Expected Results**: User navigates to `/events/:id`
**Business Rule**: Flow 2/3 — Event card link
**Suggested Layer**: E2E

---

### TC-029: "Add New Event" CTA navigates to Admin Events
**Category**: Happy Path
**Priority**: P2
**Preconditions**: User is on `/events`
**Steps**:
1. Click the "Add New Event" button
**Expected Results**: User lands on `/admin/events` with the New Event form visible
**Business Rule**: Flow 5 — Admin Manage Events
**Suggested Layer**: E2E

---

### TC-030: API `GET /api/events` returns paginated events
**Category**: Happy Path
**Priority**: P1
**Preconditions**: Valid JWT; events exist
**Steps**:
1. Send `GET /api/events?page=1&limit=12`
**Expected Results**: `200 OK` with `{ data: Event[], pagination }`; pagination contains page, limit and totalPages
**Business Rule**: Events API — list
**Suggested Layer**: API

---

### TC-031: API `GET /api/events/:id` returns a single event
**Category**: Happy Path
**Priority**: P1
**Preconditions**: Valid JWT; an event id exists
**Steps**:
1. Send `GET /api/events/:id`
**Expected Results**: `200 OK` with `{ data: Event }` including title, category, venue, city, eventDate, price, totalSeats and availableSeats
**Business Rule**: Events API — get by id
**Suggested Layer**: API

---

### TC-032: API events list supports search, category and city query params
**Category**: Happy Path
**Priority**: P2
**Preconditions**: Valid JWT; events exist
**Steps**:
1. Send `GET /api/events?search=Tech&category=Conference&city=Bangalore`
**Expected Results**: `200 OK`; returned `data` only contains events matching all supplied filters
**Business Rule**: Flow 2 — Search and filter
**Suggested Layer**: API

---

### TC-040: Event detail page displays all event information
**Category**: Happy Path
**Priority**: P0
**Preconditions**: User is logged in; event exists
**Steps**:
1. Navigate to `/events/:id`
**Expected Results**: Page shows category badge, title, date, time, venue, city, available seats (e.g. "500 / 500 seats") and price per ticket; booking form is visible on the right; breadcrumb shows Events / event title
**Business Rule**: Flow 3 — Event details; Event model fields
**Suggested Layer**: E2E

---

### TC-041: Static event shows "Featured" treatment and info banner
**Category**: Happy Path
**Priority**: P2
**Preconditions**: User opens a seeded (static) event detail page
**Steps**:
1. Navigate to `/events/:id` for a static event
**Expected Results**: A "Featured" badge and the banner "This is a featured event — always available for practice" are displayed
**Business Rule**: Static events are seeded and featured
**Suggested Layer**: E2E

---

### TC-042: Quantity stepper respects valid bounds
**Category**: Happy Path
**Priority**: P1
**Preconditions**: User is on a bookable event detail page
**Steps**:
1. Observe the default ticket count (1)
2. Click "+" several times up to the maximum
3. Click "−" several times down to 1
**Expected Results**: Count starts at 1, increments up to min(10, availableSeats) and does not exceed it; decrement stops at 1; "+" is disabled at max and "−" is disabled at 1
**Business Rule**: Booking quantity 1–10 (also capped by available seats)
**Suggested Layer**: E2E

---

### TC-043: Price summary updates live with quantity
**Category**: Happy Path
**Priority**: P1
**Preconditions**: User is on a bookable event detail page
**Steps**:
1. Note price × 1 shown in the summary
2. Increase the quantity to 3
**Expected Results**: Summary shows `price × 3 tickets` and "Total" equals `price × 3`
**Business Rule**: `totalPrice = event.price × quantity`
**Suggested Layer**: E2E

---

### TC-044: Book a single ticket successfully
**Category**: Happy Path
**Priority**: P0
**Preconditions**: User is logged in on a bookable event detail page
**Steps**:
1. Keep quantity at 1
2. Fill Full Name, Email and a 10-digit Phone
3. Click "Confirm Booking"
**Expected Results**: Confirmation card "Booking Confirmed! 🎉" appears showing the booking reference, customer name, tickets = 1 and total price; "View My Bookings" and "Browse More Events" buttons are available
**Business Rule**: Flow 3 — Book an Event
**Suggested Layer**: E2E

---

### TC-045: Book multiple tickets successfully
**Category**: Happy Path
**Priority**: P0
**Preconditions**: User is logged in on a bookable event detail page
**Steps**:
1. Increase quantity to a valid value > 1 (e.g. 2)
2. Fill valid customer name, email and phone
3. Click "Confirm Booking"
**Expected Results**: Confirmation card shows tickets = 2 and total price = price × 2 with a valid booking reference
**Business Rule**: Flow 3 — Book an Event; price calculation
**Suggested Layer**: E2E

---

### TC-046: "View My Bookings" link opens the bookings list after booking
**Category**: Happy Path
**Priority**: P1
**Preconditions**: Booking confirmation card is displayed
**Steps**:
1. Click "View My Bookings"
**Expected Results**: User navigates to `/bookings`; the newly created booking card (matching the booking reference) is visible
**Business Rule**: Flow 3 → Flow 4 navigation
**Suggested Layer**: E2E

---

### TC-047: "Browse More Events" returns to the events list
**Category**: Happy Path
**Priority**: P2
**Preconditions**: Booking confirmation card is displayed
**Steps**:
1. Click "Browse More Events"
**Expected Results**: User navigates to `/events`
**Business Rule**: Flow 3 navigation
**Suggested Layer**: E2E

---

### TC-048: API `POST /api/bookings` creates a booking
**Category**: Happy Path
**Priority**: P0
**Preconditions**: Valid JWT; event exists; valid payload
**Steps**:
1. Send `POST /api/bookings` with `{ eventId, customerName, customerEmail, customerPhone, quantity }`
**Expected Results**: `201 Created` with the created booking including `bookingRef` (`<EVENT_INITIAL>-XXXXXX`), `status: "confirmed"`, `totalPrice` and nested event
**Business Rule**: Bookings API — create
**Suggested Layer**: API

---

### TC-060: Bookings list displays all booking cards
**Category**: Happy Path
**Priority**: P0
**Preconditions**: User is logged in; at least one confirmed booking exists
**Steps**:
1. Navigate to `/bookings`
2. Observe the booking cards
**Expected Results**: Each card shows booking ref, `confirmed` badge, booking id (`#id`), event title, event date, ticket quantity, city (if present), booked date, total price, "View Details" link and "Cancel Booking" button
**Business Rule**: Flow 4 — Manage Bookings
**Suggested Layer**: E2E

---

### TC-061: Booking detail page shows all sections
**Category**: Happy Path
**Priority**: P0
**Preconditions**: User is logged in; at least one confirmed booking exists
**Steps**:
1. Navigate to `/bookings`
2. Click "View Details" on a booking card
**Expected Results**: Page at `/bookings/:id` shows breadcrumb with the booking ref; Event Details, Customer Details, Payment Summary (tickets, price per ticket, total paid), Refund section ("Check eligibility for refund?") and Booking Information (booked on, booking ID)
**Business Rule**: Flow 4 — Booking detail
**Suggested Layer**: E2E

---

### TC-062: Refund eligibility — single-ticket booking is eligible
**Category**: Happy Path
**Priority**: P0
**Preconditions**: User has a booking with quantity = 1; user is on its detail page
**Steps**:
1. Click "Check eligibility for refund?"
2. Wait for the result
**Expected Results**: Spinner shows "Checking your refund eligibility…" then result appears: "Eligible for refund. Single-ticket bookings qualify for a full refund."
**Business Rule**: Refund eligibility — quantity = 1 is eligible (client-side)
**Suggested Layer**: E2E

---

### TC-063: Refund eligibility — group booking is not eligible
**Category**: Happy Path
**Priority**: P1
**Preconditions**: User has a booking with quantity > 1; user is on its detail page
**Steps**:
1. Click "Check eligibility for refund?"
2. Wait for the result
**Expected Results**: Spinner shows, then result appears: "Not eligible for refund. Group bookings (N tickets) are non-refundable." where N is the booking quantity
**Business Rule**: Refund eligibility — quantity > 1 is non-refundable (client-side)
**Suggested Layer**: E2E

---

### TC-064: Refund check shows spinner before revealing the result
**Category**: Happy Path
**Priority**: P2
**Preconditions**: User is on a booking detail page with refund check not yet run
**Steps**:
1. Click "Check eligibility for refund?"
2. Observe the UI immediately and after ~4 seconds
**Expected Results**: The spinner element is visible during the check and the result replaces it after approximately 4 seconds
**Business Rule**: Refund eligibility displays a 4-second spinner
**Suggested Layer**: E2E

---

### TC-065: Cancel a booking from the bookings list card
**Category**: Happy Path
**Priority**: P0
**Preconditions**: User has at least one confirmed booking; user is on `/bookings`
**Steps**:
1. Click "Cancel Booking" on a booking card
2. In the confirm dialog ("Cancel this booking?"), click "Yes, cancel it"
**Expected Results**: Success toast "Booking cancelled successfully" appears; the booking card is removed from the list
**Business Rule**: Flow 4 — Cancel a single booking
**Suggested Layer**: E2E

---

### TC-066: Cancel a booking from the detail page
**Category**: Happy Path
**Priority**: P0
**Preconditions**: User has at least one confirmed booking; user is on its detail page
**Steps**:
1. Click "Cancel Booking"
2. Confirm via "Yes, cancel it"
**Expected Results**: Toast "Booking cancelled successfully" appears; user is redirected to `/bookings`; the cancelled booking no longer appears
**Business Rule**: Flow 4 — Cancel a single booking
**Suggested Layer**: E2E

---

### TC-067: Clear all bookings shows the empty state
**Category**: Happy Path
**Priority**: P0
**Preconditions**: User has at least one booking; user is on `/bookings`
**Steps**:
1. Click "Clear all bookings"
2. Accept the browser confirm dialog
**Expected Results**: All bookings are removed; empty state "No bookings yet" appears with a "Browse Events" button
**Business Rule**: Flow 4 — Clear All Bookings
**Suggested Layer**: E2E

---

### TC-068: "← Back to My Bookings" returns to the list
**Category**: Happy Path
**Priority**: P2
**Preconditions**: User is on a booking detail page
**Steps**:
1. Click "← Back to My Bookings"
**Expected Results**: User navigates to `/bookings`
**Business Rule**: UI navigation
**Suggested Layer**: E2E

---

### TC-069: API booking endpoints return the user's bookings
**Category**: Happy Path
**Priority**: P1
**Preconditions**: Valid JWT; user has a booking
**Steps**:
1. `GET /api/bookings` returns the paginated list
2. `GET /api/bookings/:id` returns the booking detail
3. `GET /api/bookings/ref/:ref` returns the booking by reference
**Expected Results**: Each request returns `200 OK` with the expected booking data including nested event; list includes pagination object
**Business Rule**: Bookings API — read endpoints
**Suggested Layer**: API

---

### TC-070: API cancel and clear-all booking endpoints succeed
**Category**: Happy Path
**Priority**: P1
**Preconditions**: Valid JWT; user has bookings
**Steps**:
1. `DELETE /api/bookings/:id` for a single booking
2. `DELETE /api/bookings` to clear all
**Expected Results**: Both return `200 OK`; single booking is removed; after clear-all the bookings list is empty
**Business Rule**: Bookings API — delete endpoints
**Suggested Layer**: API

---

### TC-080: Create a new event via the Admin Events form
**Category**: Happy Path
**Priority**: P0
**Preconditions**: User is logged in and on `/admin/events`
**Steps**:
1. Fill Title, Description, Category, City, Venue, a future Event Date & Time, Price and Total Seats
2. Click "+ Add Event"
**Expected Results**: Toast "Event created!" appears; the form resets; the event appears in the "All Events" table with correct values and availableSeats equal to totalSeats
**Business Rule**: Flow 5 — Admin Manage Events; Event model validation (future date, price ≥ 0, seats ≥ 1)
**Suggested Layer**: E2E

---

### TC-081: Newly created event appears on the public events page
**Category**: Happy Path
**Priority**: P1
**Preconditions**: User has created a dynamic event
**Steps**:
1. Navigate to `/events`
2. Locate the created event
**Expected Results**: The event card is visible with its title, category, city, date, price and seat count; it is not marked "Featured"
**Business Rule**: Flow 5 → Flow 2; dynamic events are per-user visible
**Suggested Layer**: E2E

---

### TC-082: Edit an existing user-created event
**Category**: Happy Path
**Priority**: P1
**Preconditions**: User has a dynamic event; user is on `/admin/events`
**Steps**:
1. Click "Edit" on the event row
2. Observe the form is pre-filled with the event data
3. Change the title (and/or price, seats, date)
4. Click "💾 Update Event"
**Expected Results**: Toast "Event updated!" appears; the table row reflects the updated values
**Business Rule**: Flow 5 — Admin Manage Events
**Suggested Layer**: E2E

---

### TC-083: Delete a user-created event
**Category**: Happy Path
**Priority**: P1
**Preconditions**: User has a dynamic event; user is on `/admin/events`
**Steps**:
1. Click "Delete" on the event row
2. Confirm in the "Delete this event?" dialog by clicking "Delete event"
**Expected Results**: Toast "Event deleted" appears; the row is removed from the table; the event no longer appears on `/events`
**Business Rule**: Flow 5 — Admin Manage Events; deleting an event cascades to its bookings
**Suggested Layer**: E2E

---

### TC-084: Static events are read-only in Admin Events
**Category**: Happy Path
**Priority**: P1
**Preconditions**: User is on `/admin/events`
**Steps**:
1. Observe the Actions column of static (Featured) event rows
**Expected Results**: Static event rows show "Read-only" text instead of Edit/Delete buttons
**Business Rule**: Static events cannot be edited or deleted
**Suggested Layer**: E2E

---

### TC-085: API event create, update and delete succeed for user events
**Category**: Happy Path
**Priority**: P1
**Preconditions**: Valid JWT; valid event payload with a future date
**Steps**:
1. `POST /api/events` with valid event fields
2. `PUT /api/events/:id` to update a field (e.g. title)
3. `DELETE /api/events/:id`
**Expected Results**: Create returns `201` with the event; update returns `200` with updated values; delete returns `200` with a success message
**Business Rule**: Events API — CRUD
**Suggested Layer**: API

---

### TC-090: Admin Bookings lists bookings and filters by status
**Category**: Happy Path
**Priority**: P1
**Preconditions**: User has at least one booking; user is on `/admin/bookings`
**Steps**:
1. Observe the bookings table (Ref, Customer, Event, Qty, Total, Status, Date, Actions)
2. Select "Confirmed" in the status filter
**Expected Results**: All matching bookings are displayed; filtered view shows only confirmed bookings; total count updates
**Business Rule**: Flow 5/4 — Booking management UI
**Suggested Layer**: E2E

---

### TC-091: Admin Booking "View" opens the booking detail modal
**Category**: Happy Path
**Priority**: P2
**Preconditions**: User is on `/admin/bookings`; a booking exists
**Steps**:
1. Click "View" on a booking row
**Expected Results**: Modal opens with title "Booking — <ref>" and shows reference, status, event, customer and payment/total details
**Business Rule**: Booking detail display
**Suggested Layer**: E2E

---

### TC-092: Admin cancel booking succeeds
**Category**: Happy Path
**Priority**: P1
**Preconditions**: User is on `/admin/bookings`; a confirmed booking exists
**Steps**:
1. Click "Cancel" on a booking row
2. Confirm "Yes, cancel it" in the dialog
**Expected Results**: Toast "Booking cancelled" appears; booking is removed/cancelled from the list
**Business Rule**: Flow 4 — Cancel booking
**Suggested Layer**: E2E

---

## Business Rules

### TC-100: Booking reference starts with the uppercase first letter of the event title
**Category**: Business Rule
**Priority**: P0
**Preconditions**: User books an event with a known title (e.g. "Tech Conference Bangalore")
**Steps**:
1. Complete a booking for the event
2. Read the booking reference from the confirmation card
**Expected Results**: The reference starts with `T-` (first character of the event title, uppercased)
**Business Rule**: Booking ref format `[FIRST_LETTER]-[6_RANDOM_ALPHANUMERIC]`
**Suggested Layer**: E2E

---

### TC-101: Booking reference matches the required format and is unique
**Category**: Business Rule
**Priority**: P1
**Preconditions**: User creates two bookings for the same event
**Steps**:
1. Create two bookings and capture both references
**Expected Results**: Each ref matches `/^[A-Z]-[A-Z0-9]{6}$/`; the two references are different
**Business Rule**: Booking ref pattern and uniqueness (collision retry)
**Suggested Layer**: E2E

---

### TC-102: Total price equals price per ticket × quantity
**Category**: Business Rule
**Priority**: P0
**Preconditions**: Event price is known (e.g. $1499); user is on its booking form
**Steps**:
1. Set quantity to 3
2. Confirm booking and observe the confirmation card/detail page
**Expected Results**: Total = price × 3; price per ticket shown on the detail page matches the event price
**Business Rule**: `totalPrice = event.price × quantity`
**Suggested Layer**: E2E

---

### TC-103: Available seat count decreases after a booking
**Category**: Business Rule
**Priority**: P0
**Preconditions**: User is on an event detail page showing available seats (e.g. 500)
**Steps**:
1. Note the available seats count
2. Book 2 tickets
3. Return to the event detail page
**Expected Results**: Available seats decreased by 2 and the card/detail view reflects the new number
**Business Rule**: Seat count reduces immediately on booking (per-user computed)
**Suggested Layer**: E2E

---

### TC-104: Cancelling a booking restores seat availability
**Category**: Business Rule
**Priority**: P1
**Preconditions**: User has booked N tickets for an event (e.g. 2)
**Steps**:
1. Cancel the booking
2. Return to the event detail page
**Expected Results**: Available seats increase back by N (to the pre-booking count)
**Business Rule**: Booking cancellation releases seats
**Suggested Layer**: E2E

---

### TC-105: The same user can book the same event multiple times
**Category**: Business Rule
**Priority**: P1
**Preconditions**: User has already booked an event once
**Steps**:
1. Open the same event detail page
2. Book again with valid customer details
**Expected Results**: A second booking is created successfully; available seats for the user reflect the combined booked quantity
**Business Rule**: Per-user seat availability allows repeat bookings by the same user
**Suggested Layer**: E2E

---

### TC-106: Tenth booking triggers FIFO replacement of the oldest booking
**Category**: Business Rule
**Priority**: P1
**Preconditions**: User has 9 bookings for 9 different events
**Steps**:
1. Create a 10th booking
2. Open `/bookings`
**Expected Results**: The oldest booking is automatically removed; the total number of bookings remains 9; the new booking is present
**Business Rule**: Max 9 bookings per user, FIFO pruning on overflow
**Suggested Layer**: E2E

---

### TC-107: FIFO pruning prefers the oldest booking from a different event
**Category**: Business Rule
**Priority**: P2
**Preconditions**: User has 9 bookings including an older booking for the same event as the new booking
**Steps**:
1. Create a new booking for an event the user already has booked
2. Inspect `/bookings`
**Expected Results**: The oldest booking from a different event is pruned (not the same-event one); total remains 9
**Business Rule**: FIFO pruning prefers a different event; same-event fallback burns a seat
**Suggested Layer**: E2E

---

### TC-108: Seventh user-created event triggers FIFO replacement of the oldest event
**Category**: Business Rule
**Priority**: P1
**Preconditions**: User has created 6 dynamic events
**Steps**:
1. Create a 7th event via `/admin/events`
2. Inspect the All Events table
**Expected Results**: The oldest user-created event is removed; the 6 most recent events remain including the new one
**Business Rule**: Max 6 user-created events per user, FIFO pruning
**Suggested Layer**: E2E

---

### TC-109: Static events do not count toward the 6-event limit
**Category**: Business Rule
**Priority**: P2
**Preconditions**: User has 6 user-created events; seeded static events exist
**Steps**:
1. Create a 7th user event
2. Check the event list
**Expected Results**: Only the oldest dynamic event is replaced; all static events remain visible and untouched
**Business Rule**: Static events are not counted toward the 6-event limit
**Suggested Layer**: E2E

---

### TC-110: Static events cannot be edited or deleted
**Category**: Business Rule
**Priority**: P1
**Preconditions**: User is on `/admin/events`
**Steps**:
1. Check actions available for static events in the table
**Expected Results**: No Edit or Delete action is offered for static events (shown as "Read-only")
**Business Rule**: Static events are immutable
**Suggested Layer**: E2E

---

### TC-111: Ticket quantity is capped at 10 or available seats (whichever is lower)
**Category**: Business Rule
**Priority**: P1
**Preconditions**: User is on an event detail page
**Steps**:
1. Attempt to increase quantity beyond the maximum
**Expected Results**: Quantity cannot exceed `min(10, availableSeats)`; the "+" button becomes disabled at the cap and "(max N)" displays the cap
**Business Rule**: Booking quantity 1–10; limited by available seats
**Suggested Layer**: E2E

---

### TC-112: Sandbox warning banner appears when many events are displayed
**Category**: Business Rule
**Priority**: P2
**Preconditions**: More than 5 events are listed on `/events`
**Steps**:
1. Navigate to `/events`
**Expected Results**: The amber sandbox banner is visible: "Your sandbox holds up to 9 bookings and you can create up to 6 custom events…"
**Business Rule**: Sandbox warning banner shown when event count is high
**Suggested Layer**: E2E

---

### TC-113: New booking status is "confirmed"
**Category**: Business Rule
**Priority**: P1
**Preconditions**: User completes a booking
**Steps**:
1. View the booking in `/bookings` and on the detail page
**Expected Results**: Status badge reads "confirmed" in both places
**Business Rule**: Booking status is always "confirmed" on creation
**Suggested Layer**: E2E

---

### TC-114: User-created event accepts valid minimum boundary values
**Category**: Business Rule
**Priority**: P2
**Preconditions**: User is on `/admin/events`
**Steps**:
1. Create an event with price 0 (free), seats 1, and the nearest valid future date
2. Submit
**Expected Results**: Event is created successfully; price shows as $0 and seats show 1/1
**Business Rule**: Event validation — price ≥ 0, totalSeats ≥ 1, eventDate in the future
**Suggested Layer**: E2E

---

### TC-115: Customer form accepts valid 10-digit phone and email formats
**Category**: Business Rule
**Priority**: P2
**Preconditions**: User is on an event booking form
**Steps**:
1. Fill a name with 2+ characters, a valid email, and a 10-digit phone number
2. Submit the booking
**Expected Results**: Booking succeeds with the entered customer details displayed on the confirmation card
**Business Rule**: Customer name ≥ 2 chars, valid email, min 10 digits phone
**Suggested Layer**: E2E
