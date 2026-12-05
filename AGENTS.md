# D:\easterseals AGENTS.md

**Legacy** behavioral-research study. Express 4 + Pug + SQLite3 + D3.js. Tracks button-click interactions in experimental sessions. The active rewrite lives in [easterseals-v2/](file:///D:/easterseals-v2/AGENTS.md) — **prefer touching v2 for new work**; only modify this repo for bug fixes or data export against existing study data.

A full [WARP.md](file:///D:/easterseals/WARP.md) already exists in this directory with the canonical schema, route map, and event semantics. **Read it first** — this file only adds agent-specific orientation it does not cover.

## Where to look

| Task | Location |
|------|----------|
| Full architecture, schema, event types | [WARP.md](file:///D:/easterseals/WARP.md) |
| HTTP routes / controllers | [app.js](file:///D:/easterseals/app.js) (entry point) |
| Pug templates (UI) | `views/` |
| Static assets, D3 charts | `public/` |
| SQLite database file | repo root (a `.sqlite` / `.db` file appears at runtime) |

## Commands

```bash
npm run dev    # nodemon -e js,pug,json app.js  (port 3000)
npm run start  # node app.js
# No test script. No lint script wired into package.json (eslint installed but unconfigured here).
```

## Conventions (vs v2)

- **Pug templating** — server-rendered. v2 replaced this with React 19 + Vite.
- **SQLite3** via the `sqlite3` package (callback API). v2 uses `better-sqlite3` (sync API).
- **No build step** — Node serves Pug + static assets directly. v2 has a Vite client build.
- **No port 5173** — single Express process on `3000`. v2 runs a Vite dev server alongside.
- **Event log shape** — `session_event_log.event` is `'start' | 'click'`; the full button state is JSON-stringified in `value`. Treat existing rows as **append-only history** for the research dataset; never bulk-update or migrate them without an explicit ask.

## Anti-patterns

- **Do not port v2 conventions backwards** (no ESM `.js`-suffix imports, no React, no Drizzle). This is CommonJS Express + Pug; keep it that way.
- **Do not delete or rewrite study data**. The SQLite DB in this repo may hold real research sessions. Coordinate with the researcher before destructive operations.
- **Do not assume parity with v2**. Schemas, event names, and configuration shapes diverged during the rewrite. Cross-reference [easterseals-v2/AGENTS.md](file:///D:/easterseals-v2/AGENTS.md) only as a *future* shape, not as a source of truth for this repo.
- **Do not add new features here** unless explicitly told to. The expected path is: implement in v2, migrate or export from this repo only if needed.
