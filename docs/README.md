# HALA-MITRA — Website Prototype

This is a mobile-first, clickable frontend prototype based on the uploaded HALA-MITRA Product & Engineering Build Specification.

## Run it
1. Extract the ZIP.
2. Open `index.html` in Chrome, Edge, or another modern browser.
3. No build tools or internet connection are required.

## Included in this prototype
- Farmer marketplace: operation categories, sample machine listings, location/date search, machine details and a demo booking-request interaction.
- Vendor portal: sample fleet metrics, booking inbox and inventory status.
- Admin portal: sample verification queue and visual approval interaction.
- Responsive layouts for phone and desktop.

## Important limitations
This is a frontend demonstration, not a production rental marketplace. All machine records, prices, reviews, vendor activity and approvals are sample data. It does not create accounts, send OTPs, reserve real machines, process payments, upload documents, calculate live road distance, or store data. The booking button only displays a demo confirmation.

## Recommended production architecture (as specified in the product document)
- `apps/web`: Next.js App Router + React + TypeScript + Tailwind CSS (farmer PWA, vendor portal, admin portal).
- `services/api`: Python FastAPI modular monolith with identity, vendors, centres, catalog, compatibility, availability, search, pricing, bookings, payments, reviews, inspections, maintenance, notifications, admin, IoT and audit modules.
- PostgreSQL + PostGIS for transactional and geospatial data; Redis only for cache/temporary holds.
- Managed authentication (phone OTP/JWT), private object storage, payment-provider adapter, map/routing adapter and notification provider.
- IoT/MQTT is a later phase. Marketplace operation must not depend on IoT hardware.

## Recommended build order
1. Confirm pilot district, initial machine categories, rental units, booking approval policy, delivery model and cancellation/deposit policy.
2. Implement authentication and role/resource authorisation in the backend.
3. Build vendor onboarding, centre verification and individually identified machine inventory.
4. Implement compatibility + real availability + PostGIS search and nearby alternatives.
5. Add transactional booking holds, database-level overlap prevention, quote snapshots and payment webhooks.
6. Add inspections, reviews, disputes, notifications, reporting and then optional IoT.

## Production safety requirements
Never trust frontend role hiding as security. Enforce permissions and ownership in the API. Never show a booking as confirmed before backend/payment conditions are satisfied. Never use a simple `is_available` flag as the availability source of truth. Never expose private identity documents or exact live machine GPS publicly. See the source specification for complete requirements and acceptance criteria.
