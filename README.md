# Day 28 · Task 1 — Personal Finance Tracker (State Persistence Local Storage)

Production-ready **Personal Finance Tracker** app handling **80,000 records**.

## Run in One Command
```bash
npm start
```
Then open `http://localhost:3053`.

## Measured Performance
- **Test Suite (`npm test`, 2 tests including 80,000 records):** `920.2 ms`

## Security & CI
- Hardened `server.js` headers (`nosniff`, `DENY`), XSS query checks, and GitHub Actions CI (`.github/workflows/ci.yml`).
