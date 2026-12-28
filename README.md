# Photography Booking System

A photography studio dashboard for managing clients, booking pipelines, shoot dates, workflows, communications, and revenue.

**Live demo:** https://photography-booking-liart.vercel.app

## Features

- Dashboard for active bookings, pending actions, upcoming shoots, and revenue
- Booking pipeline from inquiry through completion
- Calendar view with shoot-date event cards
- Client contact details, shoot type, price, location, and notes
- Booking detail editing, workflow checklists, and communication logs
- Local persistence for bookings and activity

## Tech stack

- React 18
- Vite 4
- JavaScript (JSX)
- Browser storage; no backend required

## Run locally

```bash
npm install
npm run dev
```

Open the local URL printed by Vite.

## Production build

```bash
npm run build
npm run preview
```

The production output is generated in `dist/`.

## Project structure

```text
index.html                  Application shell
main.jsx                    React entry point
photographer-bookings.jsx   Dashboard and application logic
vite.config.js              Vite configuration
```

## Data and privacy

The app uses `window.storage` when available and falls back to browser `localStorage`. Booking data stays in the current browser environment; no account, database, or external data service is configured.
