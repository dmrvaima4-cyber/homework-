# Samsung Production — MIS 457 Web-Based Application Programming Labs

A single, runnable project that brings together the practical work covered in the uploaded Week 1–10 lab guide. The campus/club branding has been changed to **Samsung Production** and the app is framed as an internal production-events dashboard.

## Project map
- `week1-git/` — starter HTML page and Git workflow notes.
- `week2-html-css/` — responsive event listing, semantic HTML, accessible registration form.
- `week3-javascript/` — interactive to-do/task list (add, complete, delete, filter).
- `week4-fetch/` — fetch production events from the public API and render loading/error states.
- `week5-api/` — Express REST API with CRUD routes and validation.
- `week6-database/` — Prisma schema and PostgreSQL seed/migration setup.
- `week8-react/` — React + TypeScript front end, routes, event details, create/delete.
- `week9-auth/` — registration/login, hashed passwords, JWT-protected mutations, XSS-safe rendering.
- `week10-tests/` — Vitest unit tests and Supertest API tests.
- `docs/` — lab-by-lab checklist and submission notes.

> The provided course PDF includes Weeks 1–6 and 8–10 (there is no Week 7 lab section in the uploaded file). Week 1's GitHub account creation, real repository push, and browser DevTools observations must be completed on your own machine/account; they cannot be truthfully pre-completed in a project archive.

## Quick start (Mac / Windows)
1. Install Node.js 20+ and PostgreSQL 14+.
2. Extract this ZIP.
3. Open the extracted `Samsung_Production_Labs` folder in VS Code.
4. In Terminal:
   ```bash
   cd week5-api
   npm install
   cp .env.example .env
   npm run dev
   ```
5. For the React app, open a second terminal:
   ```bash
   cd week8-react
   npm install
   npm run dev
   ```
6. The UI uses the API at `http://localhost:3000`. To use the database-backed API, follow `week6-database/README.md` and then `week9-auth/README.md`.

## Important
- This is a complete learning project, not a claim that your GitHub account, local PostgreSQL service, or DevTools evidence has been configured.
- Change `.env` secrets before any real deployment. Do not publish real passwords or JWT secrets.
