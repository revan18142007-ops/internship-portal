# InternHub — Production-Ready Internship Portal

A beginner-friendly full-stack internship portal built with HTML, CSS, vanilla JavaScript, Node.js, Express and SQLite. It includes searchable internship listings, a validated application form, persistent storage, health checks, security headers, rate limiting and automated API tests.

## Features

- Responsive layout for mobile, tablet and desktop.
- Search internships by role, company or location.
- Filter by category.
- Load API data with loading, empty, retry and failure states.
- Submit an application with client-side and server-side validation.
- Store internships and applications in SQLite.
- Health endpoint at `/api/health`.
- JSON request logging, Helmet security headers and API rate limiting.
- Automated regression tests using Node's test runner and Supertest.
- Accessible labels, keyboard focus styles, skip link and reduced-motion support.

## Requirements

- Node.js 20 or newer
- npm

## Run locally

1. Download and extract this repository.
2. Open a terminal in the project folder.
3. Install dependencies:

   ```bash
   npm install
   ```

4. Start the application:

   ```bash
   npm start
   ```

5. Open `http://localhost:3000`.

The SQLite database is created automatically in the `data/` folder and sample internships are inserted on first run.

For automatic restart while developing:

```bash
npm run dev
```

## API

### `GET /api/health`

Returns service and database health.

Example response:

```json
{
  "status": "ok",
  "database": "connected",
  "timestamp": "2026-01-01T10:00:00.000Z"
}
```

### `GET /api/internships`

Query parameters:
- `search` — searches title, company and location.
- `category` — category filter; use `All` for all categories.
- `page` — page number (default 1).
- `limit` — results per page (default 10, maximum 20).

### `POST /api/applications`

JSON body:

```json
{
  "internshipId": 1,
  "fullName": "Example Applicant",
  "email": "applicant@example.com",
  "phone": "+91 9876543210",
  "resumeUrl": "https://example.com/resume.pdf",
  "coverNote": "I am interested in this opportunity."
}
```

The server validates all fields and returns field-level errors with HTTP 400 when input is invalid. A successful application returns HTTP 201 and an application reference number.

## Run checks

```bash
npm run check
npm test
```

The test suite covers health status, seeded listings, search, invalid application data and successful application persistence.

## Deployment

This project uses a local SQLite database file. For a simple Node hosting service that supports persistent disks, deploy the repository using the provider's Node.js web-service option:

- Build command: `npm install`
- Start command: `npm start`
- Environment variable: `NODE_ENV=production`
- Health-check path: `/api/health`

**Important:** Attach a persistent disk and set up a writable data directory before using this SQLite version in production. Ephemeral hosting filesystems can reset the database on redeploy. For multi-instance production deployments, migrate the database to managed PostgreSQL.

After deployment, verify:
- The homepage loads over HTTPS.
- `/api/health` returns `status: ok`.
- Search and category filters work.
- A test application is accepted.
- The live URL works in a private/incognito browser window.

## Security and quality checklist

- [x] Helmet adds security-related HTTP headers.
- [x] API requests are rate-limited.
- [x] JSON request body size is limited.
- [x] Server-side input validation is applied before database writes.
- [x] SQL statements use parameterized queries.
- [x] Frontend renders user-facing text with HTML escaping.
- [x] Health endpoint checks database connectivity.
- [x] Structured logs record startup, errors and application submissions without logging applicant contact details.
- [x] Tests cover key API and validation paths.
- [ ] Configure HTTPS and persistent storage on the deployment host.
- [ ] Run Lighthouse and an external security scan against the deployed URL.
- [ ] Record a short walkthrough video and add its URL below.

## Engineering decisions

1. **Vanilla frontend:** keeps the project framework-free and demonstrates semantic HTML, CSS layout and DOM-based rendering.
2. **Express REST API:** separates presentation from data access and provides a simple API contract.
3. **SQLite:** makes local setup straightforward and stores applications between restarts. A managed PostgreSQL database is recommended for a scaled, multi-instance deployment.
4. **Server-side validation:** browser checks improve usability, but the API is the trusted validation boundary.
5. **Parameterized SQL:** prevents user input from being interpreted as SQL syntax.
6. **Health and logs:** make service status and important events observable.
7. **Automated tests:** provide repeatable regression checks for the most important API paths.

## Evidence to add before submission

Create a `screenshots/` folder and add:
- `desktop-home.png`
- `mobile-home.png`
- `search-filter.png`
- `application-success.png`
- `health-check.png`
- `test-results.png`

Then replace the placeholders below:

- Live application: `ADD_DEPLOYED_URL`
- Walkthrough video: `ADD_VIDEO_URL`
- GitHub repository: `ADD_PUBLIC_REPOSITORY_URL`

## Project structure

```text
internship-portal/
├── public/
│   ├── index.html
│   ├── styles.css
│   └── app.js
├── test/
│   └── portal.test.js
├── data/                 # created automatically at runtime
├── .env.example
├── .gitignore
├── package.json
├── README.md
└── server.js
```
