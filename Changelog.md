# 📝 Changelog

The canonical, always-current changelog lives in the repo:
👉 [CHANGELOG.md](https://github.com/Mahdi-hasan-shuvo/network-capture-pro-chrome-extension/blob/main/CHANGELOG.md)

## 1.1.0 — current release

Core feature set:

- Full request/response capture via the Chrome DevTools Protocol (`chrome.debugger`) — headers, cookies, query params, POST bodies (raw + parsed JSON/form), and response bodies (text + base64 binary)
- WebSocket frame capture
- One-click export to **ZIP**, **JSON**, **HAR 1.2**, and **CSV**
- Browsable ZIP archive with per-request JSON, raw bodies, post-data, parsed cookies, CSV, HAR, and a clickable `index.html`
- Three UIs: toolbar popup, full-page panel, and an embedded DevTools tab
- Live controls: Start / Pause / Resume / Stop / Clear with counters and a recording badge
- Smart filters (URL, method, status, MIME, resource type)
- Per-origin **Clear cookies** / **Clear cache** tools
- Tab tools: open/focus, reload, hard reload
- Capture persistence across service-worker restarts

> Version history before 1.1.0 was not tracked.

See the [Roadmap](Roadmap) for what's next.
