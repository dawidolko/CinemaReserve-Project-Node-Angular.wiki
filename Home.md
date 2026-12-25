# CinemaReserve

![CinemaReserve: a picture of the project above a band with its logo, its name and cinema.dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/CinemaReserve-Project-Node-Angular/images/banner.jpg)

CinemaReserve is a full-stack cinema seat booking app. Visitors browse the "Now Showing" catalogue, open a movie to see its screenings grouped by date, pick seats on a colour-coded seat map and manage their reservations. Admins manage movies, screenings, halls, users and reservations, edit the home page texts and reorder home page sections.

The frontend is an Angular app with standalone components and Tailwind CSS; the backend is a Node.js Express REST API with Sequelize over MySQL and JWT authentication. In Docker, Nginx serves the built SPA and proxies `/api` to Express.

**Video demo:** [YouTube walkthrough](https://youtu.be/7ygXIAm0sFc)

## Features

- Home page with hero, "Now Showing", "Coming Soon" and promo sections
- Movie page with backdrop and screening schedule by date
- Seat map with free, taken, selected and VIP seats and a booking summary
- "My reservations" with status and cancel
- Registration, login and profile with JWT (24 h tokens)
- Admin panel: dashboard stats, movies (CRUD), screenings, halls with generated seats, users and roles, all reservations
- Editable site texts (hero, footer, promo) and home section order and visibility
- Seed script with 20 movies, 12 users, 3 halls and screenings for 7 days
- An accessibility panel on every page (text size, contrast, font, motion)

![Interactive seat map with colour-coded available, taken and VIP seats plus a booking summary sidebar](https://raw.githubusercontent.com/dawidolko/CinemaReserve-Project-Node-Angular/main/docs/screenshots/seat-selection.webp)

![Admin dashboard with stat cards, recent reservations table and quick stats](https://raw.githubusercontent.com/dawidolko/CinemaReserve-Project-Node-Angular/main/docs/screenshots/admin-dashboard.webp)

## Tech stack

| Part | Technology |
| --- | --- |
| Frontend | Angular ^20.3 (standalone components, router, forms), RxJS 7.8, TypeScript ~5.8, Tailwind CSS 3, Karma + Jasmine |
| Backend | Node.js, Express ^4.18, Sequelize ^6.35, mysql2, jsonwebtoken, bcryptjs, cors; nodemon for development |
| Database | MySQL 8.0 |
| Runtime | Docker Compose, Node 20 (images), Nginx |

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]

## Credits and license

Code: MIT, see [LICENSE](https://github.com/dawidolko/CinemaReserve-Project-Node-Angular/blob/main/LICENSE). This product uses the TMDB API but is not endorsed or certified by TMDB; posters are linked from `image.tmdb.org` and belong to their owners, see [CREDITS.md](https://github.com/dawidolko/CinemaReserve-Project-Node-Angular/blob/main/CREDITS.md).
