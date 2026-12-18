# Dev Portfolio — Shivang Mishra

Personal developer portfolio for **Shivang Mishra** (AI & Full-Stack Developer), built as a zero-dependency static site using semantic HTML, embedded CSS, and vanilla JavaScript.

**Live Site:** https://dev-portfolio-shivang-mishra.vercel.app/

## Overview

- **Full-Viewport Scroll Stage:** Native scroll-driven page-over-page transitions across sections (`Hero`, `About`, `Skills`, `Projects`, `Experience`, `SevaKey`, `Achievements`, `Contact`) with reading dwells and a responsive mobile/reduced-motion fallback.
- **Pinned Project Showcase:** Interactive 5-slide presentation (`PeerCode`, `MediIntel`, `MindPath`, `Task Forge AI`, `ScanForge`) controlled by scroll progress, tab selectors, and Previous/Next controls.
- **Editorial UI & Theme Support:** Light mode by default with persistent Light/Dark theme switching via `localStorage`, active section scroll-spy, and mobile navigation drawer.
- **Contact & Quick Actions:** One-click email copy with toast feedback, downloadable `.vcf` vCard contact card, and back-to-top navigation.
- **Accessibility:** Keyboard focus indicators, ARIA landmarks/controls, skip-to-content link, and full `prefers-reduced-motion` support.

## Repository Structure

```text
.
├── index.html     # Complete portfolio markup, styles, and interactive scripts
├── self.jpeg      # Hero portrait image
└── favicon.ico    # Site icon
```

## Running Locally

Because the site has no build step or external dependencies, you can preview it directly by opening `index.html` in a browser or serving the folder locally:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Connect

- **LinkedIn:** https://www.linkedin.com/in/shivang-mishra20/
