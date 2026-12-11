# Paisa — Expense Tracker & Budget Planner

A personal finance web app (income, expenses, budgets, savings, goals, reports) in Indian rupees.
Installable on phones and laptops (PWA) and works offline. Data is stored in the browser.

## Run locally
Service workers need http, not a double-click on the file:

    python3 -m http.server 8000

Then open http://localhost:8000

## Files
- index.html — the whole app (React + Babel from CDN)
- manifest.webmanifest — app name, colours, icons
- sw.js — offline caching (change CACHE name when you update the app)
- icon-192.png, icon-512.png — app icons

## License
MIT
