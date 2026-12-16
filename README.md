<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:059669,100:06b6d4&height=170&section=header&text=FitPulse%20Showcase&fontSize=40&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Interactive%20Product%20Demos%20%2B%20System%20Architecture&descAlignY=58&descSize=15" width="100%" alt="FitPulse Showcase Header" />
</div>

<p align="center">
  <a href="https://fitpulse-api-c7dp.onrender.com/">
    <img src="https://img.shields.io/badge/Live_App-fitpulse--api.onrender.com-10B981?style=for-the-badge&logo=render&logoColor=white" alt="FitPulse Live App" />
  </a>
  <a href="https://www.linkedin.com/in/rohitsharma6359/">
    <img src="https://img.shields.io/badge/LinkedIn-rohitsharma6359-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <img src="https://img.shields.io/badge/Core_Repo-Private_Production_Code-0f172a?style=for-the-badge&logo=github" alt="Private Core Code" />
  <img src="https://img.shields.io/badge/Stack-Java_21_%7C_Spring_Boot_%7C_React_19_%7C_PostgreSQL-10B981?style=for-the-badge" alt="Tech Stack" />
</p>

> **Note:** This repository contains **public UI/UX prototypes, interactive product demos, and high-level architecture documentation** for **FitPulse**. The proprietary backend, frontend application source code, and database schemas remain in a separate private repository.

---

### Interactive Demos *(Hosted via GitHub Pages)*

Once **GitHub Pages** is enabled on this repository (`Settings → Pages → main / (root)`), every prototype below runs live in any browser:

1. **Coach Hub — 20+ Client Scalability Demo (`trainer-roster-demo.html`)**
   - Compares **Master–Detail Split View** vs. **Paginated Table + Slide-Over Drawer** across Desktop & Mobile (`390px`) viewports using simulated athlete data.
2. **Commercial Gym Partner Portal & QR Check-In (`gym-partner-demo.html`)**
   - Live gym-name customization, Front-Desk Reception QR poster, **Tap-to-Check-In attendance counter**, 7-day inactive churn alerts, and 3-Mode isolation overview (B2C · Trainer · Partner Gym).
3. **1-Page Printable Gym Partner Brief (`partner-overview.html`)**
   - Clean A4 Print/PDF product overview designed for gym partner onboarding meetings.

---

### High-Level Architecture Overview

```mermaid
flowchart LR
    Member["Web / Android App (React + Capacitor)"] --> Gateway["Spring Boot API + RBAC"]
    Coach["Trainer Split-View Portal"] --> Gateway
    Gateway --> Cache["7-Day Plan Cache & Deterministic Macro Engine"]
    Gateway --> Guard["Bucket4j Rate Limits + Resilience4j Circuit Breakers"]
    Guard --> AI["Multi-Provider AI Routing (Groq · Gemini · Cloudflare · OpenRouter)"]
    Gateway --> DB["PostgreSQL (Tenant-Isolated Data & Telemetry)"]
```

### Core Engineering Highlights
- **Resilient AI Orchestration:** Automatic failover across 4 LLM providers on `429`/timeout/`5xx` with token limits, daily/monthly budget caps, and deterministic BMR/TDEE/macro formulas.
- **Multi-Tenant Design:** Supports solo users, independent coaches, and commercial gym partners with clean tenant isolation and role-based access control.
- **Cross-Platform Delivery:** Single React + TypeScript UI bundled for Web, Safari PWA, and native Android (`Capacitor`).

---

Built by **Rohit Sharma** (`Gandhinagar, India`) · [sharmarohit635959@gmail.com](mailto:sharmarohit635959@gmail.com)
