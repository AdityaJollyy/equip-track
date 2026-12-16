# Equip Track (AssetTrack Pro)

A full-stack IT asset tracker for companies: keep a register of employees and devices, add stock one by one or in bulk, and assign and take back devices with a full history. Built with React, Express and PostgreSQL.

The app's interface is branded **AssetTrack Pro**.

## What it does

An admin logs in and manages three things:

- **Employees**: who can receive equipment.
- **Assets**: every device, grouped by model (type, brand, model name), each with its own asset tag, serial number and purchase details.
- **Assignments**: which device is with which employee, from when, and in what condition it came back.

## Features

### Employees
- Add, edit and delete employees (employee ID, name, department, designation, email, phone).
- Search by name, employee ID, email or department (case-insensitive, debounced in the UI).
- Employee ID and email must be unique.

### Assets
- **Asset models**: define a type, brand and model name once (types: Mobile Phone, Laptop, Tablet, Monitor, Printer, Router, Other).
- **Add a single asset** with serial number, purchase date, vendor and invoice number.
- **Bulk procurement**: add many devices of one model in one go, sharing the purchase date, vendor and invoice number.
- **Automatic asset tags** by type, for example `LAP-001`, `PHN-002`, `MON-003` (`AST` for other types). Tags are generated inside a database transaction.
- **Validation rules**:
  - Serial number is required for every device.
  - IMEI is required for mobile phones.
  - Tablets must say whether they support a SIM; IMEI is required only for SIM tablets.
  - IMEI numbers must be unique.

### Assignments
- Assign an **In Stock** asset to an employee, with remarks. The asset becomes **Assigned**.
- The asset row is locked during assignment (`SELECT ... FOR UPDATE`), so the same device can't be given to two people at once.
- Return a device with its condition (Excellent, Good, Fair, Damaged, Lost) and a return note. The assignment is closed and the asset goes back to **In Stock**.
- Full list of active and past assignments.

### Admin authentication
- Admin login with email and password (bcrypt hashing).
- JWT stored in an `httpOnly`, `sameSite=strict` cookie (also accepted as a `Bearer` token).
- All employee, asset and assignment routes require login.

## Tech stack

| Part | Tools |
| --- | --- |
| Frontend | React 19, Vite 8, React Compiler, Tailwind CSS 4, React Router 7, Axios, lucide-react |
| Backend | Node.js (ES modules), Express 5, `pg` (node-postgres) with raw SQL |
| Database | PostgreSQL (set up for Supabase, works with any Postgres) |
| Auth | JSON Web Tokens, bcrypt, cookie-parser |

## Architecture

```mermaid
flowchart LR
    UI[React app] -->|Axios, cookies| API[Express API /api/v1]
    API --> AUTH[JWT middleware]
    API --> C[Controllers]
    C -->|pg Pool, raw SQL, transactions| DB[(PostgreSQL)]
```

- The database tables are created automatically from `backend/schema.sql` when the server starts.
- Tables: `admins`, `employees`, `asset_models`, `assets`, `assignments`.
- A central error handler returns every error as JSON.

## API

Base URL: `/api/v1`

| Method | Path | What it does |
| --- | --- | --- |
| POST | `/auth/register` | Create an admin |
| POST | `/auth/login` | Log in and set the auth cookie |
| POST | `/auth/logout` | Log out (auth) |
| GET | `/auth/me` | Current admin (auth) |
| GET | `/employees?search=` | List or search employees |
| POST | `/employees` | Add an employee |
| GET / PUT / DELETE | `/employees/:id` | Get, update or delete one employee |
| GET / POST | `/assets/models` | List or add asset models |
| GET | `/assets` | List assets with model details |
| POST | `/assets/single` | Add one asset |
| POST | `/assets/bulk` | Add many assets of one model |
| GET / POST | `/assignments` | List or create assignments |
| POST | `/assignments/:id/return` | Return a device |
| GET | `/health` | Health check |

## Project structure

```
equip-track/
├── backend/
│   ├── schema.sql            # Tables, run on server start
│   └── src/
│       ├── index.js          # Connects to the database, starts the server
│       ├── app.js            # Express app, routes, error handler
│       ├── db/               # pg Pool and query helper
│       ├── controllers/      # auth, employee, asset, assignment
│       ├── routes/
│       ├── middlewares/      # JWT check
│       └── utils/            # ApiError, ApiResponse, asyncHandler
└── frontend/
    └── src/
        ├── api/              # Axios instance
        ├── context/          # Auth context
        ├── components/       # layout, employees, assets, assignments, ui
        └── pages/            # Login, Employees, Assets, Assignments
```

## Getting started

### Prerequisites

- Node.js 20.19 or newer (needed by Vite 8)
- A PostgreSQL database (local or a hosted one such as Supabase)

### 1. Backend

```bash
git clone https://github.com/AdityaJollyy/equip-track.git
cd equip-track/backend
npm install
cp .env.example .env
```

Fill in `backend/.env`:

| Variable | What it is |
| --- | --- |
| `PORT` | API port (the example uses `3000`; the code falls back to `8000` if it's empty) |
| `CORS_ORIGIN` | Frontend URL allowed to call the API, for example `http://localhost:5173` |
| `DATABASE_URL` | PostgreSQL connection string |
| `JWT_SECRET` | Secret used to sign login tokens. Use a long random value. |
| `JWT_EXPIRY` | Token lifetime, for example `1d` |
| `NODE_ENV` | `development` or `production` (production makes the cookie `secure`) |

Start the API:

```bash
npm run dev
```

The tables are created on first start.

### 2. Frontend

```bash
cd ../frontend
npm install
cp .env.example .env
```

Set `VITE_API_URL` in `frontend/.env` to your API, including `/api/v1`. It must use the same port as `PORT` in the backend, for example `http://localhost:3000/api/v1`. (The example file says `8000`, so change it if your backend runs on `3000`.)

```bash
npm run dev
```

Open [http://localhost:5173](http://localhost:5173).

### 3. Create the first admin

There is no sign-up screen yet, so create an admin through the API once:

```bash
curl -X POST http://localhost:3000/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","email":"admin@example.com","password":"change-me"}'
```

Then log in with that email and password.

## Scripts

| Folder | Command | What it does |
| --- | --- | --- |
| backend | `npm run dev` | Start the API with nodemon and load `.env` |
| backend | `npm start` | Start the API with Node |
| frontend | `npm run dev` | Start the Vite dev server |
| frontend | `npm run build` | Build for production |
| frontend | `npm run preview` | Preview the production build |
| frontend | `npm run lint` | Run ESLint |

## Current limitations and what's next

- The dashboard page is a placeholder; statistics are planned.
- `POST /auth/register` is open to anyone who can reach the API. Lock it down (or remove it) after creating your admin.
- A returned device always goes back to **In Stock**, even when its condition is Damaged or Lost.
- The login cookie lasts one day, whatever `JWT_EXPIRY` is set to.
