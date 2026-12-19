# Auto Submit Button for coinplus

A small Chrome extension that takes buy orders on **coinplus.store** automatically. It watches the order list, and the moment an order appears it clicks the order button, fills the trade password and presses confirm. If no order shows up within about 30 seconds, it reloads the page and keeps watching.

A 60 second demo is in [`Demo.webm`](Demo.webm).

## Who made it and when

Made by **Al Mamun** ([asifulmamun](https://github.com/asifulmamun), https://asifulmamun.info). The whole extension was committed in one go on **11 February 2023**.

## How it works

| File | Role |
|---|---|
| `manifest.json` | Manifest V3. Runs `app.js` on every `https://*.coinplus.store/*` page |
| `app.js` | jQuery 3.6.0 (line 1) plus the auto-order logic |
| `background.js` | Service worker, currently empty |

Flow: check for `.orderlist` every 300 ms -> found: click `.orderbutton`, fill `.uni-input-input` with the trade password, click `.afz16` (repeated 5 times, 100 ms apart) -> not found after 100 checks: reload the page.

Full details: [docs/architecture.md](docs/architecture.md).

## Install and run

You need Google Chrome (or any Chromium browser such as Edge or Brave). There is nothing to build.

1. Get the code:
   ```bash
   git clone https://github.com/asifulmamun/browser-extension-auto-capture-order-coinplusBD.git
   ```
   or download the ZIP from GitHub and unzip it.
2. Set your own trade password: open `app.js`, find the line that sets `$(".uni-input-input").val(...)` (line 54) and put your password there. Keep this copy private.
3. Open `chrome://extensions` in Chrome.
4. Turn on **Developer mode** (top right).
5. Click **Load unpacked** and pick the cloned folder (the one with `manifest.json`).
6. Sign in on coinplus.store and open the page that lists buy orders.
7. Leave the tab open. The extension watches, reloads and takes the first order it sees. Open DevTools (F12) > Console to see the counter and "Class 'orderlist' found!" messages.

To stop it, switch the extension off in `chrome://extensions` or close the tab.

After any change to the files, click the reload icon on the extension card in `chrome://extensions`, then reload the coinplus.store tab.

## Warnings

- The trade password is stored in plain text in `app.js`. Do not publish a copy with a real password in it. A password that was ever committed stays in git history.
- The extension depends on coinplus.store's current page classes. If the site changes its markup, it stops working without any error.
- Check that automated ordering is allowed by the site's terms before you use it.

Known issues and ideas for fixes: [docs/project-analysis.md](docs/project-analysis.md).

## For developers and AI agents

- Agent guide: [AGENTS.md](AGENTS.md) ([CLAUDE.md](CLAUDE.md) points to it)
- Docs map: [docs/index.md](docs/index.md)
- Tasks, plans and logs: `docs/tasks/`, `docs/plans/`, `docs/logs/` (see [skills/task-log-manage](skills/task-log-manage/SKILL.md))
