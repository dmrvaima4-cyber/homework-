# Week 6 — PostgreSQL + Prisma
This folder contains the Prisma schema and seed data for the same Events API. Install PostgreSQL, create database `samsung_production`, then set `DATABASE_URL` in the API `.env` file (example: `postgresql://postgres:your_password@localhost:5432/samsung_production?schema=public`).

From `week6-database/`:
```bash
npm install
npx prisma generate
npx prisma migrate dev --name init
npx prisma db seed
```
The schema stores events and users. Keep database credentials private. Prisma CLI requires a working local PostgreSQL service.
