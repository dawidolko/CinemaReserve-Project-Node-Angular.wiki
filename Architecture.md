# Architecture

Diagrams: [`docs/diagrams/app-layer.svg`](https://github.com/dawidolko/CinemaReserve-Project-Node-Angular/blob/main/docs/diagrams/app-layer.svg) and [`docs/diagrams/architecture.svg`](https://github.com/dawidolko/CinemaReserve-Project-Node-Angular/blob/main/docs/diagrams/architecture.svg).

## Folder structure

```text
CinemaReserve-Project-Node-Angular/
├── backend/
│   ├── src/
│   │   ├── app.js            # Express app, security headers, route mounting
│   │   ├── server.js         # migration, start, release of held seats
│   │   ├── migrate.js        # brings a database of version 1 up to date
│   │   ├── seo.js            # titles, JSON-LD, sitemap
│   │   ├── config/           # database, the rules of the public demo
│   │   ├── lib/              # bookings, prices, seats, programme, reports, calendar
│   │   ├── middleware/       # sign-in, request limits, demo, pages
│   │   ├── models/           # Cinema, Hall, Seat, Movie, Screening, Booking, Reservation, ...
│   │   ├── routes/           # one file for each part of the API
│   │   └── seeders/          # sample data
│   └── test/                 # prices, holds, double booking, demo, migration, panel
├── frontend/
│   ├── public/media/         # films and photographs with credits.json
│   ├── src/app/
│   │   ├── core/             # services, guards, interceptors, languages
│   │   ├── shared/           # seat map, selects, player, offers
│   │   └── pages/            # public pages, booking/*, admin/*
│   ├── src/i18n/             # pl.json, en.json
│   └── test/                 # both dictionaries have equal keys
├── deploy/                   # the public demo in one container
├── docs/                     # diagrams, screenshots
└── .tools/docker/            # compose, Dockerfiles, nginx.conf
```

## API (from `backend/src/routes`)

| Method | Path | Access |
| --- | --- | --- |
| POST | `/api/auth/register`, `/api/auth/login` | public |
| GET / PUT | `/api/auth/me`, `/api/auth/profile` | signed in |
| GET | `/api/cinemas`, `/api/cinemas/:slug`, `/api/cinemas/:slug/programme` | public |
| GET | `/api/movies`, `/api/movies/:slug`, `/api/events`, `/api/events/:slug` | public |
| GET | `/api/offers`, `/api/bar`, `/api/rules` | public |
| GET | `/api/screenings`, `/api/screenings/:id` | public |
| POST | `/api/bookings` | public, holds seats |
| GET / PUT / DELETE | `/api/bookings/:code` | the code of the booking |
| POST | `/api/bookings/:code/pay`, `/api/bookings/:code/cancel` | the code |
| GET | `/api/bookings/:code/calendar.ics` | the code |
| GET | `/api/bookings/my` | signed in |
| GET / PUT / DELETE | `/api/watchlist`, `/api/watchlist/:movieId` | signed in |
| GET | `/api/content`, `/api/content/sections` | public |
| POST / PUT / DELETE | `/api/movies`, `/api/screenings`, `/api/halls`, `/api/offers`, `/api/bar`; `POST` and `PUT` for `/api/cinemas` | admin |
| PUT | `/api/content/:key`, `/api/content/sections` | admin |
| GET | `/api/admin/stats`, `/report`, `/planner`, `/reservations`, `/users` | admin |
| PUT | `/api/admin/users/:id/role` | admin |
| GET / POST | `/api/demo`, `/api/demo/login`, `/api/demo/panel` | only in the demo |

A code is a random word of 17 characters that only the buyer gets. A booking of an account also needs that account.

## Data model

```mermaid
erDiagram
    CINEMA ||--o{ HALL : has
    HALL ||--o{ SEAT : has
    HALL ||--o{ SCREENING : hosts
    MOVIE ||--o{ SCREENING : "shown in"
    SCREENING ||--o{ BOOKING : has
    BOOKING ||--o{ RESERVATION : "one row per seat"
    BOOKING ||--o{ BOOKING_ITEM : "from the bar"
    USER ||--o{ BOOKING : makes
    USER ||--o{ WATCH : "wants to see"
    EVENT }o--o{ MOVIE : shows
```

`SiteContent` (texts), `SectionOrder` (home page sections), `Offer` and `BarItem` hold what the panel edits.

## How a seat is sold once

Everything that takes a seat runs inside one transaction that first locks the showing (MySQL) or the whole file (SQLite). A unique key of the reservation refuses a second row even if that lock were missing. A hold ends after 8 minutes: the seats come back when the next visitor asks for the showing, or within a minute by a timer of the server.

## Request flow

```mermaid
flowchart LR
    B[Browser] -->|:80| N[Nginx]
    N -->|Angular SPA, try_files to index.html| B
    N -->|/api/*| E[Express :3000]
    E -->|Sequelize| DB[(MySQL 8)]
```

In the public demo one Node process sends the pages, the media and the API, and SQLite is a file in memory.

![Application Architecture](https://raw.githubusercontent.com/dawidolko/CinemaReserve-Project-Node-Angular/main/docs/diagrams/architecture.svg)
