# Project analysis

## What it is

A Chrome extension (Manifest V3) named "Auto Submit Button for coinplus", version 1.0. It runs on pages of `coinplus.store` (a buy and sell order site) and grabs a buy order the moment one shows up: it clicks the order button, types the trade password into the password box and presses confirm, faster than a person could by hand. If no order appears within about 30 seconds it reloads the page and tries again, so it can be left running in a tab.

## History

| Date | Author | Event |
|---|---|---|
| 2023-02-11 22:06 (+06:00) | asifulmamun (Al Mamun, https://asifulmamun.info) | Single commit "added": manifest, script, empty worker, demo video, README |

The repository has one commit on `main` and no other branches. The site name in the repo name ("coinplusBD") suggests it was built for the Bangladesh users of that site.

## Status

- Works as a personal tool, as shown in `Demo.webm` (60 seconds, 1366x768).
- No build, no tests, no icon, no options page, no popup.
- Depends on the exact CSS classes of the coinplus.store web app (`orderlist`, `orderbutton`, `uni-input-input`, `afz16`, `#buystips`). The `uni-input-input` class points to a uni-app (Vue) H5 site. Any change to that site's markup breaks the extension silently.
- Whether coinplus.store is still online, and whether it allows automated ordering under its terms, was not checked.

## Known issues

1. **Credentials in code.** `app.js` line 4 holds a commented-out password, and line 54 types a hard-coded trade password into the site's password field. Both are in plain text in a public repo and in its git history. Removing them from the file does not remove them from history. If either is still a real password, change it on the site. A fix would read the password from `chrome.storage` set through an options page instead.
2. **`.ready()` misuse.** `$("#buystips").ready(...)` and `$(".uni-input-input").ready(...)` do not wait for those elements; jQuery's `.ready()` only waits for the document. The password is filled and confirm is pressed straight away, before the confirm dialog may exist. It works only because `simulateClick` repeats 5 times at 100 ms intervals.
3. **Repeated click handler.** Every repeat adds a new `click` handler on `.afz16`, so the console log line fires more times on each pass.
4. **Unused permissions.** `storage`, `scripting`, `tabs` and `notifications` are requested but never used. Chrome shows them to the user at install.
5. **Empty service worker.** `background.js` is declared in the manifest but empty.
6. **No icon** in the manifest, so Chrome shows a default letter icon.
7. **jQuery bundled inside `app.js`.** Line 1 is the whole jQuery 3.6.0 minified library. A separate `jquery.min.js` listed before `app.js` in `content_scripts.js` would be cleaner.
8. **Typo** in the variable name `secreat_pass` and comment "breack".

## Suggested next tasks (not started)

- Move the trade password to `chrome.storage` with an options page; remove it from `app.js`.
- Replace `.ready()` with a `MutationObserver` or a polling wait for `.uni-input-input` and `.afz16`.
- Drop unused permissions and the empty worker, or use `notifications` to tell the user when an order was taken.
- Add an icon and an on/off toggle in a popup.
