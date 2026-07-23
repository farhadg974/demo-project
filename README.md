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

### Pointing the frontend at a different backend port

The backend port is configurable at startup (`PORT=5000 npm run dev` in `backend/`).
To match, tell the frontend which port to proxy `/api` to:

```
BACKEND_PORT=5000 npm run dev
```
