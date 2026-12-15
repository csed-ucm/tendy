---
title: Problem
---

# Problem

## Who has the problem

Instructors and institutions running in-person classes need reliable attendance records; students need a check-in that is fast, fair, and not surveillant.

## Why existing approaches fail

Traditional attendance tracking in higher education must satisfy three requirements at once: confirm the **correct student**, verify **physical presence**, and ensure the student is *actively* present (not leaving a device behind).

| Approach | Failure mode |
|---|---|
| Roll call / manual sign-in | Wastes lecture time; inaccurate duration records |
| Static PINs, QR screenshots | Trivially shared — "buddy punching" / proxy attendance |
| Static QR codes | Photographable and forwardable; data-accuracy reviews show QR systems need anti-fraud layers (dynamic codes, geofencing, device validation) |
| Passive Bluetooth / beacons | Zero friction but a **feedback void**: users cannot tell if they were checked in; RSSI is a proximity *heuristic*, not identity proof |
| On-device face recognition | The **Enrollment Problem**: if students enroll faces on their own phones, a cheater enrolls a friend's face and the system certifies the wrong person |
| Central biometric database | Privacy risk, consent and function-creep concerns; biometrics cannot be easily changed if leaked |

## The design tension

Verification sits on a **friction ↔ trust** axis. Naively, less effort should be better. Tendy's study shows the opposite in high-stakes contexts: feedback and perceived security can outweigh raw interaction cost (see [features.md](features.md)).

Tendy's answer is **backend-first authority** — the server validates evidence, so clients cannot self-certify — plus an **ephemeral biometric audit** that keeps human oversight (instructor review) without building a permanent face database.
