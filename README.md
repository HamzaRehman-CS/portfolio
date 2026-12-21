<div align="center">

<h1>Hamza Rehman — Portfolio &amp; Content Studio</h1>

<p>Interactive developer portfolio paired with a server-authenticated CMS studio featuring Three.js/GSAP motion, live draft-to-publish workflows, and cloud persistence.</p>

<p>![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white) ![Vercel](https://img.shields.io/badge/Deployed_on-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)</p>

<p><a href="https://hamza-rehman.vercel.app"><strong>Live Demo &rarr; hamza-delta.vercel.app</strong></a></p>

<p>Built and maintained by <strong>Hamza Rehman</strong> (<a href="https://github.com/HamzaRehman-CS/portfolio">HamzaRehman-CS/portfolio</a>).</p>

<p><a href="#key-highlights">Highlights</a> · <a href="#tech-stack">Tech Stack</a> · <a href="#project-structure">Project Structure</a> · <a href="#getting-started">Getting Started</a></p>

</div>

---

## Overview

My personal portfolio website with five curated public views (**Home**, **Work**, **About**, **Expertise**, and **Contact**) backed by a private `/admin` content studio for managing profile metadata, projects, galleries, certificates, skills, résumé PDFs, and inbox messages without editing code.

## Key Highlights

- **Interactive Visuals & Motion:** Built with **Three.js / React Three Fiber**, **GSAP**, **Lenis** smooth scrolling, interactive particle typography, and full `prefers-reduced-motion` support.
- **Built-In Content Studio (`/admin`):**
  - Edit profile, navigation, accent color, sections, projects, experience, and skills
  - Upload optimized images (PNG, JPEG, WebP) and PDF résumés
  - Live draft preview with atomic **Publish changes** updates across tabs
  - Private contact-form inbox
- **Security Hardening:** Salted `scrypt` password hashing, constant-time verification, `HttpOnly`/`SameSite`/`Secure` cookies, CSRF & origin validation, rate limiting, and atomic writes.
- **Flexible Deployment:** Runs locally with Node.js + Docker volume support, or serverlessly on **Vercel** with **Supabase** or **Upstash Redis**.

## Tech Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| Frontend | **React, TypeScript, Vite, Tailwind CSS** | Responsive multi-view portfolio and admin studio |
| UI Components | **Radix UI, Lucide React, Recharts, Zod** | Accessible dialogs, forms, validation, and visuals |
| 3D & Animation | **Three.js, `@react-three/fiber`, GSAP, Lenis** | High-performance interactive visuals and smooth scroll |
| Backend & API | **Node.js 24, Serverless API (`api/portfolio.mjs`)** | Authentication, CMS persistence, and file uploads |
| Storage | **Supabase (Recommended) / Upstash Redis / Local Disk** | Durable published content, sessions, and media |

## Project Structure

```text
portfolio/
├── api/          # Vercel serverless API function
├── public/       # Static assets
├── scripts/      # Cloud migration utilities
├── server/       # Local Node.js API server
├── src/          # React + TypeScript frontend & admin studio
├── Dockerfile    # Container deployment configuration
└── vercel.json   # Vercel routing setup
```

## Getting Started

```bash
git clone https://github.com/HamzaRehman-CS/portfolio.git
cd portfolio
npm ci
npm run dev
```

Copy `.env.example` to your private environment file and configure `ADMIN_PASSWORD` (and `SUPABASE_*` or `UPSTASH_*` for cloud deployments). Visit `http://localhost:5173` for development or run `npm test && npm run build` to verify production builds.

---

<div align="center">
  <sub>Built by <a href="https://github.com/HamzaRehman-CS">Hamza Rehman</a> · <a href="https://hamza-rehman.vercel.app">Portfolio</a> · <a href="https://hamza-rehman.vercel.app">Live Demo</a></sub>
</div>
