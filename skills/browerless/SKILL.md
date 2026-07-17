---
name: browserless-api
description: Use the local Browserless API and Swagger docs at http://localhost:3939/docs/ for screenshots, PDFs, scraping, downloads, workspace files, and session/worker inspection. Use when calling the local browserless service, writing curl examples, debugging request shapes, or working with the persisted workspace and user-data volumes in this repo.
---

# Browserless API

Use this skill when the task involves the local Browserless service exposed by this repo.

## Local setup assumptions

This repository's compose setup exposes Browserless at:

- `http://localhost:3939`
- Swagger UI: `http://localhost:3939/docs/`

This repo also persists two bind mounts:

- workspace files: `./_volumes/browserless-workspace` -> `/usr/src/app/workspace`
- browser profile data: `./_volumes/browserless-user-data` -> `/usr/src/app/user-data`

The compose file sets:

- `DEFAULT_USER_DATA_DIR=/usr/src/app/user-data`
- `WORKSPACE_DELETE_EXPIRED=false`

So browser profile state is persistent by default, and workspace files are not auto-cleaned.

## How to work with the API

1. Treat `http://localhost:3939/docs/` as the first-stop reference.
2. If Swagger UI is unavailable or incomplete, use the source-backed definitions in this repo:
   - `../../src/swagger/index.ts`
   - `../../src/swagger/query-params.ts`
   - `../../src/schemas.ts`
   - `../../src/routes.ts`
   - `../../src/apis/download.ts`
3. Prefer small `curl` examples with explicit JSON bodies.
4. If `TOKEN` is configured, include it as a `token` query parameter unless the user asks for another auth style.
5. When a task involves downloads or saved files, check whether it should use:
   - the `/workspace` APIs for persisted files, or
   - the `/download` API for one-shot streamed downloads.

## Common query parameters

These appear across the live browser APIs:

- `blockAds`
- `headless`
- `ignoreHTTPSErrors`
- `slowMo`
- `stealth`
- `userDataDir`
- `pause`
- `trackingId`
- `keepalive`
- `token`
- any query parameter starting with `--` is passed through as a Chrome flag

Notes:

- `trackingId` is important when correlating workspace files and sessions.
- `userDataDir` can override the default persistent profile path for a request.
- `pause=true` is useful for debugger-oriented flows.

## Endpoint groups

### Management APIs

- `GET /config`
- `GET /pressure`
- `GET /metrics`
- `GET /metrics/total`
- `GET /sessions`
- `GET /kill/{id}`
- `GET /kill/all`

Use these for inspection, operational status, and session cleanup.

### Workspace APIs

- `GET /workspace`
- `POST /workspace`
- `GET /workspace/{fileId}`
- `DELETE /workspace/{fileId}`

Use these when the task is about persisted files in `./_volumes/browserless-workspace`.

### Browser task APIs

- `POST /content`
- `POST /screenshot`
- `POST /pdf`
- `POST /scrape`
- `POST /download`
- `POST /function`
- `POST /stats`
- `POST /screencast`

### Chrome-compatible inspection APIs

- `GET /json/version`
- `GET /json/protocol`
- `GET /json/new`

## Working rules

- For request body shape, verify against `../../src/schemas.ts` if the Swagger page is unclear.
- For file persistence questions, verify behavior in `../../src/routes.ts` and `../../src/apis/download.ts`.
- For download-directory behavior, remember Browserless writes normal page downloads into `WORKSPACE_DIR[/trackingId]`.
- Do not assume `/download` leaves files behind; it is designed as a streamed response flow.
- Prefer `curl` examples that the user can run immediately against `localhost:3939`.

## Quick examples

### Extract page content

```bash
curl -s http://localhost:3939/content \
  -H 'content-type: application/json' \
  -d '{
    "url": "https://example.com"
  }'
```

### Take a screenshot

```bash
curl -s http://localhost:3939/screenshot?trackingId=demo \
  -H 'content-type: application/json' \
  -d '{
    "url": "https://example.com",
    "options": { "type": "png", "fullPage": true }
  }' > screenshot.png
```

### Generate a PDF

```bash
curl -s http://localhost:3939/pdf \
  -H 'content-type: application/json' \
  -d '{
    "url": "https://example.com",
    "options": { "format": "A4", "printBackground": true }
  }' > page.pdf
```

### List persisted workspace files

```bash
curl -s http://localhost:3939/workspace
```

### Download a workspace file

```bash
curl -OJ http://localhost:3939/workspace/<file-or-folder>
```

## Additional reference

See [browserless endpoint notes](references/browserless-endpoints.md) for a compact endpoint guide and request examples.
