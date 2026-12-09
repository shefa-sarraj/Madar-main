# Madar · مدار

**A school operations platform for private schools.** Madar brings admissions, attendance, staff, finance and inventory into one Arabic-first dashboard, so school admins can run their day from a single place.

![React](https://img.shields.io/badge/React-1B2A4A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-1B2A4A?style=flat-square&logo=typescript&logoColor=3178C6)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-1B2A4A?style=flat-square&logo=tailwindcss&logoColor=38BDF8)
![Supabase](https://img.shields.io/badge/Supabase-1B2A4A?style=flat-square&logo=supabase&logoColor=3ECF8E)

## Features

- **Students:** admissions, student profiles, classes and student attendance
- **Staff:** staff records, staff attendance and system access per employee
- **Finance:** payments, expenses and per-student finance tabs
- **Operations:** inventory, assets, tasks and complaints
- **Reports and dashboard** with charts and key stats
- **Multi-school:** register a school, pick the active school and manage roles and permissions
- Authentication with sign-in, password reset and protected routes
- Global search, filters, paginated data tables and an academic-year rollover

## Tech stack

| Layer | Tools |
|---|---|
| UI | React, TypeScript, Tailwind CSS, Radix UI, Lucide icons |
| Routing and data | TanStack Router, TanStack Query |
| Forms | React Hook Form, Zod |
| Backend | Supabase (auth and database) |
| Charts | Recharts |

## Getting started

```bash
npm install
npm run dev
```

Add your Supabase project URL and anon key to a `.env` file before running.

## Project structure

```
src/
  components/app/   app shell, dialogs, tables and shared UI
  routes/           pages (dashboard, students, staff, payments, reports...)
```

---

Made by [Shefa Al-Sarraj](https://github.com/shefa-sarraj)