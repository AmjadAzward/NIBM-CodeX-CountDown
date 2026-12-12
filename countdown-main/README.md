<div align="center">

<img src="../assets/banner.svg" alt="NIBM CodeX Countdown Banner" width="100%" />

<br />

[![Live on Vercel](https://img.shields.io/badge/Vercel-Live_Deployment-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://nibm-codex-countdown.vercel.app)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](#project-overview)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](#project-overview)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=111827)](#project-overview)
[![Status](https://img.shields.io/badge/Status-Production_Ready-2EA043?style=for-the-badge)](#deployment)

</div>

---

## Project Overview

This directory (`countdown-main`) is the Vercel deployment root for the **IEEE NIBM CodeX Hackathon** stage countdown application. It delivers a full-screen animated countdown timer with gradient SVG progress rings (`index.html`), scheduled sponsor video overlays (`src/*.mp4`), and an interactive card timer view (`countdown/countdown.html`).

> [!TIP]
> See the [root README](../README.md) for the complete architecture diagram, color palette table, and configuration guide.

## Entry Points

| File | Route on Vercel | Description |
| :--- | :--- | :--- |
| `index.html` | `/` | Primary 24-hour stage countdown with automated sponsor video scheduler |
| `countdown/countdown.html` | `/countdown/countdown.html` | Alternate card layout with NIBM and CodeX branding |
| `src/a.html` | `/src/a.html` | Prototype days-countdown layout with sponsor grid |

## Deployment

- **Live URL:** [https://nibm-codex-countdown.vercel.app](https://nibm-codex-countdown.vercel.app)
- **Root Directory:** `countdown-main`
- **Production Branch:** `main`
