# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:


## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.

# How to run the project

This repository contains a `backend` (Express + MongoDB) and a `frontend` (Vite + React).

Prerequisites
- Node.js (v18+ recommended)
- npm (or yarn/pnpm)
- A MongoDB connection (URI)

1) Prepare backend environment
- Copy the example env and fill real values:

```powershell
Copy-Item backend\.env.example backend\.env
# Edit backend\.env and set at minimum:
# DB_URL, STREAM_API_KEY, STREAM_API_SECRET, CLERK_PUBLISHABLE_KEY, CLERK_SECRET_KEY, INNGEST_EVENT_KEY, INNGEST_SIGNING_KEY, CLIENT_URL
```

2) Install backend dependencies and start backend

```powershell
cd backend
npm install
node src/server.js
```

The backend will print errors if required env vars are missing. A common error is:

```
Error: STREAM_API_KEY or STREAM_API_SECRET is missing.
```

This means you must set `STREAM_API_KEY` and `STREAM_API_SECRET` in `backend/.env` (see `backend/.env.example`).

3) Install frontend dependencies and start frontend

```powershell
cd frontend
npm install
npm run dev
```

The frontend uses Vite. Open the address printed by Vite (default: http://localhost:5173).

Notes and troubleshooting
- If the backend fails to connect to MongoDB, verify `DB_URL` in `backend/.env`.
- If you see JWT or Stream SDK errors similar to `secretOrPrivateKey must have a value`, it means the Stream secret is missing; set `STREAM_API_SECRET`.
- If you want me to populate a `.env` with placeholder values to help test startup, I can do that (won't include real secrets).

If you want, I can also add a combined root README with these steps. 
