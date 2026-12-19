# browser-extension-auto-capture-order-coinplusBD - agent guide

A small Chrome extension (Manifest V3) that watches the coinplus.store web app and, as soon as a buy order appears, clicks the order button, fills the trade password field and presses confirm. It was written by Al Mamun in February 2023 and has a single commit. There is no build step, no package manager and no tests.

## Stack

- Chrome extension, Manifest V3 (`manifest.json`)
- Plain JavaScript content script (`app.js`) with jQuery 3.6.0 minified and pasted at the top of the same file
- Empty service worker (`background.js`)

## Hard rules

1. Do not change extension code unless a task asks for it. Docs-only changes are the default.
2. `app.js` holds credentials in plain text (see "Known issues" in [docs/project-analysis.md](docs/project-analysis.md)). Never print, copy or log their values. Refer to them by file and line only.
3. Line 1 of `app.js` is the whole minified jQuery library. Do not reformat or edit it; custom code starts after it.
4. The content script only runs on `https://*.coinplus.store/*`. Keep that match unless a task says otherwise.
5. Code comments and technical docs in English.

## Commands

| Task | Command |
|---|---|
| Check manifest is valid JSON | `python3 -m json.tool manifest.json` |
| Syntax check the script | `node --check app.js` |
| Load in Chrome | `chrome://extensions` > Developer mode > Load unpacked > pick this folder |

## Where things are

- `manifest.json`: extension name, permissions, content script match
- `app.js`: jQuery (line 1) + the auto-order logic (lines 2 to end)
- `background.js`: empty service worker
- `Demo.webm`: 60 second screen recording of the extension working (1366x768)

## Docs and workflow

- Map of docs: [docs/index.md](docs/index.md)
- Analysis: [docs/project-analysis.md](docs/project-analysis.md)
- Architecture: [docs/architecture.md](docs/architecture.md)
- Full file structure: [docs/structure.md](docs/structure.md)
- Plans: `docs/plans/` ([index](docs/plans/index.md))
- Tasks: [docs/tasks/index.md](docs/tasks/index.md) (open a task file only from the index)
- Logs: [docs/logs/index.md](docs/logs/index.md) (do not read logs unless the index points you to one)
- Skills: `skills/<name>/SKILL.md`

| Skill | Use when |
|---|---|
| [task-log-manage](skills/task-log-manage/SKILL.md) | Starting, updating or finishing a task, or writing a log |
