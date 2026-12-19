# Structure

```
.
├── AGENTS.md                 Agent guide (main instructions)
├── CLAUDE.md                 Points to AGENTS.md
├── README.md                 What it is, who made it, how to install and run
├── manifest.json             Chrome Manifest V3: name, version, permissions, content script match
├── app.js                    Content script: line 1 jQuery 3.6.0 minified, lines 2-75 auto-order logic
├── background.js             Service worker declared in the manifest; empty
├── Demo.webm                 60 s screen recording of the extension at work (VP8, 1366x768, ~250 KB)
├── skills/
│   └── task-log-manage/
│       └── SKILL.md          How to manage tasks, plans and logs
└── docs/
    ├── index.md              Docs map
    ├── project-analysis.md   What it is, history, status, known issues
    ├── architecture.md       Load model and order flow
    ├── structure.md          This file
    ├── plans/index.md        Plans (empty)
    ├── tasks/index.md        Task table (empty)
    └── logs/
        ├── index.md          Log table (do not read unless needed)
        └── 2026-12-20-repo-analysis-and-docs.md
```

## `app.js` by line

| Lines | Content |
|---|---|
| 1 | jQuery v3.6.0 minified (OpenJS Foundation licence header) |
| 4 | Commented-out password variable (credential, do not copy) |
| 6-35 | `loopWithTimeout()`: polls for `.orderlist`, reloads after ~30 s |
| 38-75 | `click_auto()` / `simulateClick()`: click order, fill password (line 54), click confirm, 5 times |
