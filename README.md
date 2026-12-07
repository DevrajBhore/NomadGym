# NomadGym

**Book a gym by the hour. No membership required.**

🔗 **Live:** [nomadgym.xyz](https://nomadgym.xyz)

Indian gyms sell monthly and annual memberships almost exclusively. That doesn't work for
travellers, people with irregular schedules, or anyone unwilling to commit a year upfront.
NomadGym lets users find a verified gym nearby and book a single session, paying only for
the time they use.

---

## Screenshots

> _Add 3–4 screenshots here — the landing page, the map discovery view, a gym detail page,
> and the owner dashboard. This is the first thing a visitor looks at._

| Discovery | Booking | Owner dashboard |
|-----------|---------|-----------------|
| _screenshot_ | _screenshot_ | _screenshot_ |

---

## Features

### For members
- **Map-based discovery** — find nearby verified gyms using Leaflet and browser geolocation
- **Hourly booking** — pick a date and time slot, see live availability and transparent pricing
- **Online payment** — Razorpay checkout with instant booking confirmation
- **Booking history** — view upcoming and past sessions
- **Accounts** — email/password or Google sign-in, with email verification and password reset

### For gym owners
- **Listing management** — add a gym with photos, location, pricing and facilities
- **Two-tier availability** — set recurring weekly schedules, then override specific dates
- **Booking management** — see who is booked in and when
- **Check-in verification** — verify a member's booking when they arrive

### For admins
- **Platform oversight** — manage gyms across the platform
- **Availability auditing** — inspect any gym's schedule

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18, Vite, React Router, Context API |
| Backend | Node.js, Express |
| Database | MongoDB with Mongoose |
| Auth | JWT, Passport (Google OAuth 2.0), bcrypt |
| Payments | Razorpay |
| Media | Cloudinary |
| Maps | Leaflet, browser Geolocation API |
| Email | Nodemailer (verification, password reset) |

**Scale:** 30 React pages · 38 REST endpoints · 5 data models · 175+ commits

---

## Architecture

```
backend/
├── config/          # database connection
├── models/          # Users, Gym, Booking, GymAvailability, RecurringAvailability
├── controllers/     # request handling per domain
├── routes/          # auth · gym · booking · availability · recurring
├── middleware/      # JWT verification, file upload
├── utils/           # razorpay, cloudinary, passport, email, scheduled cleanup
└── server.js

frontend/src/
├── pages/
│   ├── user/        # discovery, maps, booking, payment, confirmation
│   ├── owner/       # dashboard, availability, bookings, check-in
│   ├── admin/       # gym management, availability auditing
│   ├── auth/        # login, register, verify, forgot/reset password
│   └── profile/     # my bookings
├── components/      # shared UI
├── context/         # auth state
└── api/             # axios configuration
```

### Design notes

**Payment verification is server-side.** Razorpay returns a signature with the payment
response. The backend recomputes and verifies that signature before a booking is confirmed —
a client-side success callback is never trusted on its own.

**Availability is two-tiered.** Gym owners set a recurring weekly schedule, and date-specific
entries override it for holidays or one-off changes. A scheduled cleanup job removes expired
slots so listings stay accurate without owners having to prune them manually.

**Access control is role-based at the route level.** Members, owners and admins hit different
route groups, and middleware enforces that an owner can only read and modify their own gyms.

---

## Running locally

### Prerequisites
Node.js 18+, a MongoDB instance, and accounts for Razorpay, Cloudinary and Google OAuth.

```bash
git clone https://github.com/DevrajBhore/NomadGym
cd NomadGym

# Backend
cd backend
npm install
cp .env.example .env     # then fill in your own credentials
npm start

# Frontend (in a second terminal)
cd frontend
npm install
cp .env.example .env
npm run dev
```

### Environment variables

Create `backend/.env`:

```
PORT=
MONGO_URI=
JWT_SECRET=
CLIENT_URL=
CLIENT_ORIGIN=
EMAIL_USER=
EMAIL_PASS=
RAZORPAY_KEY_ID=
RAZORPAY_SECRET=
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
NODE_ENV=
```

And `frontend/.env`:

```
VITE_URL_API=
VITE_RAZORPAY_KEY_ID=
VITE_GOOGLE_CLIENT_ID=
```

> Never commit these files. Both are listed in `.gitignore`.

---

## Roadmap

- [ ] Automated test coverage
- [ ] Gym owner analytics (occupancy, revenue by slot)
- [ ] Member reviews and ratings
- [ ] Multi-city expansion

---

## About

Built and maintained solo by **Devraj Bhore** since June 2025.

[Portfolio](https://devrajbhore.vercel.app) · [GitHub](https://github.com/DevrajBhore) · bhoredevraj896@gmail.com
