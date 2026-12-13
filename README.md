# murpiano-server

A small server originally used to provide data and file uploads for my browser-based learning projects. It is kept as an example of my early backend work; the HTML Academy demos now run independently for more reliable demonstrations.

[![CI](https://github.com/murpiano/murpiano-server/actions/workflows/ci.yml/badge.svg)](https://github.com/murpiano/murpiano-server/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/murpiano/murpiano-server?color=informational)](https://github.com/murpiano/murpiano-server/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-informational)](LICENSE)

[Demo](https://murpiano-server.onrender.com)

[What you can do](#what-you-can-do)&emsp;[How it works](#how-it-works)&emsp;[Install](#install)&emsp;[API](#api)&emsp;[Testing](#testing)&emsp;[Rough edges](#rough-edges)

## What you can do

- Serve sample data for several frontend projects from one API.
- Create, read, update, and delete records stored in JSON files.
- Try project-specific photo uploads, simulated sign-in, favourites, and comments.
- Run the server locally to study or extend the request handling.

## How it works

### Learning background

This server was used while developing learning projects that needed an API. It remains a small educational backend, not a production service.

The current [Big Trip](https://github.com/murpiano/_big-trip), [Kekstagram](https://github.com/murpiano/_kekstagram), [Six Cities](https://github.com/murpiano/_six-cities), [Escape Room](https://github.com/murpiano/_escape-room), and [Camera](https://github.com/murpiano/_camera) demonstrations use bundled sample data and browser storage. They no longer need this server or the academy APIs for their default demo flows, avoiding server wake-up delays and outages.

Older project routes are retained under `cloudpix-platform`, `travel-in-comfort`, and `voyager-dashboard`. The separate [voyager-dashboard](https://github.com/murpiano/voyager-dashboard) codebase still includes configuration for this server; the independent demos above do not require it.

### JSON resources and custom routes

The server uses TypeScript, Express, and json-server. At startup, `src/core/store.ts` reads `data/<project>/<resource>.json`. Generic routes expose each resource, and writes update its JSON file. Project routers in `src/projects/` handle the custom operations before requests reach generic CRUD. Multer stores uploaded files under `public/<project>/uploads/`.

The live instance runs on Render. Its local files are temporary: restarts, redeploys, and idle shutdowns discard API changes and uploads. The committed sample data is loaded again on startup.

## Install

### For users

[Demo](https://murpiano-server.onrender.com)

Open the endpoint to see the available projects and resource paths. For a read-only example, open [`/voyager-dashboard/points`](https://murpiano-server.onrender.com/voyager-dashboard/points). This is an API returning JSON, not a graphical application. The first request after inactivity may take about a minute.

Use a local instance for experiments that change data or upload files. Do not send personal information to the public demo.

### For developers

Use Node.js 22.12 or newer and npm. CI uses Node.js 22.

```bash
git clone https://github.com/murpiano/murpiano-server.git
cd murpiano-server
npm ci
npm run dev
```

Open `http://localhost:3001/`. To compile and run the build:

```bash
npm run build
npm start
```

Compiled files are written to `dist/`. Keep `data/` and `public/` alongside the application; they are used at runtime.

## API

| Method | Path | Purpose |
|---|---|---|
| GET | `/` | List projects and resource paths |
| GET, POST | `/<project>/<resource>` | Read a collection or add a record |
| GET, PUT, PATCH, DELETE | `/<project>/<resource>/<id>` | Read, update, or delete a record |
| GET | `/public/<path>` | Read static files and uploaded images |
| POST | `/cloudpix-platform/upload` | Upload a photo in the multipart `filename` field |
| GET, POST | `/travel-in-comfort/login` | Check or create a simulated session |
| DELETE | `/travel-in-comfort/logout` | Clear the simulated session |

Custom `travel-in-comfort` routes also serve offers, favourites, and comments. Generic item routes require string IDs; existing numeric IDs are not matched by the generic implementation.

## Configuration

| Variable | Default | Purpose |
|---|---|---|
| `PORT` | `3001` | Listening port; Render supplies it |
| `DATA_DIR` | `data` | Directory containing project JSON resources |
| `PUBLIC_DIR` | `public` | Static files and upload destination |

## Testing

```bash
npm test
npm run check
npm run build
```

The 13 tests cover JSON storage, resource discovery, basic CRUD, static files, and custom-route precedence. They use temporary data directories and a local server. `npm run check` runs TypeScript checks and tests; GitHub Actions also builds the server on pull requests and pushes to `main`.

## Rough edges

- The public instance sleeps when idle and does not preserve changed data or uploads across restarts.
- Generic write routes have no authentication. Visitors share mutable demo data.
- Sign-in is simulated and stores one current session; another login replaces it.
- Uploads have no configured size or file-type limits.
- Generic CRUD assumes array resources with string IDs. Some custom resources use other shapes and depend on their project routes.
- Persistence errors are logged, but a write response does not guarantee that the file was saved.

---

<a href="https://github.com/murpiano"><img src="resources/murpiano-signature.gif" alt="Authored by murpiano" height="95"></a>
