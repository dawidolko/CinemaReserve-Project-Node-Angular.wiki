# FAQ

### All my reservations disappeared after restarting Docker.

The backend container command is `npm run seed && npm start`, and `seed.js` calls `sequelize.sync({ force: true })`, which drops and recreates every table. Each container restart (and `restart: always` restarts it after a crash or reboot) resets the database to the seed data. Change the command to `npm start` after the first run if you want to keep data.

### I put my settings in a `.env` file, but the backend ignores them.

`dotenv` is listed in `backend/package.json`, but nothing calls `require('dotenv').config()`. Export the variables in your shell or pass them through Docker. Without `JWT_SECRET`, login and protected routes fail.

### `ng serve` runs, but the app cannot load movies.

The Angular services use relative URLs such as `/api/movies`, and `angular.json` has no proxy configuration. Add a `proxy.conf.json` that forwards `/api` to `http://localhost:3000` and pass it to `ng serve --proxy-config`, or use the Docker stack, where Nginx does the forwarding.

### Can two people book the same seat?

The API does not check it. `POST /api/reservations` creates one row per seat without looking for an existing active reservation, and the model has no unique index. The seat map shows taken seats, so the UI prevents it in normal use, but simultaneous requests can both succeed.

### The README endpoint table differs from the code.

In the code, cancelling is `PATCH /api/reservations/:id/cancel` (not `PUT`), `GET /api/halls` requires an admin token, and there are extra routes: `PUT /api/screenings/:id`, `GET /api/auth/me` and `PUT /api/auth/profile`. See [[Architecture]].

### Which Angular version is it?

`frontend/package.json` uses Angular ^20.3 and TypeScript ~5.8. The README badge says Angular 19 and TypeScript 5.7.

### Port 80 is busy.

The frontend container binds host port 80. Change `"80:80"` in `.tools/docker/docker-compose.yml`. The API uses 3000 and MySQL 3307.

### `npm test` in the frontend finds nothing.

Karma and Jasmine are configured, but there are no `*.spec.ts` files in `frontend/src`.
