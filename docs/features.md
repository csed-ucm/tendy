---
title: Features
---

# Features

Tendy implements **three attendance-verification modalities** inside one backend-first system, plus the instructor dashboard and study infrastructure. All usability/trust numbers below come from the published study (N=7 within-subjects; N=6 for time-on-task analyses) — the [paper](../paper/tendy.pdf) and `paper/study/` analysis artifacts are authoritative.

## Modalities

| Modality | Interaction type | Mechanism | User friction | Institutional trust | SUS (grade) | Mean check-in |
|---|---|---|---|---|---|---|
| **Dynamic QR** | Active | TOTP codes rotate every 2 s; app must capture 3 consecutive codes (sliding window) | Medium — hold camera 4–6 s | High — replay of a single code fails | **83.9 (A)** | 3.9 s |
| **BLE** | Passive | Background scan for instructor's 128-bit UUID; accept when 5-sample RSSI average > −90 dBm | Low — no action | Medium — proximity indicator only, not identity | **59.6 (F)** | 5.5 s |
| **Biometric audit** | Social | ML Kit smile (p ≈ 0.8) + head angle triggers selfie; instructor reviews and record is deleted at class end | High — explicit smile/pose | High — human-reviewed liveness; ephemeral storage | **75.7 (C+)** | 11.2 s |

## Findings (CSCI 2025, LNCS)

- **"Invisible Friction" paradox:** the zero-effort modality (BLE) was the *least* usable — SUS 59.6 (F) — because background scanning gives no feedback ("I just have to hope" — P3). Agency trumps automation for high-stakes tasks.
- **"Privacy tax" is payable:** the slowest modality (biometric, 11.2 s) scored an acceptable SUS 75.7 (C+) and was **unanimously ranked most secure** (4/4); users accept cost when the security benefit is clear and the data is ephemeral.
- **Liveness is cheap:** average smile probability 0.96 — simple social prompts plus basic ML Kit suffice vs. printed-photo spoofing; no 3D depth sensor needed.
- **Efficiency:** repeated-measures ANOVA on duration, F(2,10) = 29.07, p = 6.8×10⁻⁵, partial η²ₚ = 0.819. Pairwise (Bonferroni): BLE slower than QR (+1.6 s, p_adj = 0.0003); biometric slowest overall at 11.2 s (BLE faster than biometric by 5.7 s, p_adj = 0.0125); QR vs biometric not significant after correction (p_adj = 0.189).
- **Preference:** for a full semester, 3/4 participants would choose **QR**, prioritising reliability over perceived security.

## Instructor dashboard

- Create/manage sessions; choose the active method (QR / BLE / biometric) and duration.
- Live check-in feed via WebSocket broadcast (`ws/session/{id}`).
- Biometric review grid — verify or flag captured selfies, then delete (ephemeral lifecycle).

## Research artifacts

- `paper/tendy.pdf` — compiled paper (published version available via the repo attachment link).
- `paper/study/` — `analysis.ipynb` (analysis notebook), de-identified `attendance_logs.json` / `processed_attendance_logs.csv`, post-study survey results.
- The quantitative figures (SUS chart, duration boxplots, preference charts) appear in the paper's Results section; their local sources live under `paper/assets/study/`.

## Non-features (explicitly out of scope)

- No central face-template / ID-photo database (the "Enrollment Problem" — see [problem.md](problem.md)).
- No adversarial evaluation of the threat model (relay, BLE spoofing, face replay) — future work.
- No cluster infrastructure; local/dev-only deployment.
