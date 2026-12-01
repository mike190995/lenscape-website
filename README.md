# LENSCAPE — Commercial Media Production & Interactive Portfolio Platform

[![Vite](https://img.shields.io/badge/Bundler-Vite-646CFF?style=flat-square&logo=vite)](https://vitejs.dev)
[![GSAP](https://img.shields.io/badge/Animation-GSAP_ScrollTrigger-88CE02?style=flat-square&logo=greensock)](https://greensock.com)
[![Docker](https://img.shields.io/badge/Container-Docker_Alpine-2496ED?style=flat-square&logo=docker)](https://hub.docker.com)
[![Google Cloud Run](https://img.shields.io/badge/Platform-Google_Cloud_Run-4285F4?style=flat-square&logo=google-cloud)](https://cloud.google.com/run)

The digital showcase and production agency platform for **LENSCAPE Company Ltd**, a commercial photography and video production studio specializing in high-end brand assets, commercial campaigns, and dynamic event media.

---

### Architectural Highlights

- **Asymmetrical Bento Grid Architecture:** Custom grid system featuring dynamic card spans, high-contrast typography, and smooth CSS perspective transforms.
- **Micro-Motion & Scroll Dynamics:** Integrated with **GSAP (ScrollTrigger)** and **Lenis Smooth Scroll** with custom cubic-bezier easing for fluid, non-blocking visual reveals.
- **Client Conversion & Booking Engine:** Multi-step project inquiry flow (`booking.js`, `booking-logic.js`) calculating dynamic service estimates and routing leads into a Google Apps Script pipeline.
- **Zero-Shift Responsive Collapse:** Rigorous single-column collapse under 768px (`min-h-[100dvh]`) preventing layout shift across mobile viewports, paired with touch-optimized drawer navigation (`mobile-nav.js`).

---

### Tech Stack

- **Core:** HTML5, CSS3 Custom Properties, Modern ES6+ JavaScript
- **Motion & Dynamics:** GSAP, ScrollTrigger, Lenis Smooth Scroll
- **Bundler:** Vite
- **Integrations:** Google Apps Script Webhooks (Lead Ingestion)
- **Deployment:** Docker (Nginx Alpine) on Google Cloud Run Gen2

---

### Local Development

```bash
# 1. Install dependencies
npm install

# 2. Run local development server
npm run dev

# 3. Build optimized production assets
npm run build
```

---

<div align="center">
  <sub>Engineered for visual impact, high conversion, and fluid mobile ergonomics.</sub>
</div>