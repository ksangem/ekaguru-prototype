# EkaGuru — Clickable Prototype

**Voice-first multilingual AI tutor and teacher productivity platform for India (Classes 1–10, CBSE/ICSE)**

## Quick Start

Open `index.html` directly in Chrome or Firefox. No server required.

## Prototype Overview

- **214 KB** — single self-contained HTML file, zero external dependencies
- **28 screens** across Parent, Student, and Teacher flows
- **localStorage** state persistence across page reloads
- Responsive: 360px mobile through 1280px desktop

## Demo Credentials

| Role | Action |
|------|--------|
| Parent | Tap "I'm a Parent / Student" → enter any phone/email → any 6-digit OTP |
| Teacher | Tap "I'm a Teacher" → pre-filled as Ms. Kavitha Nair, Delhi Public School |
| Parent PIN | `1234` (to return from student view) |

## Pre-seeded Demo Data

- **Priya Sharma** — Grade 4, CBSE — Kannada & Maths assessments
- **Arjun Sharma** — Grade 7, ICSE — Hindi & Science assessments
- **Parent:** Meera Sharma, +91 98765 43210
- **Teacher:** Ms. Kavitha Nair, Delhi Public School

## Key Flows to Test

**Scenario A — Voice Tutor:**  
Parent Home → Add child → Buy seats (mock payment) → Switch to Priya → Talk to Guru → type "What are Roman numerals?"

**Scenario B — Upload to Score:**  
Student Home → Kannada subject → Learn concept → Practice → Generate worksheet → Submit → View results → Check Progress

**Scenario C — Learner Isolation:**  
Complete worksheet as Priya → Switch to Arjun → verify separate progress data

**Scenario D — Error States:**  
Account & Controls → Developer Tools → Simulate Offline / Simulate Mic Denied

**Teacher Flow:**  
Teacher login → Dashboard → Lesson Planner (Generate with AI) → Worksheet Builder → Grading → Analytics

## Screens Built

| ID | Screen |
|----|--------|
| P01 | Welcome (mentor-learner SVG illustration) |
| P02 | Login / OTP verification |
| P03 | Add Learner form |
| P04 | Family Dashboard |
| P05 | Subscription management |
| P06 | Parent Controls / Settings |
| S01 | Student Home (Talk to Guru hero) |
| S02 | Voice Tutor (animated waveform, states) |
| S03 | Capture / Upload |
| S04 | Topic Confirmation |
| S05 | Concept Teaching (What/Steps/Try MCQ) |
| S06 | Practice Setup |
| S07 | Worksheet (printable) |
| S08 | Paper Submission (simulated OCR) |
| S09 | Assessment Results (animated score) |
| S10 | Progress (trend chart, heatmap) |
| S11 | Student Profile |
| T01 | Teacher Login |
| T02 | Teacher Dashboard |
| T03 | Classes & Roster |
| T04 | Lesson Planner |
| T05 | Content Studio (tabs) |
| T06 | Worksheet/Exam Builder |
| T07 | Resource Library |
| T08 | Assignments |
| T09 | Grading |
| T10 | Analytics (bar chart, heatmap) |
| T11 | Teacher Settings |

## Design System

- **Primary:** `#5846BF` deep indigo
- **Font:** Segoe UI / system-ui
- **Bottom nav** on mobile, **sidebar** on desktop (>768px)
- **Print stylesheet** included for worksheets (`Ctrl+P` on worksheet screen)
- Language switching: English / हिन्दी / ಕನ್ನಡ / తెలుగు

## Notes

- All AI responses, authentication, payments, and image analysis are **simulated**
- "Reset Demo" in Account Settings clears localStorage and reloads to Welcome
- The floating banner confirms demo/prototype status at all times
