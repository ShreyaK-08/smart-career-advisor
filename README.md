# Smart Career Advisor

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A web application that recommends career paths and matching job listings to students based on their academic branch, skills, and experience level. Built with a Flask REST API and a static HTML/CSS/JavaScript client.

## Table of Contents

- [Project Overview](#project-overview)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Architecture Overview](#architecture-overview)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Installation](#installation)
- [Configuration](#configuration)
- [Running the Project](#running-the-project)
- [Environment Variables](#environment-variables)
- [Usage](#usage)
- [Screenshots](#screenshots)
- [API Overview](#api-overview)
- [Known Limitations](#known-limitations)
- [Contributing](#contributing)
- [License](#license)
- [Author](#author)

## Project Overview

Smart Career Advisor takes a student's academic branch, interested skills, already-learned skills, and experience level, and matches that profile against a dataset of careers and job listings. The result is a set of recommended career paths and job postings, along with per-career details such as average salary, growth outlook, hiring companies, and where to learn the required skills.

The backend is a Flask application organized into blueprints (careers, students, jobs, feedback, admin), backed by SQLite via SQLAlchemy. The frontend has no build step — it is served as static files.

## Features

- Career discovery form (branch, interested skills, learned skills, experience level, optional role/location)
- Job matching based on the submitted profile
- Career insight pages (salary range, growth outlook, hiring companies, learning resources)
- Feedback submission endpoint
- Admin REST API for managing careers and job listings

## Technology Stack

**Client**: HTML5, CSS3, JavaScript (ES6)
**Server**: Python, Flask, Flask-CORS, Flask-Migrate
**Database**: SQLite via SQLAlchemy

## Architecture Overview

```mermaid
flowchart LR
    A[Client<br/>HTML/CSS/JS] -- REST/JSON --> B[Flask API<br/>server/app.py]
    B --> C[Career Routes]
    B --> D[Student Routes]
    B --> E[Job Routes]
    B --> F[Feedback Routes]
    B --> G[Admin Routes]
    C & D & E & F & G --> H[(SQLite)]
```

Each concern is implemented as a separate Flask blueprint. The client communicates with the API over plain HTTP/JSON; there is no server-side rendering.

Further detail: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)

## Project Structure

```
smart_career_advisor/
├── client/
│   ├── index.html
│   ├── script.js
│   ├── style.css
│   ├── background.png
│   └── data/
│       ├── careers.json
│       └── jobs.json
├── server/
│   ├── app.py
│   ├── models.py
│   ├── database.py
│   ├── admin_routes.py
│   ├── student_routes.py
│   ├── career_routes.py
│   ├── career_data.json
│   ├── job_routes.py
│   ├── feedback_routes.py
│   ├── reset_admin.py
│   ├── requirements.txt
│   └── .env.example
├── docs/
│   ├── ARCHITECTURE.md
│   ├── API.md
│   ├── INSTALLATION.md
│   └── DEPLOYMENT.md
├── screenshots/
├── .github/
├── .gitattributes
├── .gitignore
├── LICENSE
├── CHANGELOG.md
├── CODE_OF_CONDUCT.md
├── SECURITY.md
├── CONTRIBUTING.md
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.8+
- pip

### Clone

```bash
git clone https://github.com/<your-username>/smart_career_advisor.git
cd smart_career_advisor
```

## Installation

```bash
cd server
python -m venv .venv

# Windows
.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate

pip install -r requirements.txt
```

The client has no dependencies to install.

Full steps: [docs/INSTALLATION.md](docs/INSTALLATION.md)

## Configuration

The application reads one environment variable, `RAPIDAPI_KEY`, used by `POST /api/jobs/live` to call an external job search provider. Copy `server/.env.example` and set this value in your environment before running the server if you need that endpoint. All other routes work without it. Flask itself otherwise runs with default configuration; the remaining variables in `.env.example` are unused placeholders for future deployment configuration.

## Running the Project

**Server**
```bash
cd server
python app.py
```
Runs on `http://127.0.0.1:5000`. SQLite tables are created automatically on first run.

**Client**
Open `client/index.html` in a browser, or serve it with a static file server:
```
http://127.0.0.1:5500/client/index.html
```

## Environment Variables

```env
RAPIDAPI_KEY=your_rapidapi_key
FLASK_ENV=development
FLASK_DEBUG=1
PORT=5000
```

| Variable | Read by | Required |
|---|---|---|
| `RAPIDAPI_KEY` | `server/job_routes.py` (`POST /api/jobs/live`) | Only for that endpoint |
| `FLASK_ENV`, `FLASK_DEBUG`, `PORT` | Not currently read | No — placeholders for future use |

The server does not load `.env` files automatically (no `python-dotenv` dependency). Set `RAPIDAPI_KEY` directly in your shell or process environment before starting the server, e.g.:
```bash
export RAPIDAPI_KEY=your_rapidapi_key   # macOS/Linux
set RAPIDAPI_KEY=your_rapidapi_key      # Windows (cmd)
```

These are placeholders in `server/.env.example`; they are not currently read by the application.

## Usage

1. Open the client and go to **Find a Career**.
2. Select academic branch, interested skills, already-learned skills, experience level, and optionally a preferred role and location.
3. Submit the form to receive matching job roles.
4. View **Career Insights** for details on specific career paths.
5. Submit feedback via the **Feedback** page.

## Screenshots

| Home | About |
|---|---|
| ![Home](screenshots/home.jpg) | ![About](screenshots/about.jpg) |

| Career Prediction Form | Skills and Preferences |
|---|---|
| ![Prediction](screenshots/prediction.jpg) | ![Prediction Details](screenshots/prediction-details.jpg) |

| Matching Results | Career Insights |
|---|---|
| ![Results](screenshots/results.jpg) | ![Career Insights](screenshots/career-insights.jpg) |

| Feedback |
|---|
| ![Feedback](screenshots/feedback.jpg) |

## API Overview

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Health check |
| GET | `/api/career` | Fetch career data |
| GET | `/student/careers` | Fetch career list |
| POST | `/student/jobs` | Fetch matching jobs for a profile |
| GET | `/api/jobs/local` | Fetch locally stored job listings |
| POST | `/api/jobs/live` | Fetch job listings from an external provider |
| POST | `/api/admin/add_job` | Add a job listing directly to local storage |
| POST | `/api/feedback` | Submit feedback |
| POST | `/admin/login` | Admin authentication |
| GET/POST | `/admin/careers` | Manage career entries |
| GET/POST | `/admin/jobs` | Manage job entries |

Full reference, including request/response examples: [docs/API.md](docs/API.md)

## Known Limitations

- No automated test suite yet.
- No dedicated admin UI; admin functionality is API-only.
- `POST /api/jobs/live` depends on an external job search provider and requires a `RAPIDAPI_KEY` environment variable — see [Environment Variables](#environment-variables).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## License

MIT — see [LICENSE](LICENSE).

## Author

Shreya
