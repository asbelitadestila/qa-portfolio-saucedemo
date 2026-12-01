# API Testing — Restful-Booker

Automated API tests for [Restful-Booker](https://restful-booker.herokuapp.com), a public practice API, built in **Postman** and run in CI with **Newman + GitHub Actions**.

## What is covered
| ID | Request | Story | Checks |
|---|---|---|---|
| API-HLTH-01 | `GET /ping` | – | 201 (API is up) |
| API-AUTH-01 | `POST /auth` (valid) | US-10 | 200, token returned and saved |
| API-AUTH-02 | `POST /auth` (invalid) | US-10 | No token, reason = "Bad credentials" |
| API-CRUD-01 | `POST /booking` | US-11 | 200, numeric `bookingid`, body echoed correctly |
| API-CRUD-02 | `GET /booking/:id` | US-11 | 200, **JSON schema**, values match |
| API-CRUD-03 | `GET /booking?firstname&lastname` | US-11 | New ID is in the filtered list |
| API-CRUD-04 | `PUT /booking/:id` + token | US-11 | 200, every field replaced |
| API-CRUD-05 | `PATCH /booking/:id` + token | US-11 | 200, only the patched field changed |
| API-CRUD-06 | `DELETE /booking/:id` + token | US-11 | 201 (documented success code) |
| API-CRUD-07 | `GET` deleted booking | US-11 | 404 |
| API-NEG-01 | `PUT` without token | US-12 | 403 |
| API-NEG-02 | `DELETE` without token | US-12 | 403 |
| API-NEG-03 | `GET` non-existent ID | US-12 | 404 |
| API-NEG-04 | `POST` without `firstname` | US-12 | Rejected with 4xx |

Every request also checks **response time < 5000 ms** (collection-level test).

## Techniques used
- **Environment variables** (`baseUrl`, credentials, `token`, `bookingId`) — no hard-coded values in requests.
- **Request chaining** — the token from `/auth` and the ID from `POST /booking` feed the next requests.
- **Dynamic test data** — the pre-request script generates a unique name and price per run, so tests never depend on shared data.
- **JSON schema validation** with `pm.response.to.have.jsonSchema`.
- **Positive and negative** cases, including authorisation (403) and not-found (404).
- **CI** — GitHub Actions runs the suite on every push, weekly, and on demand, and publishes HTML + JUnit reports.

## Run it yourself
**Postman:** Import both JSON files → select the *Restful-Booker (public demo)* environment → right-click the collection → **Run collection** (keep the folder order 01 → 02 → 03).

**Newman (command line):**
```bash
npm install -g newman newman-reporter-htmlextra
cd 04-api-testing
newman run restful-booker.postman_collection.json \
  -e restful-booker.postman_environment.json \
  -r cli,htmlextra --reporter-htmlextra-export reports/api-test-report.html
```

## Known issues
Requests that expose a confirmed bug (logged in Jira) are moved to a `99 Known Issues` folder. CI still runs them and publishes a separate report, but they do not fail the build. See the main README for the bug list.

> The credentials in the environment file (`admin` / `password123`) are the public demo credentials published by Restful-Booker.
