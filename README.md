# NexTrip — Travel Website Frontend

**Tagline:** Explore More. Travel Further.  
**Technology:** HTML5, CSS3, Vanilla JavaScript (ES6+)  
**Currency:** Indian Rupees (₹ INR)

NexTrip is a multi-page travel website frontend designed as a portfolio/internship project. It includes customer-facing travel pages and a separate administrator portal.

## Pages

- `index.html` — Home page
- `destinations.html` — Destination listings, search, region filter and price sorting
- `packages.html` — Tour package listings and booking requests
- `hotels.html` — Hotel listings and booking requests
- `flights.html` — Sample flight search and booking requests
- `itinerary.html` — Add and remove itinerary activities
- `gallery.html` — Travel photo gallery
- `reviews.html` — Customer reviews and ratings
- `contact.html` — Contact form
- `login.html` / `register.html` — Demo customer authentication
- `dashboard.html` — Customer booking dashboard
- `admin-login.html` — Separate admin sign-in page
- `admin.html` — Admin dashboard for users, bookings, packages and reviews

## Run the project

1. Extract `NexTrip-Website.zip`.
2. Open the `NexTrip` folder in VS Code.
3. Run `index.html` with the Live Server extension (recommended), or open it in a modern browser.
4. An internet connection is needed for remote travel photos and Google Fonts.

## Demo admin access

- Email: `admin@nextrip.demo`
- Password: `NexTrip@2026`

The admin dashboard redirects to `admin-login.html` unless the demo admin login has been completed in the current browser tab/session.

## Frontend demo limitations — read before submission

This is a frontend-only learning project. Customer accounts, booking requests, reviews and itinerary items use browser `localStorage`. The admin demo session uses `sessionStorage`. Data is local to the browser and is not shared between devices or users.

**The frontend admin gate is not real security.** A person who can inspect or modify browser code/storage can bypass it. Do not deploy this demo as a real booking service or store real passwords/payment details. Production authentication and authorization must be enforced by the backend.

Flight fares, hotel rates and package prices are illustrative sample values in INR. No live airline/hotel inventory, payment gateway, email delivery or actual reservation provider is connected.

## Suggested Java Spring Boot backend integration (future phase)

Replace the localStorage calls in `js/app.js` with API requests. Suggested backend modules:

- `auth` — registration, login, JWT/session handling, password hashing
- `user` — customer profile and account management
- `destination` — destination catalogue and search
- `package` — package CRUD and pricing
- `hotel` — hotel catalogue and availability
- `flight` — flight provider integration or sample route search
- `booking` — create, view, update and cancel bookings
- `itinerary` — customer itinerary CRUD
- `review` — rating and review moderation
- `contact` — contact message submission
- `admin` — role-protected management endpoints

Suggested REST API routes:

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/auth/register` | Register customer |
| POST | `/api/auth/login` | Authenticate customer |
| GET | `/api/destinations` | List/search destinations |
| GET, POST | `/api/packages` | List/create packages |
| GET, POST | `/api/bookings` | List/create customer bookings |
| PATCH | `/api/bookings/{id}/status` | Admin updates booking status |
| GET | `/api/admin/users` | Admin-only user management |
| GET, POST | `/api/reviews` | List/submit reviews |
| GET, POST | `/api/itinerary` | Manage itinerary items |

Use Spring Security with server-side `ROLE_ADMIN` checks for every admin endpoint, BCrypt password hashing, validation, and a relational database such as MySQL. Never rely on hiding an admin link or a JavaScript check for authorization.

## Project structure

```text
NexTrip/
├── index.html
├── destinations.html
├── packages.html
├── hotels.html
├── flights.html
├── itinerary.html
├── gallery.html
├── reviews.html
├── contact.html
├── login.html
├── register.html
├── dashboard.html
├── admin-login.html
├── admin.html
├── css/
│   └── style.css
├── js/
│   ├── data.js
│   ├── common.js
│   └── app.js
├── assets/
└── README.md
```
