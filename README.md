# Kairos Project — "CodeBase" Landing Page

A single-page landing site for **CodeBase**, a "30 Days of Code with VickyJay" coding
challenge, built with Next.js and Tailwind CSS. It is a static marketing page: a hero
inviting visitors to join the challenge and a four-card "How it Works" section, wrapped
in a navbar and footer. There is no sign-up flow, challenge content, or backend behind
it.

## Overview

The App Router root layout (`app/layout.jsx`) sets the page metadata ("CodeBase — 30 days
of code with vickyjay"), loads the Geist fonts, and renders the navbar and footer around
the page. The only route (`app/page.jsx`) stacks two components: `Hero` and `Features`.
The navbar is the sole client component — it needs `useState` for the mobile menu; the
rest is server-rendered static markup decorated with `react-icons`.

## What's on the page (verified in code)

- **Navbar** — fixed, blurred bar with the CodeBase wordmark, LogIn/SignUp buttons, and
  a collapsible mobile menu
- **Hero** — "Do you want to become a 10X developer?? join the 30 days of code with
  vicky jay!" headline, supporting copy, a Join Us button, and decorative floating icons
- **Features ("How it Works")** — four cards: Daily Coding Challenges, Project-Based
  Learning, Community Support, Expert Mentorship
- **Footer** — brand blurb, quick links, and social/connect links (all `href="#"`)

The LogIn, SignUp, and Join Us buttons are presentational — they have no handlers,
routes, or forms attached.

## How it fits together

```mermaid
flowchart TD
    Layout["app/layout.jsx - metadata, Geist fonts"] --> Navbar["Navbar - client component, mobile menu state"]
    Layout --> Page["app/page.jsx - only route"]
    Layout --> Footer["Footer - placeholder links"]
    Page --> Hero["Hero - headline + Join Us button"]
    Page --> Features["Features - four challenge cards"]
    Hero --> Button["components/Button.jsx - reusable hover styles"]
    Navbar --> Button
```

## Tech stack

- Next.js 15 (App Router, Turbopack dev server), React 19
- Tailwind CSS 4 (via `@tailwindcss/postcss`)
- `react-icons` for decorative and UI icons
- ESLint 9 with `eslint-config-next`

## Project structure

```text
app/
  layout.jsx       Root layout: metadata, fonts, navbar, footer
  page.jsx         Home page (Hero + Features)
  globals.css      Tailwind entry and global styles
components/
  Navbar.jsx       Fixed nav with mobile menu (client component)
  Hero.jsx         Headline, copy, call to action
  Features.jsx     "How it Works" card grid
  Footer.jsx       Footer with placeholder links
  Button.jsx       Reusable button with hover colour props
next.config.mjs    Next.js configuration
```

## Running it

```bash
npm install
npm run dev     # next dev --turbopack
npm run build   # production build
npm run start   # serve the production build
npm run lint    # next lint
```

No environment variables are needed — the page makes no API calls.

## What I practised

- Next.js App Router basics: root layout, metadata, `next/font`, and the
  server/client component boundary (only the navbar opts into `"use client"`)
- Building a responsive marketing page with Tailwind utility classes
- Extracting a reusable `Button` component with configurable hover styling

## Limitations

- **Static landing page only** — no authentication, enrolment, challenge content, or
  community features exist in this repo
- All calls to action and footer links are placeholders (`href="#"` / no handler)
- Single route; no tests
- The repo name (`kairos-project`) doesn't match the product name on the page (CodeBase)
