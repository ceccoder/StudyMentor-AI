# StudyMentor AI

A full-stack AI-powered study planner and tutoring platform built with **FastAPI**, **Async SQLAlchemy**, **Alembic**, and **Groq / OpenAI** LLM integration. It generates personalized daily study plans, topic explanations, adaptive quizzes, and real-time mentor chat, with automatic offline fallback when running without an API key or active backend.

---

## Problem Statement

Students preparing across multiple subjects (Grades 9–12 and Engineering curricula) often struggle to turn syllabus requirements and weak areas into a structured daily schedule, track mastery over time, and get immediate practice quizzes tailored to their current level.

## Solution

StudyMentor AI combines a structured backend data model (study profiles, per-subject mastery, study plan blocks, quiz attempts, and streaks) with a resilient LLM service (`backend/app/services/ai_service.py`) that:

- Uses **Groq** (`llama-3.3-70b-versatile` with automatic fallback to `llama-3.1-8b-instant`) as the primary fast/free-tier provider via the OpenAI-compatible SDK.
- Optionally supports **OpenAI** (`gpt-4o-mini`) when `OPENAI_API_KEY` is configured.
- Gracefully degrades to an **offline pedagogy fallback** (plus frontend `localStorage` hybrid mode) when no LLM API key is set.

---

## Features

- **Authentication:** JWT-based registration, login, token refresh, and logout (`/api/auth/*`) with `httpOnly` cookie support.
- **Study Profiles & Curriculum Support:** Covers Classes 9–12 and streams including Science, Commerce, Arts, General, and **Engineering** (22 engineering subjects).
- **AI Study Planner:** Generates daily time-blocked study plans weighted toward weak subjects (`/api/plan/generate`).
- **AI Quizzes & Explanations:** Multi-difficulty (`easy`, `medium`, `hard`) quiz generation with attempt history, topic explanations, and practice sprints.
- **Real-Time AI Mentor Chat:** WebSocket endpoint (`WS /api/ws/chat`) and REST chat endpoint (`/api/ai/chat`).
- **Progress & Streak Tracking:** Per-subject mastery percentages, weak-subject alerts, and daily study streaks.
- **Database Migrations & CI:** Async SQLAlchemy with Alembic migrations (`backend/alembic/`), Docker Compose setup, Render blueprint (`render.yaml`), and GitHub Actions CI.

---

## Technology Stack

| Layer | Technologies |
|---|---|
| **Backend** | Python 3.11+, FastAPI, Async SQLAlchemy, Alembic, Pydantic, PyJWT, WebSockets, Pytest |
| **AI Providers** | Groq API (`llama-3.3-70b-versatile` / `llama-3.1-8b-instant`), OpenAI API (`gpt-4o-mini`), offline fallback |
| **Database** | PostgreSQL (`asyncpg`) in production; SQLite (`aiosqlite`) for testing/local |
| **Frontend** | HTML5, CSS3, Vanilla JavaScript (served by FastAPI or static host) |
| **DevOps & CI** | Docker, Docker Compose, Render (`render.yaml`), GitHub Actions, pre-commit |

---

## Architecture

```mermaid
flowchart TD
    UI["Frontend (index.html, planning.html, dashboard.html, script.js)"] -->|REST & WebSocket| API["FastAPI Backend (backend/app/main.py)"]
    API --> Auth["JWT Auth & Dependencies"]
    API --> DB["Async SQLAlchemy + Alembic (PostgreSQL)"]
    API --> AI["AIService (backend/app/services/ai_service.py)"]
    AI -->|Primary| Groq["Groq API (llama-3.3-70b-versatile -> llama-3.1-8b-instant)"]
    AI -->|Optional| OpenAI["OpenAI API (gpt-4o-mini)"]
    AI -->|Fallback| Offline["Offline Pedagogy Fallback"]
```

---

## Project Structure

