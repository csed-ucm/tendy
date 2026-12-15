---
title: Diagrams
---

# Diagrams

Sources are Mermaid-in-Markdown (kept inline per repo convention). The study's quantitative figures (boxplots, SUS chart, flow diagrams) are in the [paper](../paper/tendy.pdf) (Results section; sources under `paper/`).

## System context

```mermaid
flowchart LR
    S[Student with Flutter app<br/>QR / BLE / selfie] -->|HTTP evidence| B[FastAPI backend<br/>verification authority]
    I[Instructor dashboard] -->|create session, review| B
    I <-->|WebSocket live feed| B
    B --> M[(MongoDB<br/>session + logs)]
```

## Check-in sequence (QR modality)

```mermaid
sequenceDiagram
    autonumber
    participant ST as Student app
    participant SR as Server (FastAPI)
    participant DB as MongoDB
    participant DA as Dashboard

    SR->>SR: Create session (modality, duration)
    SR->>DB: Save Session
    loop Every 2 s
        SR->>SR: TOTP code = Hash(SessionID + Time)
    end
    ST->>SR: Scan 3 consecutive codes
    ST->>SR: POST /check-in (scanned_codes, duration_ms)
    SR->>SR: validate_sliding_window(codes, secret, required_len=3)
    alt valid
        SR->>DB: Insert AttendanceLog (server timestamp)
        SR-->>DA: WS broadcast check-in
        SR-->>ST: 200 success
    else invalid
        SR-->>ST: 4xx / rejected
    end
```

## Check-in sequence (Biometric audit / ephemeral)

```mermaid
sequenceDiagram
    autonumber
    participant ST as Student app
    participant ML as ML Kit (on-device)
    participant SR as Server (FastAPI)
    participant DA as Instructor dashboard

    ST->>ML: Track smile probability + head angle
    ML-->>ST: p(smile) >= 0.8, head straight
    ST->>SR: POST /check-in (method=Selfie, selfie_image)
    SR->>SR: Cache image (session cache only)
    SR-->>DA: Broadcast selfie for review
    DA->>DA: Instructor verifies / flags
    SR->>SR: On session end: delete cached images
    Note over SR: No face-template DB; ephemeral lifecycle per study ethics
```

## BLE proximity (passive)

```mermaid
sequenceDiagram
    autonumber
    participant B as Instructor device (BLE peripheral)
    participant ST as Student app (scanner)
    participant SR as Server

    B-->>ST: Advertise 128-bit session UUID
    ST->>ST: Average 5 RSSI samples
    alt avg RSSI > -90 dBm
        ST->>SR: POST /session/{id}/presence (rssi)
        SR->>SR: Accept proximity
    else weak signal
        SR->>SR: Reject (no check-in)
    end
    Note over ST: Passive: user gets no feedback — the study's weakest SUS (59.6)
```
