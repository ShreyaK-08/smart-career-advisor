# Security Policy

## Supported Versions

| Version | Supported |
|---|---|
| main (latest) | ✅ |

## Reporting a Vulnerability

If you discover a security vulnerability in this project, please **do not** open a public issue.

Instead, report it privately:

1. Open a [private security advisory](../../security/advisories/new) on GitHub, **or**
2. Contact the maintainer directly with details of the issue.

Please include:
- A description of the vulnerability and its potential impact
- Steps to reproduce
- Any relevant logs, screenshots, or proof-of-concept code

We aim to acknowledge reports within a few days and will keep you informed as the issue is investigated and resolved.

## Known Security Considerations

- **Admin credentials**: `server/database.py` seeds a default admin account for local development. **Change the default password before deploying publicly.**
- **No secrets in source control**: this repository ships with `server/.env.example` only. Never commit a real `.env` file, API keys, or database dumps containing user data.
- **SQLite database**: the `.db` file is generated at runtime and excluded via `.gitignore`. Do not commit database files, as they may contain user feedback (names/emails) or credentials.
- **CORS**: the API currently allows cross-origin requests via `flask-cors` with default settings. Restrict this to trusted origins before deploying to production.

## Disclosure Policy

We follow responsible disclosure practices. Please allow reasonable time for a fix to be released before publicly disclosing any vulnerability.
