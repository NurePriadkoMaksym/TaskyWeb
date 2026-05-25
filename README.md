# Tasky Web

React + TypeScript + Tailwind frontend for the Tasky backend.

## Run

```bash
npm install
npm run dev
```

The dev server proxies `/api` to `https://localhost:7055`, matching the backend HTTPS launch profile and avoiding browser CORS during local development. For a deployed API, set `VITE_API_BASE_URL` in `.env`.
