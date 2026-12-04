# Alappuzha Historic & Tourist Guide

A single-file, mobile-friendly static web app showcasing historic landmarks, backwaters, beaches, sample sightseeing routes, and regional visitor notes for Alappuzha, Kerala.

## Scope & Design
- **Informational only:** Built strictly to highlight places, historical context, and general visitor guidelines—with no booking forms, inquiries, or price quotes.
- **Single-file architecture:** Combines semantic HTML, responsive CSS (including dark mode support and a mobile bottom bar), and vanilla JavaScript in `index.html`.
- **Client-side persistence & PWA:** Saves user-selected places locally in the browser via `localStorage` and includes basic manifest/service-worker support over HTTPS.

## Live Hosting & Maintenance
Hosted statically on **GitHub Pages**. Content updates (such as adding places to `APP_DATA.places` or updating sightseeing outlines) are made directly in `index.html` and published automatically on commit.

## Disclaimer
Information is provided for general reference only; timings, access rules, and seasonal conditions can change and should be verified locally. No bookings, tour packages, or fee estimates are offered.
