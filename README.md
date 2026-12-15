# Tendy — Multi-Modal Attendance Research Prototype

![Demo](https://github.com/csed-ucm/tendy/blob/main/quick_demo.gif?raw=true)

Tendy is a research prototype that compares three attendance verification modalities — **dynamic QR codes** (active), **Bluetooth Low Energy** (passive), and a **biometric liveness audit** (social) — through the lens of the *user-friction vs. institutional-trust* trade-off (TAM framing). Findings are published in the **CSCI 2025 proceedings (Springer LNCS)**; see [the paper](https://github.com/user-attachments/files/28654808/tendy.pdf).

> **Status: research prototype.** Not a production system. The paper and `paper/` artifacts remain authoritative for all study findings.

## Key finding: "Invisible Friction"

In a within-subjects pilot (N=7), the lowest-effort modality was the least usable: BLE scored **SUS 59.6 (F)** because background scanning provides no feedback, while the high-friction biometric audit stayed acceptable (**SUS 75.7, C+**) and was unanimously rated the most secure. See [`docs/features.md`](docs/features.md) for the full matrix.

## Links

| | |
|---|---|
| **Docs site** | https://csed-ucm.github.io/tendy/ |
| **Quick start** | [`docs/quickstart.md`](docs/quickstart.md) |
| **Architecture** | [`docs/architecture.md`](docs/architecture.md) |
| **Features & findings** | [`docs/features.md`](docs/features.md) |
| **Roadmap** | [`docs/roadmap.md`](docs/roadmap.md) |
| **Paper (PDF)** | https://github.com/user-attachments/files/28654808/tendy.pdf |
| **Paper source & study data** | [`paper/`](paper/) (`.tex`, figures, analysis notebook) |
| **Wiki** | https://github.com/csed-ucm/tendy/wiki |
| **Discussions** | https://github.com/csed-ucm/tendy/discussions |

## Repository layout

- `backend/` — FastAPI service (session management, TOTP QR, BLE presence, check-in, WebSocket broadcast) + pytest suite
- `frontend/` — Flutter app (`myapp/`) implementing QR, BLE, and selfie flows
- `infra/` — `docker-compose` for local development
- `paper/` — paper source, figures, and study analysis artifacts
- `docs/` — docs site page set (rendered by [Zensical](https://zensical.org))

Development commands (`make dev`, `make backend-test`, …) are in [`docs/quickstart.md`](docs/quickstart.md).

## Contact

**Michael Pisman** — mpisman@ucmerced.edu
