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

## CSE120 attendance app (QR system port)

Per the CSED Phase-4 review (2026-12), the multi-modal attendance research is **composted**: the BLE and biometric findings are archived as lessons from the CSCI 2025 paper. **Only the dynamic QR (TOTP) system carries forward**, and it will be ported into a proper attendance app for CSE120. When that app is built, it should:

- Keep the **backend-first verification authority** (server validates evidence; client never trusted).
- Keep the **TOTP sliding-window (3 consecutive codes)** anti-relay behavior from the QR modality.
- Drop BLE-as-identity and biometric-liveness as attendance proof (composted).
- Publish ADR proposals in GitHub Discussions (category *ADRs*) before architecture changes.
