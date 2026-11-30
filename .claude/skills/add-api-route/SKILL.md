---
name: add-api-route
description: Use when adding, changing or removing an HTTP endpoint in this Express API (a route handler in routes/*.js), for example "add DELETE /users/:id", "add a PATCH route", "add a new resource like /notes". Covers the store function, the route, the error format and the tests together. Not for changes that only touch tests, docs, config or CLAUDE.md.
---

# Adding or changing an API route

Every endpoint here is built the same way. Follow these steps in order.

## 1. Data access goes in the store first
- Add or change a function in `db/store.js` and export it. Routes never touch the `users` array (or any data) directly.
- Return the item, or `undefined` / `false` when it isn't found, so the route decides the status code.

## 2. The route
- Existing resource: add the handler to its file in `routes/`. New resource: new file `routes/<resource>.js` plus one `app.use("/<resource>", ...)` line in `server.js`. Never put a new resource inside an existing route file.
- Convert ids with `Number(req.params.id)` before calling the store.
- Validate the body before calling the store. Bad or missing input: `400`. Unknown id: `404`.
- Errors are always JSON with one key: `res.status(400).json({ error: "name and email are required" })`, `res.status(404).json({ error: "User not found" })`. No plain-text errors, no extra fields.
- Success: `res.json(item)` for reads and updates, `res.status(201).json(item)` for creates, `res.status(204).end()` for deletes.
- Comment above each handler in the existing style: `// METHOD /path — what it does`.

## 3. Tests
- Add tests in `tests/` with `node:test`, `node:assert` and `supertest` against `require("../server")`. No Jest or Mocha.
- Cover at least: the happy path, the 404 path, and the 400 path for bad input.
- The store is shared by every test in the same file: create the data a test needs inside that test, and assert on what it created, never on fixed counts or ids like `/users/1`.

## 4. Check
- `npm test` and `npm run lint` must both pass before you call it done. CI runs lint first, then tests.
