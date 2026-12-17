---
title: Architecture
---

# Architecture

Tendy is **backend-first**: the FastAPI service is the single verification authority. The client (Flutter) only *reports* evidence — scanned codes, RSSI samples, liveness signals — and the server validates it before recording attendance. This design intentionally prevents client-side spoofing: nothing the client says is trusted until checked server-side.

```mermaid
flowchart LR
    subgraph Student["Student device (Flutter)"]
        A[QR scanner] -->|scan codes| C[Check-in client]
        B[BLE scanner] -->|RSSI samples| C
        L[ML Kit liveness<br/>smile + head angle] -->|selfie capture| C
    end

    subgraph Server["Backend authority (FastAPI)"]
        S[Session manager<br/>create/activate sessions]
        T[TOTP engine<br/>2s codes, sliding window]
        W[WebSocket broadcast<br/>per-session]
        V[Validation<br/>QR window / RSSI threshold / liveness]
    end

    subgraph Persistence["Data"]
        M[(MongoDB<br/>Beanie + Motor)]
    end

    C -->|POST /check-in + evidence| V
    S --> M
    T --> S
    V -->|AttendanceLog| M
    V --> W
    W --> D[Instructor dashboard<br/>live check-in feed]

    B -->|presence RSSI| V
```

## Components

| Component | Role |
|---|---|
| `backend/app/app.py`, `api/` | FastAPI app: `/check-in`, `/session` (create), `/sessions/active`, `/session/{id}/logs`, `/session/{id}/presence` (GET/POST), `/session/{id}` info, `ws/session/{id}` live feed |
| `backend/app/utils/totp.py` | TOTP: HMAC-SHA256 codes every 2 s; `validate_sliding_window` requires 3 consecutive codes |
| `backend/app/utils/ws_broadcast.py` | In-memory per-session WebSocket fan-out of check-in logs |
| `backend/app/documents/` | Beanie documents: `Session`, `AttendanceLog`, `PresenceLog` |
| `frontend/myapp/` | Flutter app: QR capture flow, BLE background scan flow, selfie liveness flow (ML Kit) |
| `infra/docker-compose.yml` | Local stack: MongoDB 6 + backend (uvicorn) + Flutter web container |

## Design decisions

- **Dynamic QR (Condition A):** payload = `Hash(SessionID + Timestamp)`, regenerated every 2 s. The app must capture **3 consecutive valid codes** within a sliding window — a relayed screenshot of a single code is rejected.
- **BLE (Condition B):** instructor device advertises a 128-bit UUID; the app averages 5 RSSI samples and is only accepted when the moving average exceeds **−90 dBm**, keeping check-ins inside the classroom.
- **Biometric audit (Condition C):** ML Kit smile probability > 0.8 with a roughly straight head angle triggers the selfie; the image goes to the instructor dashboard for human review, lives only in a **session cache, and is deleted when the class ends** (no face-template database).
- **Server timestamps:** canonical UTC timestamps are assigned at insertion (`AttendanceLog.timestamp`), so client-side clock manipulation cannot reorder events.

## Authority & trust

Verification authority lives **server-side** — code validation, RSSI thresholds, session state, and log persistence. The Flutter client is treated as untrusted; each modality submits *evidence*, never *conclusions*. See also the [ADRs page](adr/index.md) (proposed topics) and [`docs/adr/`](adr/).
