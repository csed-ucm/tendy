---
title: Infrastructure
---

# Infrastructure

Tendy is a local-development prototype: **no cluster deployment**. Infrastructure consists of `docker-compose` for local runs and GitHub Actions for CI.

## Local stack (`infra/docker-compose.yml`)

| Service | Image / build | Port | Notes |
|---|---|---|---|
| `mongo` | `mongo:6.0` | 27017 | Persistent volume `mongo_data` |
| `backend` | build `./backend` | 8000 | `uvicorn app.app:app --reload`; `MONGODB_URI=mongodb://mongo:27017/tendy` |
| `frontend` | `cirrusci/flutter:stable` | 5000 | `flutter run -d web-server` against `frontend/myapp` |

Bring it up with `make dev` (or `make up`), tear down with `make down`.

## CI (GitHub Actions)

| Workflow | Trigger | What it runs |
|---|---|---|
| [`flutter.yml`](../.github/workflows/flutter.yml) | push / PR to `main` | `flutter pub get`, `flutter test`, `flutter build web` |
| [`python-tests.yml`](../.github/workflows/python-tests.yml) | push / PR to `main` | Backend `pytest` (pip + `requirements-ci.txt`) |
| [`tests.yaml`](../.github/workflows/tests.yaml) | PR to `main`, manual | uv sync, pytest, ruff, mypy (on `arc-runner-k8s`) |
| [`build.yaml`](../.github/workflows/build.yaml) | PR closed to `main`, manual | python-semantic-release + GHCR Docker image build (on `arc-runner-k8s`) |

## Data & secrets

- MongoDB runs **locally only** — no managed cluster in this repo's deployment story.
- No secrets in-repo; environment variables (`MONGODB_URI`, `MONGODB_DBNAME`) configure the backend.
- CI uses GitHub Action secrets for the release workflow (`APP_ID`, `APP_PRIVATE_KEY`).
- **No student data is committed**; the study logs in `paper/study/` are de-identified artifacts of the research experiment.
