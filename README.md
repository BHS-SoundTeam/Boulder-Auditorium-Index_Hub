# Boulder Auditorium Audio Operations Hub

An offline-ready live sound runbook, interactive CAD schematic viewer, and technical reference platform built for the **Boulder High School Auditorium** audio crew.

Designed with a low-glare, Monkeytype-inspired matte black interface (`#0a0a0a` / `#9d7cd8`), this application replaces scattered paper notes and tribal knowledge with a unified single source of truth for high-pressure rehearsals and live show operations.

---

## Core Features

### 1. Photo-Traced CAD Rack Schematics & Signal Flow Tracer
* **Interactive Vector Elevations:** Inline SVG architectural line-art traced directly from physical venue photography—covering **FOH Rack 01**, **Behringer X32 Console**, **FOH Rack 02 ("BHS" Atmos)**, **Stage Right Amplifier Racks**, and the **Black Box Soundcraft Si Expression**.
* **Callout Inspector:** Clicking any rack unit highlights the chassis with cyan selection outlines and draws horizontal elbow leader lines to technical specifications, power rules, and routing metadata.
* **Verified Signal Flow Tracer:** Visually traces audio chains step-by-step across the auditorium's physical routing loop (`Source / FOH Rack 01 → X32 Console → FOH Q-SYS DSP → Stage Snake → Amplifiers → Distributed Speakers`).

### 2. Persistent Show Runbooks
* **Production Profiles:** Pre-configured routing overrides, crew assignments, and phase-based operational checklists (*Preflight, Soundcheck, Showtime, Strike*) tailored for mainstage musicals, concerts, black box one-acts, and multi-zone events.
* **Zero-Login `localStorage` Persistence:** Checklist progress and operator field notes save automatically to each user's local device, ensuring instant offline availability in the FOH booth without authentication friction.

### 3. Live Emergency Triage Wizard
* **Symptom-to-Fix Diagnostics:** Interactive decision tree built for fast fault isolation during live shows (*Complete Silence, Dead Wireless Pack, QLab Playback Routing, System Hum/Buzz, Black Box Monitors*).

### 4. Built-In Web Audio Booth Signal Generator
* **100% Offline Test Tools:** Uses the browser's native Web Audio API to generate **Pink Noise**, **1kHz Sine Waves**, and **Left/Right Stereo Pan** checks with a safe-start output gain slider and master mute—eliminating the need for external test files.

### 5. Searchable Asset Index & 10-Chapter Technical Wiki
* **System Asset Database:** Real-time search and location filtering across all booth, stage, mobile, and Dolby Atmos hardware.
* **Split-Pane Technical Wiki:** Comprehensive documentation covering Behringer X32 gain staging, TheatreMix DCA workflows, Shure BLX4R understage RF swap protocols, and post-show shutdown procedures.

---

## Tech Stack & Deployment

* **Frontend:** React, TypeScript, Vite, Tailwind CSS
* **Audio Engine:** Native Browser Web Audio API
* **State & Persistence:** Browser `localStorage`
* **CI/CD & Hosting:** Automated build and deployment via **GitHub Actions** to **GitHub Pages**

---

## Local Development

To run the project locally on your machine:

```bash
# 1. Clone the repository
git clone https://github.com

# 2. Install dependencies
npm install --legacy-peer-deps

# 3. Start the local Vite dev server
npm run dev
```

---

*Developed by Tiarnan Stokes · 2026*
