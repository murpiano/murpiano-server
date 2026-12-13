# murpiano-server

A small server originally used to provide data for my browser-based learning projects. It is kept as an example of my early backend work; the HTML Academy demos now run independently for more reliable demonstrations.

[![CI](https://github.com/murpiano/murpiano-server/actions/workflows/ci.yml/badge.svg)](https://github.com/murpiano/murpiano-server/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/murpiano/murpiano-server?color=informational)](https://github.com/murpiano/murpiano-server/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-informational)](LICENSE)

[Demo](https://murpiano-server.onrender.com)

[What you can do](#what-you-can-do)&emsp;[How it works](#how-it-works)&emsp;[Install](#install)&emsp;[API](#api)&emsp;[Testing](#testing)&emsp;[Rough edges](#rough-edges)

## What you can do

- Serve sample data for several frontend projects from one API.
- Create, read, update, and delete records stored in JSON files.
- Add a local JSON resource without writing a project-specific route.
- Run the server locally to study or extend the request handling.

## How it works

### Learning background

This server was used for [Big Trip](https://github.com/murpiano/_big-trip), [Kekstagram](https://github.com/murpiano/_kekstagram), [Six Cities](https://github.com/murpiano/_six-cities), [Escape Room](https://github.com/murpiano/_escape-room), and [Camera](https://github.com/murpiano/_camera).

Their current demonstrations use bundled sample data and browser storage. They no longer need this server or the academy APIs for their default demo flows, avoiding server wake-up delays and outages. The repository is retained as a learning example; project-specific implementations and datasets have been removed.

### JSON resources

The server uses TypeScript, Express, and json-server. At startup, `src/core/store.ts` reads `data/<project>/<resource>.json`. Generic routes expose each resource, and writes update its JSON file. Files placed in `public/` are available under `/public/`.

The repository starts with no project datasets, so its root responds with `{"projects":{}}`. Add a JSON resource locally and restart the server to expose it.

The live instance runs on Render. Its local files are temporary: restarts, redeploys, and idle shutdowns discard API changes. Data available on startup comes from the deployed files.

## Install

### For users

[Demo](https://murpiano-server.onrender.com)

Open the endpoint to inspect the project index. The index is empty until datasets are added. This is an API returning JSON, not a graphical application. The first request after inactivity may take about a minute.

Use a local instance for experiments that change data. Do not send personal information to the public demo.

### For developers

Use Node.js 22.12 or newer and npm. CI uses Node.js 22.

```bash
git clone https://github.com/murpiano/murpiano-server.git
cd murpiano-server
npm ci
npm run dev
```

Open `http://localhost:3001/`. To try a resource, stop the server, create `data/demo/items.json` with the following content, then start it again:

```json
[{ "id": "first", "title": "Example" }]
```

Open `http://localhost:3001/demo/items` or `http://localhost:3001/demo/items/first`.

To compile and run the build:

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
| GET | `/public/<path>` | Read static files |

## Configuration

| Variable | Default | Purpose |
|---|---|---|
| `PORT` | `3001` | Listening port; Render supplies it |
| `DATA_DIR` | `data` | Directory containing project JSON resources |
| `PUBLIC_DIR` | `public` | Directory served under `/public/` |

## Testing

```bash
npm test
npm run check
npm run build
```

The 13 tests cover JSON storage, resource discovery, basic CRUD, static files, and rejection of writes to unknown projects. They use temporary data directories and a local server. `npm run check` runs TypeScript checks and tests; GitHub Actions also builds the server on pull requests and pushes to `main`.

## Rough edges

- The public instance sleeps when idle and does not preserve changed data across restarts.
- Generic write routes have no authentication. Visitors share mutable demo data.
- Generic CRUD assumes array resources with string IDs. Numeric IDs are not matched by the item routes.
- Persistence errors are logged, but a write response does not guarantee that the file was saved.

---

<a href="https://github.com/murpiano"><img src="resources/murpiano-signature.gif" alt="Authored by murpiano" height="95"></a>
