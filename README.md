# Expense Tracker

A MERN course project from 2025: an income and expense tracker with JWT sign-in, a
Recharts dashboard (last-30-day spend, last-60-day income, category breakdowns), emoji-tagged
transactions, and one-click export of either ledger to Excel.

- **Backend** — Express 4 + Mongoose on MongoDB. `bcryptjs` password hashing, JWT bearer
  auth (`protect` middleware), Multer for profile-photo upload, `xlsx` for the export routes.
- **Frontend** — React 19 + Vite, Tailwind 4, React Router 7, Recharts, axios with a shared
  `axiosInstance` that attaches the token.

## Run it

```bash
# backend
cd backend
cp .env.example .env        # set MONGO_URI and a real JWT_SECRET
npm install
npm run dev                 # http://localhost:8000

# frontend
cd frontend/expense-tracker
npm install
npm run dev                 # Vite dev server; BASE_URL in src/utils/apiPaths.js points at :8000
```

## API

| Method | Route | Auth |
|---|---|---|
| POST | `/api/v1/auth/register`, `/api/v1/auth/login` | — |
| GET | `/api/v1/auth/getUser` | JWT |
| POST | `/api/v1/auth/upload-image` | — |
| GET | `/api/v1/dashboard` | JWT |
| POST / GET / DELETE | `/api/v1/income/add`, `/get`, `/:id` | JWT |
| GET | `/api/v1/income/downloadexcel` | JWT |
| POST / GET / DELETE | `/api/v1/expense/add`, `/get`, `/:id` | JWT |
| GET | `/api/v1/expense/downloadexcel` | JWT |

## Housekeeping note

The original commits tracked `node_modules`, uploaded images and a `backend/.env` holding a
MongoDB Atlas URI and a JWT secret. On 2026-09-10 the history was rewritten to drop all of
them from every commit. The Atlas account behind that URI is no longer accessible, so the
credential could not be rotated; the cluster only ever held course-project test data.
