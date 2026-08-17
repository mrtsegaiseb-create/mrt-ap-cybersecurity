# AP Cybersecurity — Unit 1: The Human Perimeter

A modern, static site presenting five complete AP Cybersecurity lesson plans
(Lessons 1.1–1.5): social engineering, suspicious logins, public networks,
AI-based attacks, and AI in defense. Each lesson lives on its own page with a
sticky section index, student handouts, speaker's cues (DO / SAY / ASK),
assessments with answer keys, and a one-click **Print / PDF** export.

## Unit arc

> **People → Places → Pipes → Machines → Guardians**
> Every lesson ends with a defensible habit students can use the same day.

## Tech

- **React 19 + Vite + TypeScript**
- **Tailwind CSS v4**
- **react-router-dom** for client-side routing (one page per lesson)

## Develop

```bash
npm install
npm run dev      # local dev server
npm run build    # production build → dist/
npm run preview  # preview the production build
```

## Deploy to Netlify

This repo is Netlify-ready. Two options:

**Option A — Drag & drop**
Run `npm run build` and drop the generated `dist/` folder onto Netlify.

**Option B — Git connect**
Connect the repo and Netlify will use `netlify.toml` automatically:

- Build command: `npm run build`
- Publish directory: `dist`
- SPA fallback (`/* → /index.html`) is configured in both `netlify.toml`
  and `public/_redirects`, so deep links like `/lessons/1-1` resolve cleanly.

## Routes

| Path             | Page                            |
| ---------------- | ------------------------------- |
| `/`              | Unit home (arc + lesson grid)   |
| `/lessons/1-1`   | 1.1 Understanding Social Eng.   |
| `/lessons/1-2`   | 1.2 Suspicious Website Logins   |
| `/lessons/1-3`   | 1.3 Public Networks             |
| `/lessons/1-4`   | 1.4 AI-Based Attacks            |
| `/lessons/1-5`   | 1.5 AI in Cyber Defense         |

## Content model

All lesson content is data-driven in `src/lib/lessons.ts`. Edit that one file to
revise wording, add a lesson, or tweak objectives — the UI updates everywhere.
