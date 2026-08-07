# EKCO Labs / Digital Architecture ✦

A high-performance, hardware-accelerated portfolio built to blur the line between software engineering and premium art direction. 

This repository houses the frontend architecture for EKCO Labs, featuring dynamic light/dark context switching, inertial scrolling physics, and real-time GitHub repository synchronization.

## Core Features

- **Cinematic Motion:** Built on `framer-motion` with custom raycasting to detect background colors and dynamically invert navigation text/glassmorphism in real-time.
- **Inertial Scrolling:** Integrated Lenis physics for buttery-smooth 120hz scrolling experiences without hijacking native browser accessibility.
- **Dynamic Archive:** Server-side fetching of the GitHub REST API to automatically sync and display public repositories and live deployments.
- **Hardware Acceleration:** Strict adherence to GPU-only animations (transform, opacity) to prevent layout thrashing and maintain 60fps+ performance.
- **Typography-First:** Brutalist, edge-to-edge typography utilizing responsive viewport clamping (`vw`, `svh`).

## Tech Stack

- **Framework:** [Next.js 15 (App Router)](https://nextjs.org/)
- **Language:** [TypeScript](https://www.typescriptlang.org/)
- **Styling:** [Tailwind CSS v4](https://tailwindcss.com/)
- **Animation:** [Framer Motion](https://www.framer.com/motion/)
- **Scroll Physics:** [Lenis](https://lenis.studiofreight.com/)
- **Icons:** [Lucide React](https://lucide.dev/)

## Architecture Highlights

-    `/src/components/motion`: Reusable hardware-accelerated animation primitives (`FadeIn`, `ScrollReveal`, `MagneticButton`).

 -   `/src/components/layout`: Context-aware navigation and massive typographical footers.

  -  `/src/app/work`: Automated GitHub API integration mapping public repos to the UI.

   - `/src/app/work/[slug]`: Dynamic, parallax-driven case study templates optimized for Next.js Image LCP.

© License

Designed and engineered by EKCO Labs.
