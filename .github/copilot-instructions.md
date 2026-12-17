# Tendy — Copilot Instructions

> Tendy is a **multi-modal attendance research prototype** (published: CSCI 2025, Springer LNCS). It compares three verification modalities — dynamic QR (active), BLE (passive), biometric liveness audit (social) — on the user-friction vs. institutional-trust trade-off (TAM framing).

## Sources of truth (read before proposing changes)

*   **Docs site:** [`docs/index.md`](../docs/index.md) and the page set under `docs/` (rendered by Zensical at https://csed-ucm.github.io/tendy/).
*   **Paper (authoritative for findings):** [`paper/tendy.pdf`](../paper/tendy.pdf) + [`paper/study/`](../paper/study/) (analysis notebook, de-identified logs). Study numbers (SUS, timings, statistics) come from here — do not paraphrase or re-derive them; cite them.
*   **Wiki:** https://github.com/csed-ucm/tendy/wiki — thin front door.
*   **ADRs:** [`docs/adr/index.md`](../docs/adr/index.md) — Discussions (category *ADRs*) is **not enabled** on this repo; read the index before proposing architecture changes.

## Rules

*   **Backend-first verification authority (anti-spoof):** the FastAPI server is the only place attendance is validated — TOTP sliding-window codes (QR), RSSI threshold (BLE), liveness triggers (biometric). The Flutter client is untrusted and submits *evidence*, never *conclusions*. Never add client-side trust or client-side attendance decisions.
*   **Ephemeral biometric audit privacy:** selfie images are session-cache only and are **deleted when the class ends**; there is no face-template database and none should be added. Any change touching biometric capture/storage must preserve this lifecycle — cite the CSCI 2025 paper for the privacy-tax rationale.
*   **BLE is an indicator, not proof:** RSSI proximity can reject hallway check-ins but cannot establish identity. Do not present BLE as identity verification.
*   **No student data:** no PII, face templates, or identifiable attendance records in the repository; `paper/study/` artifacts are de-identified. Do not commit study participant data or survey responses.
*   **paper/ is authoritative for findings:** do not change study numbers in docs from memory; read `paper/tendy.pdf` / `paper/study/` first.
*   Do **not** duplicate project info into the README — it stays thin; point to docs/, paper/, wiki, Discussions.
*   New ADR: create a Discussion (MADR template, status `proposed`) once Discussions is enabled; never hand-edit `docs/adr/`.
*   Diagrams: Mermaid; keep sources in `docs/`.
*   Conventional commits (`docs:`, `feat:`, `fix:`, …) — see `.github/pull_request_template.md`.
