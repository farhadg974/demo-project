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

### Running the frontend on a different port

Vite supports this natively via `--port`:

```
npm run dev -- --port 5180
```

Both can be combined:

```
BACKEND_PORT=5000 npm run dev -- --port 5180
```

## webmux

See `.webmux.yaml` for the webmux profiles:

- `slim` — just the agent pane
- `full` — agent + backend + frontend panes, with the frontend automatically pointed at the backend's assigned port
