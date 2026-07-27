# API Reference

Base URL (local): `http://127.0.0.1:5000`

All request/response bodies are JSON unless noted otherwise.

---

## Health Check

### `GET /`
Returns a plain-text confirmation that the server is running.

**Response**
```
Smart Career Advisor Backend Running!
```

---

## Career Endpoints

### `GET /api/career`
Returns career data loaded from `server/career_data.json`.

### `GET /student/careers`
Returns all careers stored in the database.

**Response**
```json
[
  { "id": 1, "branch": "CSE", "career": "Software Engineer", "skills": "Java, Python, AI" }
]
```

---

## Job Endpoints

### `POST /student/jobs`
Returns jobs whose required skills overlap with the given skill list.

**Request Body**
```json
{ "skills": ["Python", "SQL"] }
```

**Response**
```json
[
  { "company": "TCS", "role": "Software Engineer", "location": "Bengaluru", "vacancies": 5 }
]
```

### `GET /api/jobs/local`
Returns locally stored job listings from SQLite.

### `POST /api/jobs/live`
Fetches live job listings from an external job search provider.

**Request Body**
```json
{ "skill": "python", "location": "bengaluru" }
```

Requires the `RAPIDAPI_KEY` environment variable to be set — see [Environment Variables](../README.md#environment-variables). Without it, requests to this route will fail with an authentication error from the external provider.

### `POST /api/admin/add_job`
Adds a job listing directly to the local SQLite store (no auth check on this particular route — see Security notes).

**Request Body**
```json
{ "title": "Backend Developer", "company": "Acme", "description": "...", "skills": "Python,Flask" }
```

---

## Feedback Endpoint

### `POST /api/feedback`
Submits user feedback.

**Request Body**
```json
{ "name": "Jane Doe", "email": "jane@example.com", "message": "Great tool!" }
```

**Response**
```json
{ "message": "Feedback submitted successfully!" }
```

---

## Admin Endpoints

All routes below (except `/admin/init` and `/admin/login`) require an `X-Admin-Token` header obtained from `/admin/login`.

### `POST /admin/init`
Creates the default admin account. Intended for first-time local setup only.

**Request Body**
```json
{ "username": "admin", "password": "your-password" }
```

### `POST /admin/login`
Authenticates an admin and returns a session token.

**Request Body**
```json
{ "username": "admin", "password": "your-password" }
```

**Response**
```json
{ "token": "a1b2c3d4..." }
```

### `POST /admin/careers`
Adds a new career. Requires `X-Admin-Token` header.

### `GET /admin/careers`
Lists all careers. Requires `X-Admin-Token` header.

### `POST /admin/jobs`
Adds a new job. Requires `X-Admin-Token` header.

### `GET /admin/jobs`
Lists all jobs. Requires `X-Admin-Token` header.

---

## Error Format

Most error responses follow this shape:

```json
{ "error": "Description of what went wrong" }
```