```text
StudyMentor-AI/
├── .github/workflows/ci.yml          # Automated backend CI workflow
├── backend/
│   ├── alembic/                      # Database migration scripts
│   ├── app/
│   │   ├── api/routes/               # auth, study, quiz, ai, websocket routers
│   │   ├── core/                     # config, security, dependencies
│   │   ├── db/session.py             # Async SQLAlchemy session setup
│   │   ├── models/models.py          # ORM models
│   │   ├── schemas/schemas.py        # Pydantic schemas
│   │   ├── services/ai_service.py    # Groq / OpenAI / offline LLM orchestration
│   │   └── main.py                   # FastAPI entrypoint (API + static frontend)
│   ├── tests/
│   │   ├── conftest.py
│   │   ├── test_auth.py
│   │   └── test_study.py
│   ├── .env.example
│   ├── Dockerfile
│   ├── alembic.ini
│   ├── pyproject.toml
│   └── requirements.txt
├── index.html                        # Landing page
├── planning.html                     # Study profile onboarding & auth modal
├── dashboard.html                    # Main dashboard & AI chat
├── style.css
├── script.js
├── docker-compose.yml
├── Makefile
├── render.yaml                       # Render.com deployment blueprint
├── LICENSE
└── README.md
```

---

## Installation

### Option 1: Docker Compose

```bash
git clone https://github.com/ceccoder/StudyMentor-AI.git
cd StudyMentor-AI
cp backend/.env.example backend/.env
# Add GROQ_API_KEY (or OPENAI_API_KEY) and a secure SECRET_KEY to backend/.env
docker compose up -d
```

Application and Swagger API docs will be available at `http://localhost:8000` and `http://localhost:8000/docs`.

### Option 2: Local Development

```bash
cd StudyMentor-AI/backend
python -m venv venv
# Windows: .\venv\Scripts\activate
# Linux/macOS: source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
alembic upgrade head
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

---

## Configuration

Copy `backend/.env.example` to `backend/.env` and configure:

| Variable | Required | Description |
|---|---|---|
| `DATABASE_URL` | Yes | PostgreSQL async connection string (`postgresql+asyncpg://...`) |
| `SECRET_KEY` | Yes | JWT signing secret (32+ random characters) |
| `GROQ_API_KEY` | Recommended | Free-tier Groq API key (`llama-3.3-70b-versatile`) |
| `OPENAI_API_KEY` | Optional | OpenAI API key (`gpt-4o-mini`) if using OpenAI instead of Groq |
| `ENVIRONMENT` | No | `development` or `production` |
| `DEBUG` | No | `true` or `false` |
| `CORS_ORIGINS` | No | JSON list of allowed CORS origins |

---

## Usage & API Overview

- **Auth:** `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me`, `POST /api/auth/refresh`, `POST /api/auth/logout`
- **Profile & Progress:** `POST/GET/PUT/DELETE /api/profile`, `GET/PUT /api/progress/{subject}`
- **Plans & Quizzes:** `POST /api/plan/generate`, `GET /api/plan/today`, `POST /api/quiz/generate`, `POST /api/quiz/{id}/attempt`
- **WebSocket Chat:** `WS /api/ws/chat?token=<access_token>`

### Running Tests

```bash
cd backend
python -m pytest tests/ -v
```

---

## Deployment

A Render.com blueprint is provided in `render.yaml`, defining the FastAPI backend (`studymentor-api`), managed PostgreSQL database (`studymentor-db`), and static frontend service (`studymentor-frontend`).

---

## Current Project Status

- **Implemented:** Full FastAPI backend with JWT auth, Alembic migrations, Groq/OpenAI/offline AI service, WebSocket chat, vanilla JS frontend, Docker Compose setup, and GitHub Actions CI.
- **Deployment:** Configured via `render.yaml` (requires setting `GROQ_API_KEY` in the Render dashboard for live LLM responses).

---

## Future Improvements

- Migrate the vanilla HTML/CSS/JS frontend into a dedicated `frontend/` module with a component framework once Render static paths are updated.
- Add end-to-end tests covering WebSocket chat streaming and quiz scoring.
- Add dashboard screenshots and a live hosted demo link.

---

## Contributing

Fork the repository, create a feature branch, add tests for new functionality, ensure `pytest` passes in `backend/`, and open a pull request.

---

## License

This project is licensed under the [MIT License](LICENSE).
