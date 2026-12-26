# Getting Started

## Prerequisites

- Docker with Docker Compose (recommended)
- Without Docker: Node.js (README: 18 or newer; the Docker images use Node 20) and MySQL 8

## Run with Docker

```bash
git clone https://github.com/dawidolko/CinemaReserve-Project-Node-Angular.git
cd CinemaReserve-Project-Node-Angular
docker compose -f .tools/docker/docker-compose.yml up --build
```

| Service | URL |
| --- | --- |
| App (Nginx) | http://localhost |
| API | http://localhost:3000 (only on this computer) |
| MySQL | localhost:3307 |

On the first start the backend writes the sample data into the empty database; a restart keeps your data. Seed accounts (admin and user) are listed in the README's "Seed Accounts" table and created in [`backend/src/seeders/seed.js`](https://github.com/dawidolko/CinemaReserve-Project-Node-Angular/blob/main/backend/src/seeders/seed.js). More in [`.tools/docker/README.md`](https://github.com/dawidolko/CinemaReserve-Project-Node-Angular/blob/main/.tools/docker/README.md).

## Run without Docker

Create a MySQL database and export the backend variables in your shell (the backend does not load a `.env` file, see [[FAQ]]):

```bash
export DB_HOST=127.0.0.1 DB_PORT=3306 DB_NAME=cinema_reserve DB_USER=... DB_PASSWORD=... JWT_SECRET=... PORT=3000

cd backend
npm install
npm run seed        # deletes what is there and writes the sample data
npm start           # http://localhost:3000
```

```bash
cd frontend
npm install
npx ng serve        # http://localhost:4200
```

The Angular services call relative `/api/...` URLs, so `ng serve` needs a proxy to port 3000 (see [[FAQ]]).

Without MySQL set `DB_DIALECT=sqlite` and `DB_STORAGE=<file>`; the database is then one file.

## From version 1

Make a copy of the database, then start the new version: the server adds the missing tables and columns itself, or run `npm run migrate` in `backend/`. Films, halls, showings, accounts and reservations stay. The README describes what to fill in afterwards in the panel.

## Scripts

Backend (`backend/package.json`):

| Command | Script |
| --- | --- |
| `npm start` | `node src/server.js` |
| `npm run dev` | `nodemon src/server.js` |
| `npm run seed` | `node src/seeders/seed.js` |
| `npm run migrate` | `node src/migrate.js` |
| `npm test` | `node --test test/*.test.js` (SQLite, nothing to start) |

Frontend (`frontend/package.json`):

| Command | Script |
| --- | --- |
| `npm start` | `ng serve` |
| `npm run build` | `ng build` |
| `npm run watch` | `ng build --watch --configuration development` |
| `npm test` | `node --test test/*.test.mjs` (the two dictionaries) |
