# JobTrack --- Job Application Management System

JobTrack is a full-stack portfolio project for tracking job
applications, interview stages, offers, and rejections.

## Features

-   Create, read, update, and delete job applications (CRUD)
-   Search by company or role
-   Filter by application status
-   Dashboard counts for total applications, interviews, offers, and
    rejections
-   Form validation and helpful API errors
-   SQLite persistence
-   Responsive React UI

## Tech stack

-   Frontend: React, Vite, JavaScript, CSS
-   Backend: Python, Flask, Flask-CORS
-   Database: SQLite
-   Version control: Git and GitHub

## Project structure

``` text
jobtrack-fullstack/
├── backend/
│   ├── app.py
│   └── requirements.txt
├── frontend/
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js
│   └── src/
│       ├── App.jsx
│       ├── main.jsx
│       └── styles.css
├── .gitignore
└── README.md
```

## Prerequisites

Install Python 3.10+, Node.js (LTS), and Git.

## Run the backend

Open a terminal in the project folder:

``` bash
cd backend
python -m venv .venv
```

Activate the virtual environment:

**Windows (Command Prompt):**

``` bat
.venv\Scripts\activate
```

**Windows (PowerShell):**

``` powershell
.venv\Scripts\Activate.ps1
```

**macOS/Linux:**

``` bash
source .venv/bin/activate
```

Install dependencies and start the API:

``` bash
pip install -r requirements.txt
python app.py
```

The API runs at `http://127.0.0.1:5000`. The SQLite database is created
automatically the first time the app starts.

Test the API health endpoint at `http://127.0.0.1:5000/api/health`.

## Run the frontend

Open a **second terminal** in the project folder:

``` bash
cd frontend
npm install
npm run dev
```

Open the local URL printed by Vite, usually `http://localhost:5173`.

Keep both terminals running while using the app.

## Deploy the application

The frontend and backend are separate services, so deploy them
separately. These steps use **Vercel for the React/Vite frontend** and
**Render for the Flask API**.

### 1. Prepare the frontend

The current `frontend/vite.config.js` uses a GitHub Pages-specific base
path (`/jobtrack-fullstack/`). For deployment at the root of a Vercel
domain, change the config to:

``` js
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],
  base: "/",
});
```

The frontend reads the backend address from `VITE_API_URL` in
`frontend/src/App.jsx`.

### 2. Deploy the Flask backend on Render

1.  Push the latest code to GitHub.
2.  Sign in to [Render](https://render.com/) and select **New → Web
    Service**.
3.  Connect the `jobtrack-fullstack` GitHub repository.
4.  Set the following service options:
    -   **Root Directory:** `backend`
    -   **Runtime:** Python
    -   **Build Command:** `pip install -r requirements.txt`
    -   **Start Command:** `gunicorn app:app --bind 0.0.0.0:$PORT`
    -   **Instance type:** Free (for a portfolio demo)
5.  Create the service and wait for the deployment to finish.
6.  Copy the public Render service URL and test
    `https://YOUR-RENDER-SERVICE.onrender.com/api/health`.
7.  Confirm that the API health endpoint returns a successful response.

### 3. Deploy the React frontend on Vercel

1.  Sign in to [Vercel](https://vercel.com/) and select **Add New →
    Project**.
2.  Import the same GitHub repository.
3.  Set **Root Directory** to `frontend`.
4.  Use **Vite** as the framework, `npm run build` as the build command,
    and `dist` as the output directory.
5.  Add this environment variable in the Vercel project settings:
    -   **Name:** `VITE_API_URL`
    -   **Value:** `https://YOUR-RENDER-SERVICE.onrender.com/api`
        Replace the sample host with your actual Render backend URL. Do
        not add a trailing slash after `api`.
6.  Deploy the project and copy the Vercel deployment URL.

### 4. Test the deployed application

1.  Open the Vercel frontend URL.
2.  Add a test job application and confirm it appears in the list.
3.  Change its status and confirm the dashboard counts update.
4.  Refresh the page and verify the API still returns the record.
5.  Test editing and deleting a record.
6.  If the frontend cannot connect, check the browser developer tools
    **Console** and **Network** tabs, verify `VITE_API_URL`, and review
    the Render service logs.

### Important: SQLite and free hosting

The backend currently stores data in `backend/jobtrack.db`. Render Free
web services use an ephemeral filesystem, so local SQLite data can be
lost when the service restarts, redeploys, or spins down. A free service
can also take about a minute to wake after inactivity.

Use this setup as a **portfolio/demo deployment only** and do not enter
important personal data. For durable storage, migrate the application to
a managed database such as PostgreSQL and update the backend
code/configuration. Render persistent disks require a paid service and
are not available on a Free web service.

## API endpoints

  Method   Endpoint                               Purpose
  -------- -------------------------------------- ----------------------
  GET      `/api/health`                          Check API health
  GET      `/api/applications`                    List applications
  GET      `/api/applications?search=developer`   Search company/role
  GET      `/api/applications?status=Interview`   Filter by status
  POST     `/api/applications`                    Create application
  PUT      `/api/applications/<id>`               Update application
  DELETE   `/api/applications/<id>`               Delete application
  GET      `/api/stats`                           Dashboard statistics

Example POST JSON:

``` json
{
  "company": "Example Technologies",
  "role": "Junior Full Stack Developer",
  "status": "Applied",
  "applied_date": "2026-10-24",
  "job_url": "https://example.com/jobs/123",
  "notes": "Applied through company careers page"
}
```

## Troubleshooting

-   **Frontend cannot connect:** confirm the Flask API is running
    locally or `VITE_API_URL` points to the deployed Render API.
-   **Deployed API returns an error:** check Render logs and verify the
    build and start commands.
-   **`python` not recognised:** install Python and enable "Add Python
    to PATH", or try `py app.py` on Windows.
-   **`npm` not recognised:** install Node.js LTS, then reopen your
    terminal.
-   **Port already in use:** stop the other process using the port or
    update the relevant configuration.
-   **Frontend environment variable changes do not appear:** trigger a
    new Vercel deployment after updating the variable; Vite reads
    `VITE_` variables during the build.

## Upload to GitHub

1.  Create a new, empty repository on GitHub named `jobtrack-fullstack`.
2.  In a terminal, navigate to the project root (the folder containing
    this README).
3.  Run:

``` bash
git init
git add .
git commit -m "Initial commit: build JobTrack full-stack application"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/jobtrack-fullstack.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username. If Git asks you to
authenticate, complete the browser sign-in or credential prompt. Never
upload passwords, API keys, virtual environments, `node_modules`, or the
generated SQLite database.

## Resume description

**JobTrack --- Job Application Management System \| React, Python Flask,
SQLite, REST API** - Developed a responsive full-stack application to
manage and track job applications across Applied, Interview, Offer, and
Rejected stages. - Built REST APIs with Flask to support CRUD
operations, search, status filtering, and dashboard statistics. -
Integrated React with a SQLite database for persistent storage and
implemented client-side form validation and API error handling. - Used
Git/GitHub for source control and documented local setup, deployment,
and API endpoints.

Only list features you have personally run and can explain in an
interview. Add screenshots and a deployed demo after you have tested the
project end to end.
