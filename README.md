<div align="center">

<img src="./assets/banner.svg" alt="NIBM CodeX Countdown Banner" width="100%" />

<br />

[![Live on Vercel](https://img.shields.io/badge/Vercel-Live_Deployment-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://nibm-codex-countdown.vercel.app)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](#tech-stack)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](#tech-stack)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=111827)](#tech-stack)
[![Duration](https://img.shields.io/badge/Hackathon_Window-24_Hours-8B5CF6?style=for-the-badge)](#countdown-configuration)
[![Status](https://img.shields.io/badge/Status-Production_Ready-2EA043?style=for-the-badge)](#deployment)

</div>

---

> [!IMPORTANT]
> **Live Production Site:** [https://nibm-codex-countdown.vercel.app](https://nibm-codex-countdown.vercel.app)
> Deployed directly from the `countdown-main` directory on Vercel with zero build overhead.

---

## Overview

**NIBM CodeX Countdown** is the stage-ready countdown timer and sponsor spotlight display built for the **IEEE NIBM Hackathon**. It renders a full-viewport animated dark backdrop with gradient SVG progress rings for **Hours**, **Minutes**, and **Seconds**, and automatically transitions into scheduled fullscreen sponsor video segments while keeping a compact mini-timer in the corner.

---

## Color Palette

The interface uses a dark GitHub-inspired surface paired with high-contrast neon accents for stage projectors and dark rooms:

| Role | Hex | Swatch | Usage |
| :--- | :--- | :--- | :--- |
| Deep Obsidian | `#0d1117` | ![#0d1117](https://img.shields.io/badge/-%230d1117-0d1117?style=flat-square) | Animated background base and pill input surfaces |
| Slate Surface | `#161b22` | ![#161b22](https://img.shields.io/badge/-%23161b22-161b22?style=flat-square) | Card containers and mini-timer overlay panel |
| Electric Blue | `#58a6ff` | ![#58a6ff](https://img.shields.io/badge/-%2358a6ff-58a6ff?style=flat-square) | Primary timer digits, gradient start/end stops, focus rings |
| Neon Violet | `#a989ff` | ![#a989ff](https://img.shields.io/badge/-%23a989ff-a989ff?style=flat-square) | Midpoint gradient stop across circular progress rings |
| Emerald Green | `#2ea043` | ![#2ea043](https://img.shields.io/badge/-%232ea043-2ea043?style=flat-square) | Start action controls in the standalone timer view |
| Crimson Red | `#dc2626` | ![#dc2626](https://img.shields.io/badge/-%23dc2626-dc2626?style=flat-square) | Stop/reset controls in the standalone timer view |

---

## Key Features

| Feature | Description |
| :--- | :--- |
| **Circular SVG Progress Rings** | Smooth `stroke-dashoffset` animations for Hours, Minutes, and Seconds driven by a 1-second tick loop. |
| **Automated Sponsor Video Scheduler** | Polls scheduled timestamps across 21 hourly and half-hourly cycles, playing sponsor clips (`02.mp4` - `10.mp4`, `sample.mp4`) fullscreen. |
| **Corner Mini-Countdown** | Switches seamlessly to a compact top-right timer widget whenever a sponsor video overlay becomes active. |
| **Audio-Video Synchronization** | Aligns playback between `<video id="sponsor-video">` and `<audio id="sponsor-audio">` with automatic play/pause/end cleanup. |
| **Multiple Display Variants** | Includes the main stage display (`index.html`), an interactive card timer (`countdown/countdown.html`), and a prototype view (`src/a.html`). |

---

## Runtime Architecture

```mermaid
flowchart LR
    A["index.html<br/>Stage Entry"] --> B["updateCountdown()<br/>1s Tick Loop"]
    A --> C["checkSponsorVideo()<br/>Schedule Poller"]
    B --> D["Main SVG Rings<br/>Hours / Minutes / Seconds"]
    B --> E["Mini Overlay Rings<br/>Top-Right Corner"]
    C -->|Within Slot| F["showSponsorVideo()<br/>Fullscreen Overlay"]
    C -->|Slot Ended| G["hideSponsorVideo()<br/>Restore Stage View"]
    F --> H["src/02.mp4 .. 10.mp4<br/>and src/sample.mp4"]

    style A fill:#1e3a5f,stroke:#58a6ff,color:#e6edf3,stroke-width:2px
    style B fill:#2e1f47,stroke:#a989ff,color:#e6edf3,stroke-width:2px
    style C fill:#133a27,stroke:#2ea043,color:#e6edf3,stroke-width:2px
    style D fill:#0f2942,stroke:#38bdf8,color:#e6edf3,stroke-width:2px
    style E fill:#0f2942,stroke:#38bdf8,color:#e6edf3,stroke-width:2px
    style F fill:#3f2412,stroke:#f59e0b,color:#e6edf3,stroke-width:2px
    style G fill:#3b1830,stroke:#ec4899,color:#e6edf3,stroke-width:2px
    style H fill:#161b22,stroke:#8b949e,color:#e6edf3,stroke-width:2px
```

---

## Project Structure

```text
NIBM-CodeX-CountDown/
├── assets/
│   └── banner.svg                 # Repository header artwork
├── countdown-main/                # Vercel root directory
│   ├── index.html                 # Main stage countdown and sponsor scheduler
│   ├── README.md                  # App-level documentation
│   ├── countdown/
│   │   ├── countdown.html         # Alternate card-style countdown page
│   │   └── src/                   # Logos and event photos
│   └── src/
│       ├── 02.mp4 ... 10.mp4      # Scheduled sponsor video clips
│       ├── sample.mp4             # Featured showcase video
│       ├── test.mp4               # Additional test media
│       ├── test1.mp3              # Audio track asset
│       ├── codex.png              # CodeX primary logo
│       ├── nibm.png               # NIBM logo
│       └── a.html                 # Prototype days-countdown layout
└── README.md                      # Root documentation
```

---

## Tech Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Markup & Layout** | HTML5 + Tailwind CSS CDN | Responsive viewport layout and utility classes |
| **Visual Styling** | Custom CSS3 Keyframes + SVG | Gradient background animation and vector progress rings |
| **Timer & Scheduler** | Vanilla JavaScript (ES6) | Countdown math, DOM updates, and media slot synchronization |
| **Typography** | Google Fonts (`Inter`) | Clean numeric and label legibility on large screens |
| **Hosting** | Vercel | Static edge hosting configured with `countdown-main` as root |

---

## Countdown Configuration

> [!TIP]
> To adapt the countdown for a new hackathon date, update `startDate`, `endDate`, and the `sponsorVideos` array inside `countdown-main/index.html`.

```javascript
// countdown-main/index.html
const startDate = new Date('2025-10-25T05:30:00');
const endDate = new Date('2025-10-26T05:30:00');

const sponsorVideos = [
    { start: '2025-10-25T10:00:00', end: '2025-10-25T10:00:10', src: 'src/02.mp4' },
    // Additional scheduled time windows...
];
```

---

## Local Preview

Serve the `countdown-main` directory with any static HTTP server so relative video and image paths resolve cleanly:

```bash
git clone https://github.com/AmjadAzward/NIBM-CodeX-CountDown.git
cd NIBM-CodeX-CountDown/countdown-main
python3 -m http.server 8080
```

Then open:

- Main stage countdown: `http://localhost:8080/`
- Card countdown variant: `http://localhost:8080/countdown/countdown.html`

---

## Deployment

> [!NOTE]
> The Vercel project (`nibm-codex-countdown`) is linked to `AmjadAzward/NIBM-CodeX-CountDown` (`main` branch) with `countdown-main` set as the **Root Directory**. Every push to `main` triggers an automatic production deployment.

| Resource | Link |
| :--- | :--- |
| **Live Production URL** | [https://nibm-codex-countdown.vercel.app](https://nibm-codex-countdown.vercel.app) |
| **GitHub Repository** | [https://github.com/AmjadAzward/NIBM-CodeX-CountDown](https://github.com/AmjadAzward/NIBM-CodeX-CountDown) |
| **Interactive Variant** | [https://nibm-codex-countdown.vercel.app/countdown/countdown.html](https://nibm-codex-countdown.vercel.app/countdown/countdown.html) |

---

<div align="center">

![Footer](https://img.shields.io/badge/IEEE_NIBM-CodeX_Hackathon-58a6ff?style=for-the-badge)
![Powered by Vercel](https://img.shields.io/badge/Deployed_on-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

</div>
