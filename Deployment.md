# Deployment

There is no CI workflow or hosting config in the repository (`.github/` holds only `FUNDING.yml`). The stack runs locally with Docker Compose; it is shown in a [video demo on YouTube](https://youtu.be/7ygXIAm0sFc).

## Docker Compose

[`.tools/docker/docker-compose.yml`](https://github.com/dawidolko/CinemaReserve-Project-Node-Angular/blob/main/.tools/docker/docker-compose.yml) (project `cinemareserve-project`):

| Service | Image / build | Host port | Notes |
| --- | --- | --- | --- |
| `db` | mysql:8.0 | 3307 | database `cinema_reserve`, health check |
| `backend` | `Dockerfile.backend` (node:20-alpine) | 3000 | runs `npm run seed && npm start` |
| `frontend` | `Dockerfile.frontend`: node:20-alpine build (`ng build --configuration=production`), nginx:alpine runtime | 80 | serves `dist/frontend/browser`, proxies `/api/` to `backend:3000` |

All services use `restart: always`.

## Environment variables

Backend (read with `process.env`):

| Name | Purpose |
| --- | --- |
| `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` | MySQL connection (`config/database.js`, with local defaults) |
| `JWT_SECRET` | Signs and verifies tokens; no default, must be set |
| `PORT` | API port (default 3000) |

MySQL container: `MYSQL_ROOT_PASSWORD`, `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD`. The compose file sets demo values for all of these; change them, especially `JWT_SECRET`, before exposing the stack anywhere.
