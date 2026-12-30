# EventHub — Booking Test Strategy

Scope: **Booking feature area** — scenarios `TC-042–047`, `TC-048`, `TC-060–068`, `TC-069–070` (Happy Path) and `TC-100–107`, `TC-111`, `TC-113`, `TC-115` (Business Rules) from `docs/test-scenarios.md`. Events/Admin scenarios are out of scope here.

Input: `docs/test-scenarios.md` (Booking section). Decisions follow the decision rules: pure function with no I/O → Unit; backend business rule or API contract → API; single component rendering / UI state → Component; multi-page journey or full-stack flow → E2E. Every assignment where the scenario's "Suggested Layer" differs from the final layer is listed under Contested Assignments.

---

## Distribution Table

| Layer | Count | Scenarios | Focus | Time (est.) |
|---|---|---|---|---|
| Unit | 2 | TC-100, TC-101 | Booking ref generation (`randomRef`, `generateUniqueRef` contract pieces) | Low (fast, no I/O) |
| API | 12 | TC-048, TC-102, TC-103, TC-104, TC-105, TC-106, TC-107, TC-111, TC-113, TC-115, TC-069, TC-070 | Booking API contract: create/list/get-by-id/get-by-ref/cancel/clear-all; price, seat, FIFO, status, customer validation rules | Medium |
| Component | 5 | TC-042, TC-043, TC-062, TC-063, TC-064 | Booking form stepper/price summary; refund eligibility UI (incl. 4-second spinner) | Medium |
| E2E | 10 | TC-044, TC-045, TC-046, TC-047, TC-060, TC-061, TC-065, TC-066, TC-067, TC-068 | Full journeys: book via UI, view bookings list/detail, cancel from list & detail, clear all, post-booking navigation | High (each 10–30s) |

Total: **29 scenarios**. E2E is narrow at the top (10/29 ≈ 34%), API middle (12/29 ≈ 41%), Unit bottom (2/29 ≈ 7%), Component 5/29 ≈ 17%. Note: for this domain most logic is embedded (not extractable to Unit), so the "wide at the bottom" ideal is constrained; contested cases are justified below.

---

## Layer Assignments

### Unit (2)

| TC-ID | Scenario | Source |
|---|---|---|
| TC-100 | Booking ref starts with the uppercase first letter of the event title | `backend/src/services/bookingService.js:11-18` — `randomRef(eventTitle)` derives the prefix from `eventTitle?.[0]` (no I/O) |
| TC-101 | Booking ref matches `[A-Z]-[A-Z0-9]{6}` and is unique | `backend/src/services/bookingService.js:8-32` — `randomRef` format is pure; uniqueness requires `bookingRepository.findByRef` (I/O) and is therefore also covered at API (see TC-101 under API) |

### API (12)

| TC-ID | Scenario | Source |
|---|---|---|
| TC-048 | API `POST /api/bookings` creates a booking | `backend/src/routes/bookingRoutes.js:318` → `backend/src/controllers/bookingController.js:31` (`createBooking`) → `backend/src/services/bookingService.js:68-119` (seat check :85-92, ref :100, status `'confirmed'` :113, `totalPrice` :99) |
| TC-102 | Total price = price × quantity | `backend/src/services/bookingService.js:99` (`parseFloat(event.price) * data.quantity`) |
| TC-103 | Available seat count decreases after a booking | `backend/src/services/bookingService.js:85-92` + `backend/src/services/eventService.js:6-20` (`withPersonalSeats`) |
| TC-104 | Cancelling a booking restores seat availability | `backend/src/services/bookingService.js:126-136` (cancel deletes booking; `withPersonalSeats` recomputes availability) |
| TC-105 | Same user can book the same event multiple times | `backend/src/repositories/bookingRepository.js:91-99` (`getBookedQuantitiesForEvents`) + `withPersonalSeats` seat cap logic |
| TC-106 | 10th booking triggers FIFO replacement of the oldest booking | `backend/src/services/bookingService.js:70-79`, `backend/src/repositories/bookingRepository.js:65-85` (`countUserBookings`, `findOldestUserBookingExcludingEvent`) |
| TC-107 | FIFO pruning prefers the oldest booking from a different event | `backend/src/repositories/bookingRepository.js:79-84` (`findOldestUserBookingExcludingEvent`) + `backend/src/services/bookingService.js:70-78` |
| TC-111 | Ticket quantity capped at 10 or available seats (whichever is lower) | `backend/src/validators/bookingValidator.js:39-41` (quantity 1–10) + `backend/src/services/bookingService.js:85-92` (`InsufficientSeatsError` when `personalAvailable < quantity`) |
| TC-113 | New booking status is "confirmed" | `backend/src/services/bookingService.js:112-114` (status `'confirmed'`) |
| TC-115 | Customer form accepts valid 10-digit phone and email formats | `backend/src/validators/bookingValidator.js:22-37` (name ≥ 2 chars, valid email, phone format) |
| TC-069 | API booking endpoints return the user's bookings | `backend/src/routes/bookingRoutes.js:148` (GET /), `:196` (GET /ref/:ref), `:240` (GET /:id) → `backend/src/controllers/bookingController.js:4-25` → `bookingService.getBookings/getBookingById/getBookingByRef` |
| TC-070 | API cancel and clear-all booking endpoints succeed | `backend/src/routes/bookingRoutes.js:321` (DELETE /), `:369` (DELETE /:id) → `bookingController.cancelBooking` / `clearAllBookings` |

