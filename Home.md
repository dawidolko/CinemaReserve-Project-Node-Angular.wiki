# CinemaReserve

![CinemaReserve: a picture of the project above a band with its logo, its name and cinema.dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/CinemaReserve-Project-Node-Angular/images/banner.jpg)

CinemaReserve is the website of a made-up cinema chain. A visitor picks one of five cinemas and a time, holds the seats on a map of the hall, adds something from the bar, pays in a step marked as a demo and gets a ticket with a QR code. The staff plan the halls in a panel. The site speaks Polish and English and has a light and a dark theme.

The films are real and may be shown by anybody: open films made with Blender and classics that are out of copyright in the United States. The cinemas, prices and customers are sample data.

**Live demo:** [cinema.dawidolko.pl](https://cinema.dawidolko.pl) · **Version:** 2.0.0, see the [changelog](https://github.com/dawidolko/CinemaReserve-Project-Node-Angular/blob/main/CHANGELOG.md) · **Video of version 1:** [YouTube walkthrough](https://youtu.be/7ygXIAm0sFc)

## Features

- Programme for 14 days with filters by genre, format, language, age and time of day
- Seat map with aisles, VIP seats, seats for two and wheelchair places, and a proposal of the best seats
- Seats held on the server for 8 minutes; one seat can never be sold twice
- Normal, reduced, senior and family tickets, the bar and offers that change the price
- Ticket with a QR code, a calendar file and a page for printing; a return up to 60 minutes before the start
- Booking without an account, a cinema club with points and a list of films to see
- Events, coming films, an offers page and a page with the sources of every picture and clip
- Panel: income and occupancy, a planner that refuses overlaps, a seat map editor, films, cinemas, offers, bar, bookings, accounts and texts
- Sample data: 24 films, 5 cinemas with 17 halls, 12 users and a programme around today
- An accessibility panel on every page (text size, contrast, font, motion)

![Map of a hall with VIP seats, seats for two and wheelchair places, two chosen seats and the price beside it](https://raw.githubusercontent.com/dawidolko/CinemaReserve-Project-Node-Angular/main/docs/screenshots/seat-selection.webp)

![Timeline of one day in the panel with a lane for every hall](https://raw.githubusercontent.com/dawidolko/CinemaReserve-Project-Node-Angular/main/docs/screenshots/admin-planner.webp)

## Tech stack

| Part | Technology |
| --- | --- |
| Frontend | Angular ^20.3 (standalone components, signals, lazy routes), RxJS 7.8, TypeScript ~5.8, Tailwind CSS 3, uqr |
| Backend | Node.js, Express ^4.18, Sequelize ^6.35, mysql2 or sqlite3, express-rate-limit, jsonwebtoken, bcryptjs; nodemon for development |
| Database | MySQL 8.0, or SQLite without a server |
| Tests | Node test runner in both parts |
| Runtime | Docker Compose, Node 20 (images), Nginx |

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]

## Credits and license

Code: MIT, see [LICENSE](https://github.com/dawidolko/CinemaReserve-Project-Node-Angular/blob/main/LICENSE). Films, photographs and typefaces keep their own licences, listed in [CREDITS.md](https://github.com/dawidolko/CinemaReserve-Project-Node-Angular/blob/main/CREDITS.md) and on the page [Credits](https://cinema.dawidolko.pl/en/credits).
