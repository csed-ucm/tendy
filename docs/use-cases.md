---
title: Use Cases
---

# Use Cases

## UC-1: Set up a class session (main)

1. Instructor opens the dashboard at the start of class.
2. Instructor **creates a session**, choosing modality (QR / BLE / biometric) and duration.
3. Session becomes active; QR payloads start rotating (TOTP, every 2 s) or the BLE UUID advertisement begins.
4. Students open the app and check in (see UC-2/3/4).
5. Session closes; logs are retained; biometric cache for the session is deleted.

## UC-2: Dynamic QR check-in (main flow)

1. Student opens the QR scanner in the app.
2. App scans rotating codes; the progress indicator fills as consecutive valid codes (≥3) are captured.
3. App posts `/check-in` with the scanned codes; the server validates the sliding window **server-side**.
4. Server records `AttendanceLog` (server timestamp) and broadcasts it to the dashboard feed.
5. Student sees a success dialog (~3.9 s median flow).

*Alternate:* single/out-of-order code → validation fails; student retries by re-aiming the camera.

## UC-3: BLE proximity check-in (alternate)

1. Instructor's device advertises the session's 128-bit UUID.
2. Student app scans in the background; 5-sample RSSI average is computed.
3. If average > −90 dBm, the app reports presence (`POST /session/{id}/presence`); server accepts within threshold.
4. Student sees *no feedback* — the known limitation of this modality (findings: SUS 59.6).

*Alternate:* weak signal → rejected; from hallway/parking lot → RSSI below threshold, no check-in.

## UC-4: Biometric liveness audit (alternate)

1. Student starts the selfie flow; ML Kit tracks smile probability and head angle.
2. Smile ≥ 0.8 and straight head angle → selfie captured and uploaded (base64) via `/check-in`.
3. Image is stored in the **session cache only**; server logs the attempt.
4. Instructor reviews the selfie grid, then flags or accepts.
5. At class end, images are deleted — instructor also demonstrates deletion to students (ephemeral lifecycle).

*Alternate:* liveness thresholds not met → retry prompt, no check-in.

## UC-5: Live monitoring & audit

1. Dashboard subscribes to `ws/session/{id}`.
2. Check-ins broadcast in real time (QR/BLE/biometric, including durations).
3. Instructor inspects a session's full log history (`GET /session/{id}/logs`).
