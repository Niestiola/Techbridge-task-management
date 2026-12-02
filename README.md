# TechBridge Intern Management Platform

A responsive internship platform that brings the TechBridge landing page, eight API-backed internship tasks, progress tracking, and a searchable Challenge Hub together.

## Technologies

- HTML5 and semantic HTML
- CSS3, responsive Grid/Flexbox layouts, and inline SVG
- Vanilla JavaScript and browser Fetch API
- Node.js and Express
- REST endpoints backed by a JSON task file

No frontend frameworks or chart libraries are required.

## Features

- Landing page with direct links to the dashboard, challenges, programs, and roadmap.
- Dashboard loads task details from the Express API and displays task status, filters, search, progress totals, status breakdown, and next milestone.
- Task details open in a dialog without reloading the page.
- Task status follows **Not Started → In Progress → Completed**. Updates persist through the API and immediately refresh progress and dashboard statistics.
- A confirmed one-time course reset restores all tasks to **Not Started** before learning begins; the API locks further resets after the first task status change.
- Challenge Hub provides six challenges (three per track), expected outcomes, details dialogs, track/difficulty filters, and live search.
- Loading, retry, API failure, no-data, and no-search-match states.
- Responsive layouts, keyboard focus indicators, reduced-motion support, and accessible toast notifications.

## Run locally

Requirements: a current Node.js installation.

1. Install the backend dependencies:

   ```powershell
   cd backend
   npm install
   ```

2. Start the combined website and API:

   ```powershell
   npm start
   ```

   Open `http://localhost:3000`. Express serves the frontend and API from the same origin.

## Deploy online

Push the project to GitHub and create a Node web service on a host such as Render. Use the repository root as the service root, with:

- Build command: `npm install --prefix backend`
- Start command: `node backend/server.js`

The host provides the public port through `PORT`; the dashboard uses relative API URLs so it calls the API on the same domain as the frontend. After deployment, check the homepage, `/dashboard.html`, and `/api/tasks`.

The task and reset state are saved to JSON files. On hosts with ephemeral filesystems, these changes may be lost after a restart or redeploy; use a persistent disk or database if progress must be durable.

For the API endpoint list, request body, and accepted status values, see [backend/README.md](./backend/README.md).

## Project structure

```text
frontend/
  index.html                Landing page
  dashboard.html            Intern progress and task dashboard
  challenges.html           Searchable, filterable Challenge Hub
  internship.html           Internship roadmap
  programs.html             Program information
  script/
    script.js               Roadmap and dashboard behavior
    challenges.js           Challenge data, filtering, search, and dialogs
    notify.js               Shared accessible toast notifications
  styles/
    style.css               Shared design system and page styles
  images/                   Logos and icons
backend/
  server.js                 Express app serving frontend and REST API
  data/tasks.json           Persistent internship task records
  data/course-state.json   Persistent one-time reset lock
  README.md                 API setup and endpoint reference
```

## API summary

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/api/tasks` | List all tasks. |
| `GET` | `/api/tasks/:id` | Retrieve one task. |
| `GET` | `/api/course-state` | Check whether the course reset is still available. |
| `POST` | `/api/tasks/reset` | Reset all task statuses before learning begins. |
| `PUT` | `/api/tasks/:id` | Persist a task status and lock any future resets on the first change. |

Valid status values are `Not Started`, `In Progress`, and `Completed`.

## Verification

With the backend running, check `GET http://localhost:3000/api/tasks`, then verify the dashboard list, status filters and search, View Task dialog, status updates, and progress calculations. Stop the API to check the retryable error state, then restart it and retry. Challenge search and filters can be checked independently on `challenges.html`.

## LinkedIn portfolio presentation

Publish a post from your own LinkedIn account and tag the official TechBridge Services page there. A suggested draft:

> I built the TechBridge Intern Management Platform, bringing an internship dashboard and practical Challenge Hub into one responsive web app. Built with HTML, CSS, vanilla JavaScript, Node.js, Express, and a JSON-backed REST API. The dashboard loads eight internship tasks, supports search and status filters, and persists task progress through the API. I learned how to connect asynchronous frontend states with backend data and keep progress calculations in sync. One challenge was handling API outages without leaving the dashboard blank; I added clear error, retry, and loading states.  
>  
> Thank you to @[TechBridge Services] for the learning opportunity.

Replace the tag placeholder by selecting the official page from LinkedIn’s tagging suggestions. Add your screenshots/demo and the published post URL to the official submission form. This repository does not publish to LinkedIn or submit that form.
