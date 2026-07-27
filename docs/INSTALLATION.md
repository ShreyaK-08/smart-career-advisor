# Installation Guide

## Prerequisites

- [Python 3.8+](https://www.python.org/downloads/)
- pip (bundled with Python)
- A modern web browser
- (Optional) [VS Code Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) or any static file server

## 1. Clone the Repository

```bash
git clone https://github.com/<your-username>/smart_career_advisor.git
cd smart_career_advisor
```

## 2. Set Up the Server

```bash
cd server
python -m venv .venv
```

Activate the virtual environment:

```bash
# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

(Optional) Create your own environment file:

```bash
cp .env.example .env
```

## 3. Set Up the Client

No installation step is required — the client is static HTML/CSS/JS. See [Running the Project](../README.md#running-the-project) to serve it.

## 4. Verify the Installation

Start the server:

```bash
python app.py
```

You should see Flask start on `http://127.0.0.1:5000` and the message `Smart Career Advisor Backend Running!` when you visit that URL in a browser.

Then open `client/index.html` (directly or via a static server) and confirm the Home page loads.

## Troubleshooting

See [README.md → Known Limitations](../README.md#known-limitations) for documented gaps and setup-relevant caveats.
