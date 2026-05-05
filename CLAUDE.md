# Joshva's Piano Studio — Project Guide

## Overview

A zero-dependency Node.js web application for a piano teaching studio. It includes a public-facing website and a full content management admin panel. All data is stored in a single JSON file (`server/data/db.json`). No npm install required.

## Project Structure

```
joshvas-piano/
├── server/
│   ├── index.js              Entry point — HTTP server, route table, static file serving
│   ├── config/
│   │   ├── auth.js           PBKDF2 password hashing + HMAC-SHA256 JWT (zero deps)
│   │   └── db.js             JSON file database with atomic writes and in-memory mutex
│   ├── routes/
│   │   ├── auth.js           POST /api/auth/login|register|logout, GET /api/auth/me
│   │   ├── courses.js        Public + admin CRUD for courses
│   │   ├── clips.js          Public + admin CRUD for gallery clips (YouTube)
│   │   ├── testimonials.js   Public + admin CRUD for testimonials
│   │   ├── bookings.js       POST /api/bookings (public demo booking), admin list/status
│   │   └── settings.js       GET /api/settings (public), GET+PATCH /api/admin/settings
│   ├── utils/
│   │   ├── http.js           sendJson, sendError, readJsonBody, requireAdmin, rateLimit
│   │   ├── validate.js       Lightweight schema validator (replaces zod)
│   │   └── seed.js           Seeds db.json with demo data and default admin user
│   └── data/
│       └── db.json           ⚠ Persistent database — back this up
├── public/
│   ├── index.html            Public website
│   ├── css/styles.css        Global stylesheet (dark/light theme)
│   ├── js/
│   │   ├── app.js            Public site JS — loads settings, clips, courses, testimonials, booking form
│   │   └── logo.js           Animated SVG piano logo
│   └── admin/
│       ├── index.html        Admin SPA shell
│       ├── admin.css         Admin-specific styles
│       └── admin.js          Admin SPA logic — all tabs
├── tests/
│   └── integration.test.js   48-test end-to-end suite (boots real server, real DB)
├── package.json              Zero dependencies, Node 20+ required
├── DEPLOYMENT.md             Full deployment guide (PM2, systemd, Docker, Nginx)
└── CLAUDE.md                 This file
```

## How to Run

### Prerequisites
- Node.js v20 or later (`node --version` must show v20+)

### First run
```cmd
cd C:\Dominic\Projects\JoshvaPianoStudio\joshvas-piano

:: Seed the database (creates server/data/db.json with demo content)
node server/utils/seed.js

:: Start the server
node server/index.js
```

### Restart (after code changes)
Stop the current server (Ctrl+C in the terminal running it), then:
```cmd
node server/index.js
```

### URLs
| Page        | URL                            |
|-------------|--------------------------------|
| Public site | http://localhost:3000          |
| Admin panel | http://localhost:3000/admin    |
| Health      | http://localhost:3000/api/health |

## Default Credentials
| Role    | Email                        | Password     |
|---------|------------------------------|--------------|
| Admin   | admin@joshvaspiano.com       | Admin@1234   |
| Student | priya@example.com            | Student@123  |

## Admin Panel Tabs

| Tab          | What it edits                                      |
|--------------|----------------------------------------------------|
| Dashboard    | Overview stats + recent bookings                   |
| Home         | Hero text, stats, contact info, WhatsApp number    |
| Courses      | Create / edit / delete / publish courses           |
| Gallery      | Add / edit / delete YouTube video clips            |
| Testimonials | Create / edit / delete / publish testimonials      |
| Demos        | View bookings, update status, send WhatsApp        |
| Newsletter   | View email subscribers                             |

## WhatsApp Integration

When a customer submits a demo booking on the public site:
1. The booking is saved to `db.json`.
2. A pre-filled WhatsApp link is returned — the customer sees a green "Also notify us on WhatsApp" button.
3. In the Admin → Demos tab, each row has a 📲 button that opens WhatsApp with the full booking details pre-filled.

**WhatsApp number** is stored in Settings (`server/data/db.json` → `settings.whatsappNumber`).
It is editable by the admin under **Admin → Home → Contact & WhatsApp**.
Format: digits only with country code, e.g. `919791733023` for +91 979-173-3023.

## Settings API

| Route                   | Auth    | Purpose                       |
|-------------------------|---------|-------------------------------|
| GET /api/settings       | Public  | Returns all site settings     |
| GET /api/admin/settings | Admin   | Same (used by admin panel)    |
| PATCH /api/admin/settings | Admin | Update one or more settings   |

Editable settings fields:
- `siteName`, `tagline`
- `contactEmail`, `contactPhone`, `whatsappNumber`
- `heroEyebrow`, `heroTitle`, `heroLede`
- `statStudents`, `statYears`, `statRating`

## Public Site Dynamic Content

The public site loads settings on startup and applies them to:
- `#hero-eyebrow` — eyebrow text above the hero headline
- `#hero-title` — hero headline (text only, no HTML)
- `#hero-lede` — hero subtitle paragraph
- `#stat-students`, `#stat-years`, `#stat-rating` — stat numbers
- `#footer-email` — contact email link in footer

## Security Notes

- JWT secret defaults to a random value per boot. **Set `JWT_SECRET` env var in production** or sessions reset on every restart.
- Rate limits: 10 logins/min, 5 bookings/min, 3 newsletter signups/min, 5 registrations/min (per IP).
- Passwords use PBKDF2-SHA512 with 100,000 iterations.
- Atomic DB writes (write-to-temp + rename) prevent corruption.

## Run Tests

```cmd
node tests/integration.test.js
:: Expected: 48 passed, 0 failed
```

## Environment Variables

| Variable     | Default                | Notes                              |
|--------------|------------------------|------------------------------------|
| PORT         | 3000                   | HTTP port                          |
| JWT_SECRET   | random per boot        | Set this in production             |
| NODE_ENV     | unset                  | Set to `production` for HTTPS cookies |
