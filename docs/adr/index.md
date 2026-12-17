---
title: "Architecture Decision Records"
---

# Architecture Decision Records

Tendy has **no materialized ADRs yet** — GitHub Discussions (category *ADRs*) is **not enabled** on `csed-ucm/tendy`, so the standard decision flow (propose → discuss → accept → `adr-sync.py pull`) is currently unavailable. This page tracks the decisions that should become ADRs once Discussions is enabled.

> When Discussions becomes available: propose with the [MADR template](https://github.com/csed-ucm/kb/blob/main/templates/adr-template.md) pattern — frontmatter `adr`, `status`, `date`, `discussion`; statuses `proposed` | `accepted` | `rejected` | `superseded` | `deprecated` — then materialize to `docs/adr/NNNN-slug.md` via `scripts/adr-sync.py`.

## Decision topics (proposed, not yet recorded)

| # | Topic | Status | Rationale |
|---|-------|--------|-----------|
| 0001 | Backend-first verification authority (anti-spoof) | proposed | Server validates all evidence (TOTP window, RSSI threshold, liveness flags); client is untrusted. See [architecture.md](../architecture.md). |
| 0002 | Ephemeral biometric audit (session-cache only, delete at class end) | proposed | Privacy-by-design: no face-template DB; instructor review retained. Cited in CSCI 2025 paper. |
| 0003 | BLE = proximity indicator, not identity proof | proposed | RSSI threshold prevents hallway check-ins but cannot establish identity. |
| 0004 | TOTP sliding window (3 consecutive codes) for dynamic QR | proposed | Single-code relay/screenshot reuse is rejected; 2 s code rotation. |
| 0005 | No student data in repository; de-identified logs only | proposed | `paper/study/` artifacts are de-identified; no PII or face templates committed. |
| 0006 | CSE120 attendance app port (offline-first, signed proof of attendance) | proposed | Paper future work: Ed25519-signed proofs queued and background-uploaded; QR system ported to a CSE120 attendance app. |

## How to add a decision (once Discussions is enabled)

1. **Propose:** open a Discussion in **ADRs** using the MADR template, status `proposed`.
2. **Discuss/refine** (comments, reactions; labels `proposed` → `accepted` / `rejected` / `superseded`).
3. **Accept:** label it `accepted`.
4. **Materialize:** run `scripts/adr-sync.py pull` to write `docs/adr/NNNN-slug.md`, regenerate this index, and commit the docs site build.