### Component (5)

| TC-ID | Scenario | Source |
|---|---|---|
| TC-042 | Quantity stepper respects valid bounds | `frontend/app/events/[id]/page.tsx:69-157` (BookingForm: `+`/`−` buttons, `#ticket-count`, max `min(10, availableSeats)`) |
| TC-043 | Price summary updates live with quantity | `frontend/app/events/[id]/page.tsx:141-150` (price × quantity total row) |
| TC-062 | Refund eligibility — single-ticket booking is eligible | `frontend/app/bookings/[id]/page.tsx:21-70` (RefundEligibility: `quantity === 1 ? eligible : ineligible`) |
| TC-063 | Refund eligibility — group booking is not eligible | `frontend/app/bookings/[id]/page.tsx:27` (`quantity > 1` → ineligible; message uses booking quantity) |
| TC-064 | Refund check shows spinner before revealing the result | `frontend/app/bookings/[id]/page.tsx:30-68` (4-second `setTimeout` spinner) |

### E2E (10)

| TC-ID | Scenario | Source |
|---|---|---|
| TC-044 | Book a single ticket successfully | Full journey: login → `/events/:id` → booking form → confirm → confirmation card |
| TC-045 | Book multiple tickets successfully | Same journey with quantity > 1 |
| TC-046 | "View My Booksings" link opens the bookings list after booking | Confirmation card (`frontend/app/events/[id]/page.tsx:47-55`) → `/bookings` → booking card appears |
| TC-047 | "Browse More Events" returns to the events list | Confirmation card button |
| TC-060 | Bookings list displays all booking cards | `/bookings` page (`frontend/app/bookings/page.tsx:94-107`) + `BookingCard` (`frontend/components/bookings/BookingCard.jsx:30-99`) |
| TC-061 | Booking detail page shows all sections | `/bookings/:id` page (`frontend/app/bookings/[id]/page.tsx:143-226`) |
| TC-065 | Cancel a booking from the bookings list card | `BookingCard` cancel button + `ConfirmDialog` ("Yes, cancel it") |
| TC-066 | Cancel a booking from the detail page | Detail page "Cancel Booking" → confirm dialog → toast "Booking cancelled successfully" → redirect to `/bookings` |
| TC-067 | Clear all bookings shows the empty state | `/bookings` "Clear all bookings" (confirm) → "No bookings yet" empty state (`frontend/app/bookings/page.tsx:56-62, 80-92`) |
| TC-068 | "← Back to My Bookings" returns to the list | `frontend/app/bookings/[id]/page.tsx:208-212` |

---

## Contested Assignments (decision rationale)

**TC-060 / TC-061 (booking list display / detail sections)** — Scenario "Suggested Layer: E2E"; considered Component (data comes from React Query hooks hitting the bookings API). Rationale: the scenarios assert data returned by the API rendered in the UI across a navigation (list → detail). E2E is the lowest layer that exercises the real full stack (API → hook → component). Component tests with mocked API data can be added later as defense-in-depth once component test infra exists.

**TC-042 / TC-043 (stepper + price summary)** — Scenario "Suggested Layer: E2E"; considered E2E. Rationale: these are pure form interactions (button clicks, quantity state, total recomputation) with no navigation or API call. Push down to Component. E2E coverage would duplicate.

**TC-062 / TC-063 / TC-064 (refund eligibility)** — Scenario "Suggested Layer: E2E"; considered E2E but the logic is client-side with a fixed 4-second `setTimeout`. Rationale: Component (with fake timers for the spinner duration). E2E would burn ~8 seconds per scenario (4s check + 4s result wait) and adds no coverage beyond the component. Per best-practices, the timed spinner must use auto-waiting assertions (`expect(...).toBeVisible()` / `not.toBeVisible({ timeout })`) — never `waitForTimeout`.

