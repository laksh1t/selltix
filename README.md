# Selltix
 
A full-stack event ticketing platform built to never oversell a seat.
 
Organizers create events and ticket tiers. Attendees book seats, pay with Razorpay, and receive QR-code tickets that are scanned at the door. The backend focuses on two correctness problems in ticketing: race-free inventory under concurrent load, and trustworthy payment confirmation.
 
**Stack:** Node.js, Express 5, PostgreSQL, Prisma, Zod, JWT, Razorpay, React 18, Vite
 
## Features
 
- **Attendees:** browse upcoming events, book multiple ticket tiers in one checkout, pay via Razorpay, view QR-code tickets
- **Organizers:** create organizations and events, define ticket tiers with price and capacity, view bookings, see event analytics (revenue, tickets sold, check-ins), check attendees in by ticket code
- **Platform:** JWT access + refresh tokens with silent refresh, request validation, rate limiting, structured logging
## Architecture
 
A layered monolith: a React SPA calls a single REST API. Only the service layer contains business logic or talks to the database.
 
```mermaid
flowchart TD
    Client["React SPA"]
    RZP["Razorpay"]
 
    subgraph API["Express API /api/v1"]
        MW["Middleware<br/>helmet · rate limit · JWT auth · Zod validation"]
        C["Routes → Controllers"]
        S["Services<br/>business logic · transactions"]
        E["Error handler"]
    end
 
    DB[("PostgreSQL")]
 
    Client -- "REST + Bearer token" --> MW
    Client -- "Checkout" --> RZP
    RZP -- "Signed webhook" --> MW
    MW --> C --> S
    S -- "Prisma" --> DB
    S -- "Create order" --> RZP
    C -. "errors" .-> E
```
 
Services throw `ApiError(status, message)`; a single error middleware converts it to a JSON response and returns a generic 500 for anything unexpected.
 
## Key Engineering Decisions
 
### Race-free inventory
 
Reading `soldCount`, checking capacity, and then writing has a race: two buyers can both see 99/100 and both buy the last seat. Selltix does the check and the increment in one statement inside a transaction:
 
```sql
UPDATE "TicketType"
SET    "soldCount" = "soldCount" + $quantity
WHERE  "id" = $ticketTypeId
  AND  "eventId" = $eventId
  AND  "capacity" - "soldCount" >= $quantity;
```
 
PostgreSQL locks the row during the update, and a competing transaction re-checks the `WHERE` clause after the lock is released. If zero rows are updated, the transaction rolls back, so no seats are held for any tier in the cart.
 
### Server-side pricing
 
The client sends only `ticketTypeId` and `quantity`. Prices are read from the database, and `priceAtPurchase` is stored on each booking item so later price changes don't affect past orders.
 
### Payment confirmed by webhook
 
Booking reserves seats and creates a `PENDING` booking with a 15-minute hold, then a Razorpay order. After the user pays, Razorpay sends an HMAC-signed webhook; the server verifies the signature, marks the payment and booking confirmed, and generates tickets. The browser callback only redirects the user, so a closed tab or tampered client can never confirm a booking.
 
### Authentication
 
- **Access token:** 15 minutes, verified without a database call
- **Refresh token:** 7 days, checked against the user's `tokenVersion` so it can be revoked
- Passwords hashed with bcrypt; separate secrets for each token type
- Login and registration are rate-limited per IP
### Check-in
 
Check-in verifies the scanner owns the event, rejects tickets that are not `VALID`, and records an `Attendance` row. A unique constraint on `Attendance.ticketId` prevents double check-ins at the database level.
 
### Other choices
 
- Soft deletes on organizations, events and ticket types preserve booking history
- UUID primary keys and ownership checks on every organizer action (prevents IDOR)
- Indexes on all foreign keys and filtered status columns
- Environment variables validated with Zod at startup
## Data Model
 
**User → Organization → Event → TicketType**, and on the purchase side **Booking → BookingItem → Ticket → Attendance**, with **Payment** linked to Booking.
 
**Booking status:** `PENDING → CONFIRMED` (or `EXPIRED`, `CANCELLED`, `REFUNDED`)
 
## API
 
Base URL `/api/v1`. Protected routes require `Authorization: Bearer <token>`.
 
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/auth/register` | | Register |
| POST | `/auth/login` | | Login |
| POST | `/auth/refresh` | | Refresh tokens |
| POST | `/organizations` | Yes | Create organization |
| GET | `/organizations` | Yes | My organizations |
| GET | `/events` | | Upcoming published events |
| GET | `/events/:id` | | Event details |
| POST | `/events` | Yes | Create event |
| PATCH | `/events/:id` | Yes | Update or publish event |
| DELETE | `/events/:id` | Yes | Soft-delete event |
| GET | `/events/:id/bookings` | Yes | Event bookings |
| GET | `/events/:id/analytics` | Yes | Event analytics |
| GET | `/events/:eventId/ticket-types` | | List ticket tiers |
| POST | `/events/:eventId/ticket-types` | Yes | Create ticket tier |
| POST | `/bookings` | Yes | Reserve seats and create payment order |
| GET | `/bookings/me` | Yes | My bookings and tickets |
| POST | `/bookings/webhook` | Signature | Razorpay webhook |
| POST | `/tickets/:ticketCode/checkin` | Yes | Check in a ticket |
 
## Getting Started
 
**Prerequisites:** Node.js 18+, PostgreSQL, Razorpay test keys
 
```bash
git clone https://github.com/laksh1t/selltix.git
cd selltix
 
# Backend
npm install
cp .env.example .env
npx prisma migrate dev
npm run dev                 # http://localhost:5000
 
# Frontend
cd client
npm install
cp .env.example .env
npm run dev                 # http://localhost:5173
```
 
**Backend `.env`:** `DATABASE_URL`, `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET`, `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`, `RAZORPAY_WEBHOOK_SECRET`, `PORT` (optional), `LOG_LEVEL` (optional)
 
**Frontend `.env`:** `VITE_API_URL`, `VITE_RAZORPAY_KEY_ID`
 
To test payments locally, expose the API with a tunnel (e.g. ngrok) and register `<tunnel-url>/api/v1/bookings/webhook` in the Razorpay dashboard for the `payment.captured` event.
 
## Project Structure
 
```
prisma/              schema and migrations
src/
  routes/            endpoint definitions
  controllers/       HTTP layer
  services/          business logic and transactions
  middlewares/       auth, validation, rate limiting, errors
  validations/       Zod schemas
  config/ utils/     env config, JWT, logger, pagination
client/src/
  pages/             marketplace, tickets, organizer dashboard
  api/axios.js       auth header and token refresh
```

 
