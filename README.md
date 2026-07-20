# NCI-FORGE-FRONTEND

Electron + React desktop UI ("KNF Studio") for the [NCIForge](https://github.com/Prasanna163/NCIForge) descriptor engine.

This frontend talks to the `knf_core.api:app` FastAPI service in the `NCIForge` backend repo
(job-based: submit a molecular file, poll for results). It does not bundle or vendor the backend —
run it separately (`pip install -e ".[api]"` then `uvicorn knf_core.api:app`) and point this app at it
via Settings (default `http://127.0.0.1:8000`).

See `COMPATIBILITY_CHANGES.md` in the parent project folder for the full list of changes made to adapt
this UI to that backend's API contract, and `NCIFORGE_SYSTEM_WALKTHROUGH.md` for how the whole system
(CLI, API, and this UI) fits together.

## Development

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```