**TC-102 (totalPrice)** — Scenario "Suggested Layer: E2E"; considered E2E. Rationale: `totalPrice = price × quantity` is a backend business rule computed in `bookingService.createBooking` (`bookingService.js:99`). Push down to API: assert `totalPrice` in the `POST /api/bookings` response. The UI display is covered by TC-045 (E2E) as defense in depth.

**TC-100 / TC-101 (booking ref format)** — Scenario "Suggested Layer: E2E"; considered E2E and API. Rationale: `randomRef` is a pure function (no I/O) → Unit for the format/prefix rule. Uniqueness requires a DB lookup (`generateUniqueRef` → `findByRef`) → API (create two bookings, assert distinct refs). The existing E2E regex assertion (`TC-102` in `tests/booking-management.spec.js`) is an anti-pattern: pure logic belongs at Unit/API.

**TC-065 / TC-066 / TC-067 (cancel / clear all)** — Scenario "Suggested Layer: E2E"; considered API (DELETE endpoints exist) and E2E. Rationale: the UI journeys (dialog confirm, toast, redirect, list update) are E2E; the cancellation itself (`DELETE /api/bookings/:id`, `DELETE /api/bookings`) is API. Defense-in-depth at both layers.

**TC-044 / TC-045 (book ticket via UI)** — Scenario "Suggested Layer: E2E"; considered API. Rationale: full journey (login → event detail → form → confirm) is E2E. The booking creation contract (TC-048) is API. Defense-in-depth.

**TC-111 (quantity cap)** — Scenario "Suggested Layer: E2E"; considered API and Unit. Rationale: the cap `min(10, availableSeats)` is enforced twice: at the API by `bookingValidator` (quantity 1–10) and by the seat check in `createBooking` (throws `InsufficientSeatsError`), and in the UI by the stepper. Push down to API (validator + service check). The pure `min(10, availableSeats)` computation is inline in the BookingForm; a Unit test is only possible if extracted.

**TC-068 (back navigation)** — Navigation-only scenario; E2E kept (single navigation step), but priority is P2/low value.

---

## Anti-Patterns Found in Existing Tests

Existing test file: `tests/booking-management.spec.js` (tests: TC-001, TC-002, TC-003, TC-004, TC-006, TC-102).

1. **Ice-cream cone** — the entire existing suite is E2E (no API, Unit, or Component layers at all). For this scope, add the API layer tests (TC-048, TC-069, TC-070) and Unit tests (TC-100) via the smallest reliable runner (see infra note).
2. **Pure logic tested at E2E** — the existing "TC-102" test asserts the booking ref regex (`/^T-[A-Z0-9]{6}$/`) at E2E. `randomRef` is a pure function with no I/O; this belongs in Unit (`randomRef`) and/or API (ref format in create response).
3. **API contract untested** — no existing test exercises `POST /api/bookings`, `GET /api/bookings`, `GET /api/bookings/:id`, `GET /api/bookings/ref/:ref`, `DELETE /api/bookings/:id`, or `DELETE /api/bookings`.
4. **Missing refund coverage** — no test covers refund eligibility (TC-062–TC-064); when added, the 4-second spinner needs auto-waiting assertions (allowed exception to no-waitForTimeout), not arbitrary sleeps.
5. **Input validation tested through the full UI** — the customer form rules (TC-115) and booking validator boundaries (TC-111) belong at API (`bookingValidator.js`), not via the multi-page E2E journey.
6. **Hardcoded production base URL** — tests and `playwright.config.ts` point at `https://eventhub.rahulshettyacademy.com`, while best-practices specify `http://localhost:3000` (frontend) and `http://localhost:3001` (backend). Inconsistent; the hosted URL may be intentional for this training environment, but the config/test duplication of `BASE_URL` is fragile.
7. **Self-containment issues** — tests depend on pre-seeded/live data (e.g., `clearBookings` before each booking) and shared demo credentials; each Booking test should create its own event/booking state or clear bookings first.

---

## Infrastructure Notes (required for Unit and Component layers)

- **API layer**: no new infrastructure needed — Playwright's `request` fixture (or `APIRequestContext`) can call `http://localhost:3001/api` with a JWT from `/api/auth/login`.
- **Unit layer (TC-100, TC-101)**: `randomRef` is CommonJS and pure; runnable with Node's built-in test runner (`node --test`) without new dependencies. `generateUniqueRef`'s uniqueness half needs a repository mock (e.g., injecting a `findByRef` stub) or Jest/Vitest.
- **Component layer (TC-042, TC-043, TC-062, TC-063, TC-064)**: requires adding a frontend test runner (Vitest + Testing Library + jsdom) and mocking React Query/API calls; the 4-second spinner needs fake timers.
- **Existing test tooling**: root has Playwright only. Backend/frontend have no test runner installed (see `backend/package.json`, `frontend/package.json`).
