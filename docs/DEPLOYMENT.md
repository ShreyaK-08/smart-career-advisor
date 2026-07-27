# Deployment Guide

This project has no vendor lock-in — the server is a standard Flask app, and the client is static files. Deploy each piece independently or together.

## Before You Deploy

- [ ] Set `RAPIDAPI_KEY` in your production environment (see [Environment Variables](../README.md#environment-variables)) — `POST /api/jobs/live` will fail without it
- [ ] Change the default admin credentials seeded by `/admin/init`
- [ ] Set `debug=False` in `server/app.py` for production (`app.run(debug=True)` should not be used in production)
- [ ] Point `SQLALCHEMY_DATABASE_URI` at a production-grade database if you expect concurrent users (SQLite is fine for demos/small deployments)
- [ ] Restrict CORS to your actual frontend origin instead of the default open policy

## Deploying the Server (Flask API)

Any WSGI-compatible host works. Common options:

**Render / Railway / Fly.io**
1. Push this repository to GitHub
2. Create a new Web Service pointing at `server/`
3. Build command: `pip install -r requirements.txt`
4. Start command: `gunicorn app:app` (add `gunicorn` to `requirements.txt` for production)

**Docker (example)**
```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY server/ .
RUN pip install -r requirements.txt gunicorn
CMD ["gunicorn", "-b", "0.0.0.0:5000", "app:app"]
```

## Deploying the Client (Static Site)

Since `client/` has no build step, deploy it as-is to any static host:

- **GitHub Pages** — serve the `client/` folder directly
- **Netlify / Vercel** — set the publish directory to `client/`
- **Any CDN or object storage** (S3 + CloudFront, etc.)

Update the API base URL in `client/script.js` to point at your deployed server's URL.

## Environment Variables in Production

`RAPIDAPI_KEY` is read directly from the environment (`os.getenv`) — set it in your hosting platform's environment variable settings.

The following are not currently read by the codebase, but are recommended if you externalize further configuration before going live:

```env
ADMIN_DEFAULT_USERNAME=your_admin_username
ADMIN_DEFAULT_PASSWORD=your_strong_password
DATABASE_URL=your_production_database_url
```

Adding these requires a small, deliberate code change to read from `os.environ` in the relevant files — see [SECURITY.md](../SECURITY.md) for why this matters before this project is deployed publicly.
