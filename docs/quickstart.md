---
title: Quick Start
---

# Quick Start

## Prerequisites

- Python **3.13+** with [uv](https://docs.astral.sh/uv/) and Docker + Docker Compose
- Flutter SDK (for frontend work)

## Backend

```sh
cd backend
uv sync --dev                     # install deps
uv run pytest -q                  # run tests
uv run uvicorn app.app:app --reload --port 8000
```

Requires a running MongoDB (`MONGODB_URI=mongodb://localhost:27017`); a fallback in-memory store is used when the DB is unavailable.

## Frontend

```sh
cd frontend/myapp
flutter pub get
flutter run -d chrome             # web dev build
```

Point `lib/config.dart` `AppConfig.apiBaseUrl` at the backend: `10.0.2.2` (Android emulator), `127.0.0.1` (iOS simulator), or your LAN IP (real devices).

## Make targets (repo root)

| Target | What it does |
|---|---|
| `make setup` | Install pip + backend deps |
| `make dev` | `docker-compose up --build` (MongoDB + backend + Flutter web) |
| `make up` / `make down` | Start / stop compose stack |
| `make backend-test` | `pytest` in `backend/` |
| `make frontend-test` | `flutter pub get && flutter test` |
| `make test` | backend + frontend tests |
| `make build-front` | `flutter build web` |
| `make build-back` | `docker build backend/` |
| `make lint` | `ruff` in `backend/` |

## First success

1. `make dev` — backend on `:8000`, Flutter web on `:5000`, Mongo on `:27017`.
2. Create a session (`POST /session`) and open the app on the dashboard port.
3. Run `make backend-test` and `make frontend-test` to confirm the suite is green.
