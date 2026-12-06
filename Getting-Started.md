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
| API | http://localhost:3000 |
| MySQL | localhost:3307 |

The backend container runs `npm run seed && npm start`. Seed accounts (admin and user) are listed in the README's "Seed Accounts" table and created in [`backend/src/seeders/seed.js`](https://github.com/dawidolko/CinemaReserve-Project-Node-Angular/blob/main/backend/src/seeders/seed.js). More in [`.tools/docker/README.md`](https://github.com/dawidolko/CinemaReserve-Project-Node-Angular/blob/main/.tools/docker/README.md).

## Run without Docker

Create a MySQL database and export the backend variables in your shell (the backend does not load a `.env` file, see [[FAQ]]):

```bash
export DB_HOST=127.0.0.1 DB_PORT=3306 DB_NAME=cinema_reserve DB_USER=... DB_PASSWORD=... JWT_SECRET=... PORT=3000

cd backend
npm install
npm run seed        # drops and recreates all tables, then fills them
npm start           # http://localhost:3000
```

```bash
cd frontend
npm install
npx ng serve        # http://localhost:4200
```

The Angular services call relative `/api/...` URLs, so `ng serve` needs a proxy to port 3000 (see [[FAQ]]).

## Scripts

Backend (`backend/package.json`):

| Command | Script |
| --- | --- |
| `npm start` | `node src/server.js` |
| `npm run dev` | `nodemon src/server.js` |
| `npm run seed` | `node src/seeders/seed.js` |

Frontend (`frontend/package.json`):

| Command | Script |
| --- | --- |
| `npm start` | `ng serve` |
| `npm run build` | `ng build` |
| `npm run watch` | `ng build --watch --configuration development` |
| `npm test` | `ng test` (Karma) |
