# Browserless endpoint notes

This reference supports the `browserless-api` skill.

## Source of truth

- Runtime docs: `http://localhost:3939/docs/`
- Swagger source: `../../src/swagger/index.ts`
- Shared live query params: `../../src/swagger/query-params.ts`
- Request body schemas: `../../src/schemas.ts`
- Workspace routes: `../../src/routes.ts`
- Streamed download behavior: `../../src/apis/download.ts`

## Management endpoints

### `GET /sessions`
Returns active session information.

### `GET /pressure`
Returns current workload / pressure information.

### `GET /metrics`
Returns worker metrics in 5-minute increments.

### `GET /metrics/total`
Returns aggregated metrics.

### `GET /config`
Returns current Browserless config.

### `GET /kill/{id}` and `GET /kill/all`
Terminates one or all sessions.

## Workspace endpoints

These map to the repo's persisted workspace mount:

- host: `./_volumes/browserless-workspace`
- container: `/usr/src/app/workspace`

### `GET /workspace`
Lists files and folders available in the workspace.

### `POST /workspace`
Uploads files into the workspace. Supports `trackingId` to isolate files in a subdirectory.

### `GET /workspace/{fileId}`
Downloads a file or zips and downloads a directory.

### `DELETE /workspace/{fileId}`
Deletes a file or directory from the workspace.

## Browser task endpoints

### `POST /content`
Fetches page content from a URL.

Minimal example:

```bash
curl -s http://localhost:3939/content \
  -H 'content-type: application/json' \
  -d '{"url":"https://example.com"}'
```

### `POST /screenshot`
Generates an image from a URL or HTML input.

Example:

```bash
curl -s 'http://localhost:3939/screenshot?trackingId=shot-1' \
  -H 'content-type: application/json' \
  -d '{
    "url":"https://example.com",
    "options":{"type":"png","fullPage":true}
  }' > shot.png
```

### `POST /pdf`
Generates a PDF from a URL or HTML input.

Example:

```bash
curl -s http://localhost:3939/pdf \
  -H 'content-type: application/json' \
  -d '{
    "url":"https://example.com",
    "options":{"format":"A4","printBackground":true}
  }' > page.pdf
```

### `POST /scrape`
Scrapes elements from a page using selectors.

Example shape:

```json
{
  "url": "https://example.com",
  "elements": [
    { "selector": "h1" },
    { "selector": "p", "timeout": 5000 }
  ]
}
```

### `POST /download`
Runs a download flow and streams the result back to the caller.

Important: this endpoint is not the same as persisted workspace storage. It uses a temporary download directory and cleans it up after streaming.

### `POST /function`
Runs provided automation code.

Example shape:

```json
{
  "code": "module.exports = async ({ page }) => { await page.goto('https://example.com'); return await page.title(); }"
}
```

### `POST /stats`
Collects page stats for a URL.

### `POST /screencast`
Creates a screencast session.

## Chrome-compatible endpoints

### `GET /json/version`
Returns Chrome / DevTools version metadata.

### `GET /json/protocol`
Returns DevTools protocol details.

### `GET /json/new`
Creates a new inspectable target.

## Common live query parameters

Use these where supported:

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
- `--flagname=value` style Chrome flags

## Persistence notes

### Workspace files

Normal page download behavior uses Browserless workspace storage under:

- `/usr/src/app/workspace`
- or `/usr/src/app/workspace/<trackingId>`

This repo bind-mounts that to:

- `./_volumes/browserless-workspace`

### Browser profile data

This repo sets:

- `DEFAULT_USER_DATA_DIR=/usr/src/app/user-data`

and bind-mounts it to:

- `./_volumes/browserless-user-data`

That means cookies, local storage, and similar browser profile state can persist across container restarts unless overridden per request.
