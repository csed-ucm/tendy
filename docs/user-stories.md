---
title: User Stories
---

# User Stories

## Instructor

- **As an** instructor, **I want** to create a session with a chosen modality (QR / BLE / biometric) and duration, **so that** check-ins are scoped to one class meeting. *(Session management)*
- **As an** instructor, **I want** to see a live feed of check-ins during class, **so that** I can intervene while students are still present. *(WebSocket dashboard feed)*
- **As an** instructor, **I want** to review captured selfies in a grid and flag suspicious entries, **so that** I keep human oversight of the biometric audit. *(Audit dashboard)*
- **As an** instructor, **I want** attendance logs with timing and interaction metadata, **so that** I can audit the class record later.

## Student

- **As a** student, **I want** dynamic QR codes that visibly refresh and confirm success, **so that** I know I am checked in. *(QR — SUS 83.9)*
- **As a** student, **I want** to check in without touching my phone, **so that** attendance costs me no time. *(BLE promise — but see findings: no feedback → SUS 59.6)*
- **As a** student, **I want** to verify my presence with a quick smile trigger, **so that** the instructor trusts I am physically present. *(Biometric — SUS 75.7, most secure)*
- **As a** student, **I want** my biometric image deleted after class, **so that** my face is not stored or reused.

## Researcher

- **As a** researcher, **I want** the three modalities in one identical server architecture, **so that** friction/trust comparisons are apples-to-apples. *(Within-subjects design)*
- **As a** researcher, **I want** per-check-in evidence (codes, RSSI, liveness signals, HCI events) logged server-side, **so that** I can analyze friction against trust (see [`paper/study/analysis.ipynb`](../paper/study/analysis.ipynb)).
