---
title: Roadmap
---

# Roadmap

Tendy is a **research prototype** (status: published, CSCI 2025 LNCS). Roadmap items below are indicative; the paper is authoritative for findings and future-work framing.

## Done

- [x] Three modalities in one backend-first architecture (QR / BLE / biometric)
- [x] Dynamic QR with TOTP sliding-window validation (anti-relay)
- [x] BLE RSSI threshold presence (indicator, not proof)
- [x] Biometric liveness audit with ephemeral session cache
- [x] WebSocket live dashboard feed
- [x] Within-subjects pilot study (N=7) + analysis notebook
- [x] CSCI 2025 LNCS publication

## Next (per paper's future work)

- [ ] Order-of-magnitude more participants; counterbalanced Latin-square designs
- [ ] Offline-first architecture: device-signed "Proof of Attendance" (e.g., Ed25519) queued locally, uploaded on reconnect
- [ ] Adversarial evaluation: relay attacks (QR), BLE spoofing, face-replay — quantified success rates
- [ ] Mitigations for lecture-hall Wi-Fi dependence (biometric uploads)

## tendy-2 (successor placeholder)

Tendy-2 is **not started**. When it is, it should:

- Keep the **backend-first verification authority** (server validates evidence; client never trusted).
- Keep the **ephemeral biometric audit** principle (session-cache only; delete at class end) — cite the CSCI 2025 paper for the privacy-tax finding.
- Treat **BLE as a proximity indicator**, never identity proof.
- Publish ADR proposals in GitHub Discussions (category *ADRs*) before architecture changes.
