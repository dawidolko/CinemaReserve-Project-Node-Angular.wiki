# Deployment

## The public demo

[cinema.dawidolko.pl](https://cinema.dawidolko.pl) runs from the folder [`deploy/`](https://github.com/dawidolko/CinemaReserve-Project-Node-Angular/tree/main/deploy): one Node process of at most 160 MB that serves the API and the built app, with one SQLite file in memory. It is built from the seeder at every start and starts again every night at 02:00 UTC. `release.sh` builds a commit, starts it, checks two pages and goes back when they do not answer. The steps are in [`deploy/README.md`](https://github.com/dawidolko/CinemaReserve-Project-Node-Angular/blob/main/deploy/README.md).

One button signs in as a sample customer, a second one opens the panel for looking. Registration and every change in the panel are refused by the server, and no text of a visitor is stored.

There is no CI workflow in the repository.

## Docker Compose

[`.tools/docker/docker-compose.yml`](https://github.com/dawidolko/CinemaReserve-Project-Node-Angular/blob/main/.tools/docker/docker-compose.yml) (project `cinemareserve-project`):

| Service | Image / build | Host port | Notes |
| --- | --- | --- | --- |
| `db` | mysql:8.0 | 3307 | database `cinema_reserve`, health check |
| `backend` | `Dockerfile.backend` (node:20-alpine) | 3000, only on this computer | fills an empty database, then `npm start` |
| `frontend` | `Dockerfile.frontend`: node:20-alpine build (`ng build --configuration=production`), nginx:alpine runtime | 80 | serves `dist/frontend/browser`, proxies `/api/` to `backend:3000` |

All services use `restart: always`.

## Environment variables

Backend (read with `process.env`):

| Name | Purpose |
| --- | --- |
| `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` | MySQL connection (`config/database.js`, with local defaults) |
| `JWT_SECRET` | Signs and verifies tokens; no default, must be set |
| `PORT` | API port (default 3000) |
| `DB_DIALECT`, `DB_STORAGE` | `sqlite` and a file instead of MySQL |
| `TRUST_PROXY` | Which proxy may name the address of the visitor |
| `STATIC_DIR`, `SITE_URL` | Folder of the built pages and the public address, when Express serves them |
| `DEMO_MODE`, `DEMO_INDEX`, `DEMO_ADMIN_PASSWORD` | The public demo |

MySQL container: `MYSQL_ROOT_PASSWORD`, `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD`. The compose file sets demo values for all of these; change them, especially `JWT_SECRET`, before exposing the stack anywhere.
