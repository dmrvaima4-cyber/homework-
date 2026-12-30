# Useful commands

```bash
# Week 5 API
cd week5-api
npm install
npm run dev

# API tests
npm test

# React front end (new terminal)
cd week8-react
npm install
npm run dev

# React production build
npm run build

# PostgreSQL + Prisma
cd week6-database
cp .env.example .env
npm install
npx prisma generate
npx prisma migrate dev --name init
npx prisma db seed
```
