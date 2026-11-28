# web

A three-column task board (To Do, In Progress, Done). Add tasks with the input at the top; move cards by dragging them or with the buttons on each card.

The server serves `public/` and forwards `/api/*` to the API at `API_URL` (prefix stripped). It uses `GET /tasks`, `POST /tasks` and `PATCH /tasks/{id}`.

## Run

    API_URL=http://localhost:4000 npm start

Environment: `PORT` (default 3000), `API_URL` (base URL of the task API). `GET /health` returns `{ "ok": true }`.
