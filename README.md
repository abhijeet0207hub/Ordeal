# Ordeal — Online Examination & Proctoring Platform with Browser-Based Monitoring

Ordeal is a full-stack online examination and browser-based proctoring platform built with **React 19**, **TypeScript**, **Vite**, **Express**, **Recharts**, **Chart.js**, **TensorFlow.js (`@tensorflow-models/coco-ssd`)**, and **Firebase Authentication & Cloud Firestore**.

It provides an isolated **Candidate Examination Portal** with real-time on-device integrity monitoring and accessibility accommodations alongside a **Proctor Command Center** featuring live candidate surveillance, interactive Recharts telemetry, forensic evidence review, document-to-MCQ ingestion, and algorithmic distractor generation.

---

## Key Features

### 1. Candidate Examination Portal (`StudentVerification.tsx`, `ExamRoom.tsx`, `StudentReportCard.tsx`)
- **Pre-Exam Consent & Biometric Liveness Check:** Candidates review an explicit data transmission, privacy, and retention disclosure before completing an interactive webcam liveness challenge (`BLINK`, `TURN_LEFT`, `TURN_RIGHT`, `NOD`).
- **Non-Camera Accessibility Accommodation Mode (`NON_CAMERA_ACCESSIBLE`):** Candidates without webcam hardware or with approved accessibility accommodations can take exams using browser focus, tab-lock, and timing telemetry without false-positive camera penalties.
- **Permutation-Invariant Fisher–Yates Randomization (`src/utils/shuffle.ts`):** Questions and answer options are randomized per candidate while preserving an explicit `optionIndexMap: number[]` so displayed selections map deterministically back to canonical option indices on submission.
- **Per-Question Timing & Instant Report Card:** Tracks seconds spent on each question (`questionTimeSpent`) and generates an itemized post-exam **Student Report Card** with canonical answer verification, topic mastery breakdown, and integrity telemetry.

### 2. Proctor Command Center & Recharts Analytics (`ProctorDashboard.tsx`, `ProctorRechartsPanel.tsx`, `ProctorAnalytics.tsx`)
- **Live Candidate Surveillance Grid:** Real-time overview of active, flagged, and completed candidate sessions with integrity scores, live focus streams, liveness re-verification triggers, and direct proctor warning broadcasts.
- **Recharts Telemetry Visualizations (`ProctorRechartsPanel.tsx`):**
  - **Candidate Performance & Integrity Metrics (`ComposedChart`):** Compares each candidate's academic score (%) against their proctoring integrity rating (%) with a 60% passing threshold reference line.
  - **Pass / Fail & Completion Ratios (`PieChart` & Stacked `BarChart`):** Visualizes cohort qualification ratios (`Passed`, `Failed / Flagged`, `In Progress`) overall and broken down by exam bank (`CS-401`, `AI-602`, and custom exams).
  - **Average Time Spent on Questions per Exam (`ComposedChart`):** Plots average candidate dwell time (seconds) per question (`Q1..Qn`) against target exam pacing benchmarks and cohort question accuracy rates (%).
- **Cohort Distribution & Incident Trends (`ProctorAnalytics.tsx`):** Includes score distribution histograms, violation category frequency doughnuts, temporal incident spikes, and one-click local CSV export.

### 3. Multi-Modal Proctoring & Explicit Signal Provenance (`localNeuralDetector.ts`, `AntiSpoofingLab.tsx`)
Every logged violation and HUD indicator explicitly records its `SignalSource` provenance:
- **`TFJS_OBJECT_DETECTOR`:** On-device WebGL neural inference via `@tensorflow-models/coco-ssd` (Lite MobileNet-v2) detecting prohibited mobile phones (`cell phone`), unauthorized reference materials (`book`, `laptop`), candidate absence, and multiple people in frame.
- **`PIXEL_AUDIO_HEURISTIC`:** Deterministic 2D Laplacian high-frequency moiré/contrast analysis (screen replay detection), frame-difference planar motion tests (static photo spoof detection), iris/facial centroid gaze estimation, and Web Audio API RMS decibel speech detection.
- **`BROWSER_VISIBILITY_EVENT`:** MDN Page Visibility API (`visibilitychange`), window `blur` focus loss, and clipboard/context-menu lock triggers.
- **Honest Server Anti-Spoof Fallback (`/api/verify-anti-spoof`):** When an external cloud AI key (`GEMINI_API_KEY`) is not configured, the server returns `UNAVAILABLE_NEEDS_HUMAN_REVIEW` (`evaluatedByAi: false`) rather than fabricating a synthetic passing score.

