# Architecture

Diagrams: [`docs/diagrams/app-layer.svg`](https://github.com/dawidolko/CinemaReserve-Project-Node-Angular/blob/main/docs/diagrams/app-layer.svg) and [`docs/diagrams/architecture.svg`](https://github.com/dawidolko/CinemaReserve-Project-Node-Angular/blob/main/docs/diagrams/architecture.svg).

## Folder structure

```text
CinemaReserve-Project-Node-Angular/
├── backend/
│   └── src/
│       ├── app.js            # Express app, CORS, JSON, route mounting
│       ├── server.js         # sequelize.sync(), listen on PORT
│       ├── config/database.js
│       ├── middleware/auth.js  # authenticate (JWT), requireAdmin
│       ├── models/           # User, Movie, Hall, Seat, Screening, Reservation, SiteContent, SectionOrder
│       ├── routes/           # auth, movies, halls, screenings, reservations, content, admin
│       └── seeders/seed.js
├── frontend/
│   ├── src/app/
│   │   ├── core/             # services, guards, interceptors
│   │   ├── shared/components/ # navbar, footer
│   │   └── pages/            # home, movie-detail, seat-select, login, register, profile,
│   │                         # my-reservations, admin/*
│   ├── src/styles.scss       # Tailwind layers and component classes
│   └── tailwind.config.js
├── docs/                     # diagrams, screenshots
└── .tools/docker/            # compose, Dockerfiles, nginx.conf
```

## API (from `backend/src/routes`)

| Method | Path | Access |
| --- | --- | --- |
| POST | `/api/auth/register`, `/api/auth/login` | public |
| GET / PUT | `/api/auth/me`, `/api/auth/profile` | signed in |
| GET | `/api/movies`, `/api/movies/:id` | public |
| POST / PUT / DELETE | `/api/movies`, `/api/movies/:id` | admin |
| GET | `/api/screenings`, `/api/screenings/:id` | public |
| POST / PUT / DELETE | `/api/screenings`, `/api/screenings/:id` | admin |
| GET / POST / DELETE | `/api/halls`, `/api/halls/:id` | admin |
| POST | `/api/reservations` | signed in |
| GET | `/api/reservations/my` | signed in |
| PATCH | `/api/reservations/:id/cancel` | signed in (owner) |
| GET | `/api/content`, `/api/content/sections` | public |
| PUT | `/api/content/:key`, `/api/content/sections` | admin |
| GET | `/api/admin/stats`, `/api/admin/reservations`, `/api/admin/users` | admin |
| PUT | `/api/admin/users/:id/role` | admin |

## Data model

```mermaid
erDiagram
    HALL ||--o{ SEAT : has
    HALL ||--o{ SCREENING : hosts
    MOVIE ||--o{ SCREENING : "shown in"
    SCREENING ||--o{ RESERVATION : has
    SEAT ||--o{ RESERVATION : "booked as"
    USER ||--o{ RESERVATION : makes
```

`SiteContent` (key-value texts) and `SectionOrder` (home sections, order and visibility) stand alone. A reservation is one row per seat.

## Request flow

```mermaid
flowchart LR
    B[Browser] -->|:80| N[Nginx]
    N -->|Angular SPA, try_files to index.html| B
    N -->|/api/*| E[Express :3000]
    E -->|Sequelize| DB[(MySQL 8)]
    B -->|poster URLs| T[image.tmdb.org]
```

![Application Architecture](https://raw.githubusercontent.com/dawidolko/CinemaReserve-Project-Node-Angular/main/docs/diagrams/architecture.svg)
