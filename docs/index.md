---
title: Tendy — Multi-Modal Attendance Research Prototype
short_description: "Research prototype comparing dynamic QR, BLE, and biometric-liveness attendance modalities on the friction vs. trust trade-off; published CSCI 2025 (Springer LNCS)."
status: "research prototype (published: CSCI 2025, Springer LNCS)"
stack:
  - "FastAPI"
  - "MongoDB (Beanie + Motor)"
  - "Flutter (Dart)"
  - "TOTP / dynamic QR"
  - "Bluetooth LE (RSSI)"
  - "ML Kit liveness (smile)"
  - "WebSocket broadcast"
  - "docker-compose"
links:
  - "GitHub: https://github.com/csed-ucm/tendy"
  - "Repo paper: https://github.com/user-attachments/files/28654808/tendy.pdf"
  - "Wiki: https://github.com/csed-ucm/tendy/wiki"
tags:
  - "attendance"
  - "research-prototype"
  - "hci"
  - "biometrics"
  - "bluetooth"
  - "qr"
  - "usability"
---

# Tendy — Multi-Modal Attendance Research Prototype

Tendy explores **how attendance verification systems should trade user friction against institutional trust**. It implements three verification modalities within one backend-first architecture:

1. **Dynamic QR codes (active)** — TOTP-based sliding-window codes the student must scan.
2. **Bluetooth Low Energy (passive)** — background proximity detection against an RSSI threshold.
3. **Biometric liveness audit (social)** — smile-triggered selfie reviewed by the instructor, then deleted.

The pilot study (N=7, within-subjects) produced the **"Invisible Friction"** finding: the passive BLE method was the *least* usable (SUS 59.6, grade F) despite requiring no effort, while the high-friction biometric audit stayed acceptable (SUS 75.7, C+) and was unanimously rated most secure. The work is published in the **CSCI 2025 proceedings (Springer LNCS)**; the paper and `paper/` artifacts are authoritative for all findings.

## Reading path

- [Quick start](quickstart.md) — run backend + frontend locally.
- [Architecture](architecture.md) — backend-first authority, TOTP QR, WebSocket broadcast, Flutter flows.
- [Features](features.md) — modality matrix + friction/trust findings.
- [Infrastructure](infrastructure.md) — docker-compose, CI; no cluster deployment.
- [Problem](problem.md) — why attendance verification is hard.
- [User stories](user-stories.md) / [Use cases](use-cases.md) — who uses Tendy and how.
- [Diagrams](diagrams.md) — check-in sequence.
- [ADRs](adr/index.md) — decision record index (Discussions not enabled; proposed topics listed).
- [Roadmap](roadmap.md) — phases; QR system ported to a CSE120 attendance app.
