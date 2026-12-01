# Architecture & Technical Details (EN)

## Overview

RSS Reader is a single-page, client-only web application with zero build tooling or server-side dependencies.

## `localStorage` Keys

| Key | Purpose |
| :--- | :--- |
| `rss_feeds_v2` | Array of subscribed feeds (`{ url, title, category }`). |
| `rss_read_v1` | Array of read article URLs (loaded into a `Set` in memory). |
| `rss_favs_v1` | Array of bookmarked article objects. |
| `rss_articles_cache_v1` | Up to 300 most recent articles cached for offline viewing. |

## Feed Fetching & Rate-Limit Protection

- Feeds are fetched **sequentially** via `https://api.rss2json.com/v1/api.json?rss_url=`.
- URLs are sanitized before fetching (`feed.url.replace(/([^:]\/)\/+/g, "$1")`) to remove accidental double slashes.
- A **1.5-second delay** is inserted between consecutive feed requests to prevent `HTTP 429` rate-limiting. If a `429` occurs, an extra **3-second backoff** is applied.
- Articles are sorted descending by `pubDate` and cached.

## Service Worker (`sw.js`) & PWA

- **Dynamic Manifest & Favicon**: `script.js` generates a Web App Manifest `Blob` (`display: "standalone"`) and an SVG emoji favicon dynamically at runtime.
- **App Shell Cache (`rss-reader-v3`)**: Caches `./`, `./index.html`, `./style.css`, `./script.js`, and `./manifest.json`.
- **CORS Exclusion Rule**: Requests to external origins (`url.origin !== location.origin`) and `api.rss2json.com` are explicitly bypassed by `sw.js` so the browser handles them directly (Network Only), avoiding CORS interception errors with Tailwind CDN, Lucide CDN, and RSS APIs.
