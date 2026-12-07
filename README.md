# Restful Booker API Tests (Postman)

A Postman collection that tests the [Restful Booker](https://restful-booker.herokuapp.com) practice API end to end, with an environment file, chained requests and a Newman runner.

The collection covers the whole booking lifecycle (create, read, update, patch, delete), the authentication endpoint, listing and filtering, JSON schema validation, and negative cases. Requests pass the auth token and the booking id to each other through collection variables, so the suite runs in order without manual setup.

## What is covered

| Folder | Request | What it checks |
| --- | --- | --- |
| 1. Health | `GET /ping` | 201 from the health endpoint, response under 3 s |
| 2. Authentication | `POST /auth` | 200 and a non-empty token, token saved for later requests |
| 2. Authentication | `POST /auth` (wrong password) | 200 with `reason: Bad credentials` and no token |
| 3. Booking lifecycle | `POST /booking` | 200, response matches the booking JSON schema, echoes the sent details, id saved |
| 3. Booking lifecycle | `GET /booking/{id}` | 200, the stored booking comes back with all expected keys |
| 3. Booking lifecycle | `PUT /booking/{id}` | 200, the whole booking is replaced (authenticated) |
| 3. Booking lifecycle | `PATCH /booking/{id}` | 200, only the patched field changes (authenticated) |
| 3. Booking lifecycle | `DELETE /booking/{id}` | 201 (authenticated) |
| 3. Booking lifecycle | `GET /booking/{id}` after delete | 404 |
| 4. Listing and filtering | `GET /booking` | 200, non-empty array of `{bookingid}` |
| 4. Listing and filtering | `GET /booking?firstname=&lastname=` | 200, filter applied |
| 5. Negative cases | `GET /booking/99999999` | 404 for an id that does not exist |
| 5. Negative cases | `PUT /booking/{id}` without token | 403 |
| 5. Negative cases | `DELETE /booking/{id}` without token | 403 |
| 5. Negative cases | `POST /booking` with a missing field | 500 - see the note below |
| 5. Negative cases | `DELETE /booking/{id}` (cleanup) | 201, removes the booking the negative checks created |

## Structure

```
restful-booker.postman_collection.json   the tests, grouped into 5 folders
restful-booker.postman_environment.json  baseUrl and the booking data used by the requests
docs/newman-report.json                  a full run, exported by Newman
```

Collection variables carry `token`, `bookingId` and `secondBookingId` between requests. The environment holds only `baseUrl` and the input data, so an empty environment value can never shadow a value a test just set.

## How to run

Requirements: Node.js 18+ and Newman.

```bash
npm install -g newman

newman run restful-booker.postman_collection.json \
  -e restful-booker.postman_environment.json
```

To write a report file as well:

```bash
newman run restful-booker.postman_collection.json \
  -e restful-booker.postman_environment.json \
  --reporters cli,json --reporter-json-export docs/newman-report.json
```

The same collection can be imported into Postman and run with the Collection Runner, selecting the environment from this repository.

## Result of the last run

```
requests: 17    assertions: 30    failed: 0    duration: ~2.1 s
```

## Notes on the API's current behaviour

Two things the API does today that a tester should know about. The tests record what the API actually returns instead of what it should return, and the comments in the scripts say so.

- `POST /booking` answers **200**, not the 201 the documentation implies.
- `POST /booking` with a required field missing answers **500 Internal Server Error**. A 400 with a validation message would be the expected behaviour, so this is a defect worth raising with the team.

The collection creates its own bookings and deletes them at the end, so it can be run repeatedly against the public practice instance.