### 4. Evidence Audit & Privacy Retention Controls (`ViolationEvidenceReview.tsx`)
- **Human-in-the-Loop Adjudication:** Proctors inspect captured evidence frames, bounding-box overlays, and signal provenance before marking incidents as **Upheld** or **Dismissed (False Positive)** with audit notes.
- **Snapshot Retention Controls:** Supports individual evidence snapshot purging (`DELETE /api/violations/:id/snapshot`) and bulk snapshot purging (`POST /api/violations/purge-snapshots`) while preserving the structured audit log.

### 5. Document Scanner & Algorithmic Question Builder (`DocumentScannerModal.tsx`, `QuestionBuilderModal.tsx`)
- **Document Scanner & MCQ Digitizer:** Upload exam papers (PDF, DOCX, TXT, or images) or capture physical test sheets via webcam to parse questions, options, and answer keys into active exam banks with server-canonical ID reconciliation.
- **Question Builder & Distractor Lab:** Author custom multiple-choice questions with optional code snippets and synthesize 3 pedagogically plausible wrong options (distractors) on-device or via `/api/generate-distractors`.

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend UI** | React 19, TypeScript, Tailwind CSS 4, Lucide Icons, 4 Glassmorphic Themes (`Warm Alabaster`, `Obsidian`, `Smoky`, `Iridescent`) |
| **Data Visualization** | Recharts (`ComposedChart`, `BarChart`, `PieChart`, `Area`, `Line`), Chart.js |
| **On-Device Vision & Audio** | TensorFlow.js (`@tensorflow/tfjs`), COCO-SSD (`@tensorflow-models/coco-ssd`), HTML5 Canvas 2D Laplacian & Optical Flow Heuristics, Web Audio API |
| **Backend Server** | Node.js, Express, TypeScript (`tsx`), HMAC-SHA256 Token Authentication & Role-Based Access Control (`requireRole`) |
| **Persistence & Auth** | Firebase Authentication (Google Sign-In), Cloud Firestore (`exams`, `sessions`, `violations`, `users`), Durable Local JSON Store (`.ordeal-data/store.json`) |

---

## REST API Overview

| Method & Endpoint | Role / Auth | Description |
| :--- | :--- | :--- |
| `POST /api/auth/login` | Public | Validates candidate or proctor credentials and issues a signed HMAC-SHA256 bearer token. |
| `GET /api/exams` | Public | Lists all active examination banks and security settings. |
| `POST /api/exams` | Proctor RBAC | Creates or updates an exam bank with canonical exam and question IDs. |
| `POST /api/exams/:id/questions` | Proctor RBAC | Appends a new question to an existing exam bank and recalculates total marks. |
| `PATCH /api/exams/:id/settings` | Proctor RBAC | Updates exam security settings (e.g., Fisher–Yates question/option shuffling). |
| `GET /api/sessions` | Public / Proctor | Retrieves all active and completed candidate examination sessions. |
| `POST /api/sessions/start` | Candidate | Initializes an exam session with pre-exam consent timestamp and accommodation mode. |
| `POST /api/sessions/submit` | Candidate | Grades submitted `canonicalAnswers` against canonical exam questions and records `questionTimeSpent`. |
| `GET /api/violations` | Proctor | Lists all logged proctoring incidents and evidence metadata. |
| `POST /api/violations/log` | Candidate | Logs a real-time proctoring violation with signal source, bounding boxes, and snapshot. |
| `PATCH /api/violations/:id/review` | Proctor RBAC | Adjudicates a violation as `UPHELD` or `DISMISSED` and recalculates candidate integrity. |
| `DELETE /api/violations/:id/snapshot` | Proctor RBAC | Purges the base64 JPEG snapshot for a single violation per data retention policy. |
| `POST /api/violations/purge-snapshots` | Proctor RBAC | Bulk-purges all stored evidence snapshots across the violation registry. |
| `POST /api/verify-anti-spoof` | Public | Evaluates anti-spoof telemetry via Gemini Vision when configured, or returns `UNAVAILABLE_NEEDS_HUMAN_REVIEW`. |

---

## Getting Started

### 1. Install Dependencies
```bash
npm install
```

### 2. Start the Full-Stack Development Server
```bash
npm run dev
```
The Express + Vite server starts on `http://localhost:3000`.

### 3. Quick Demo Credentials
- **Candidate Portal:** Use the **1-Click Candidate Demo** button on the login screen (or enter Roll Number `2501920100016` and access code `pass123`), or sign in with **Google**.
- **Proctor Command Center:** Switch to the **Proctor Center** tab and use the **1-Click Demo: Chief Proctor Henderson (`PRC-801`)** button (PIN: `proctor123`), or sign in with **Google**.
