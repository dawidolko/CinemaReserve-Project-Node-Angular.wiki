# FAQ

### Do my reservations survive a restart of Docker?

Yes, since version 2.0.0. The sample data is written only into an empty database. `npm run seed` run by hand still deletes what is there.

### I put my settings in a `.env` file, but the backend ignores them.

`dotenv` is listed in `backend/package.json`, but nothing calls `require('dotenv').config()`. Export the variables in your shell or pass them through Docker. Without `JWT_SECRET`, login and protected routes fail.

### `ng serve` runs, but the app cannot load movies.

The Angular services use relative URLs such as `/api/movies`, and `angular.json` has no proxy configuration. Add a `proxy.conf.json` that forwards `/api` to `http://localhost:3000` and pass it to `ng serve --proxy-config`, or use the Docker stack, where Nginx does the forwarding.

### Can two people book the same seat?

No. The seats are taken inside one transaction that locks the showing, and a unique key in the database refuses a second row. In version 1 two simultaneous requests could both succeed.

### Where did `/api/reservations` go?

`/api/bookings` takes its place since version 2.0.0: a booking holds the seats first and is paid in a second step. See [[Architecture]].

### Is the payment real?

No. The step is marked as a demo and asks for no card.

### Which Angular version is it?

`frontend/package.json` uses Angular ^20.3 and TypeScript ~5.8.

### Port 80 is busy.

The frontend container binds host port 80. Change `"80:80"` in `.tools/docker/docker-compose.yml`. The API uses 3000 and MySQL 3307.

### What do the tests cover?

`npm test` in `backend/` covers prices, held seats, double booking, the migration, the panel and the rules of the demo on SQLite. In `frontend/` it checks that the Polish and English dictionaries have the same keys.
