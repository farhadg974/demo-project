# Todo App (webmux demo)

A minimal todo app split into two independent pieces, so work can be parallelized:

- `backend/` — Express API, in-memory store (`GET/POST /api/todos`, `PATCH/DELETE /api/todos/:id`), port 4000
- `frontend/` — React (Vite) UI, port 5173, proxies `/api` to the backend

## Run

```
cd backend && npm install && npm run dev
```

```
cd frontend && npm install && npm run dev
```

Then open http://localhost:5173
