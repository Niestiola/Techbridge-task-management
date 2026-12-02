# TechBridge Task API

The Express API serves the internship tasks stored in `data/tasks.json`.

## Run locally

From the `backend` directory, install dependencies if needed and start the server:

```powershell
npm install
npm start
```

The website and API are served together at `http://localhost:3000`. The Express server serves static files from `../frontend` and uses the hosting provider's `PORT` environment variable when deployed.

## Endpoints

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/api/tasks` | Return all internship tasks as JSON. |
| `GET` | `/api/tasks/:id` | Return one task by its numeric ID. |
| `GET` | `/api/course-state` | Report whether the one-time course reset is still available. |
| `POST` | `/api/tasks/reset` | Reset every task to `Not Started` before learning begins. |
| `PUT` | `/api/tasks/:id` | Update a task's status and save the change to `data/tasks.json`. The first status change locks future resets. |

Send a JSON body to update a task:

```json
{
  "status": "Completed"
}
```

Valid statuses are `Completed`, `In Progress`, and `Not Started`. Status values are case-sensitive. Invalid IDs or statuses return a client error; a task ID that does not exist returns `404`.

The reset is confirmed in the dashboard and is available only until a task status is first changed. The lock is persisted in `data/course-state.json`; later reset requests return `409 Conflict`.
