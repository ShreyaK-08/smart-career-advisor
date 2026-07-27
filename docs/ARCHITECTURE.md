# Architecture

## Overview

Smart Career Advisor is a two-tier application: a static client and a Flask REST API, communicating over HTTP/JSON. There is no server-side rendering — the client is entirely responsible for presentation.

```mermaid
flowchart TD
    subgraph Client [Client - Static Files]
        A[index.html]
        B[script.js]
        C[style.css]
        D[data/careers.json]
        E[data/jobs.json]
    end

    subgraph Server [Flask API]
        F[app.py<br/>entry point]
        G[career_routes.py]
        H[student_routes.py]
        I[job_routes.py]
        J[feedback_routes.py]
        K[admin_routes.py]
        L[models.py<br/>SQLAlchemy models]
    end

    subgraph DB [Persistence]
        M[(SQLite<br/>career_advisor.db)]
    end

    A --> B
    B -- fetch/XHR --> F
    F --> G & H & I & J & K
    G & H & I & J & K --> L
    L --> M
```

## Design Decisions

### Why Flask Blueprints?
Each domain concern (careers, students, jobs, feedback, admin) is isolated into its own Blueprint. This keeps `app.py` as a thin composition root and makes each route module independently testable.

### Why SQLite?
The project ships with SQLite for zero-configuration local development. Because access goes through SQLAlchemy, swapping in PostgreSQL or MySQL only requires changing `SQLALCHEMY_DATABASE_URI` in `server/app.py` — no route or model code changes are needed.

### Why a vanilla JS client?
The frontend intentionally avoids a build step (no React/Vue/webpack) so the entire client can be understood by reading three files, and can be deployed to any static host without a build pipeline.

### Data flow
1. The client reads static seed data (`careers.json`, `jobs.json`) for the initial questionnaire options.
2. On submission, the client calls the Flask API, which queries SQLite for matching careers/jobs.
3. Results are rendered client-side without a page reload.

## Request Lifecycle (Find a Career)

```mermaid
sequenceDiagram
    participant U as User
    participant C as Client (script.js)
    participant A as Flask API
    participant DB as SQLite

    U->>C: Submits career questionnaire
    C->>A: POST /student/jobs
    A->>DB: Query matching careers/jobs
    DB-->>A: Result rows
    A-->>C: JSON response
    C-->>U: Renders matching job cards
```

## Future Considerations

- Introduce a service layer between routes and models as business logic grows
- Add request validation (e.g. Marshmallow/Pydantic) at the API boundary
- Consider a lightweight frontend framework only if UI state management becomes complex
