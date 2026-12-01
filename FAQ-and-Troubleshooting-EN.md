# FAQ & Troubleshooting (EN)

### Why do some feeds fail with "Failed to fetch"?
- **Ad-blockers / Privacy Extensions**: Extensions like uBlock Origin, AdBlock, or Brave Shields may block requests to `api.rss2json.com`. Whitelist your RSS Reader domain or allow `api.rss2json.com`.
- **Invalid or unreachable feed URL**: Verify the RSS/Atom URL opens properly in your browser.

### Why do I see `HTTP 429` errors?
`api.rss2json.com` enforces rate limits on its free public tier. RSS Reader waits 1.5 seconds between each feed (and 3 seconds after a `429`), but refreshing many feeds rapidly in a row can still trigger temporary throttling. Wait a minute and click **Refresh** again.

### Why do I get a warning about "Session Mode (Not saved)"?
If you open `index.html` directly via `file://`, some browsers disable `localStorage`. Serve the app via `http://localhost` or an HTTPS host instead.

### How does offline mode work?
Once visited online, `sw.js` caches the app files and `script.js` stores up to 300 articles in `localStorage`. When offline, the cached articles remain readable; live refreshing resumes automatically when your connection returns.
